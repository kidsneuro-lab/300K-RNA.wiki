# Pre-requisities
## Data sources
* [`k-rna-340204.intropolis.gtexv2_junc`](https://github.com/kidsneuro-lab/300K-RNA/wiki/GTEx-missplicing-events---data-preparation#step-4---load-gtex-splice-junctions-into-bigquery)
* combined_SJ.out.tab (from AGRF samples)
* http://snaptron.cs.jhu.edu/data/srav2/junctions.bgz

# Load GTEx v2 splice junctions

See [GTEx missplicing  events data prep](https://github.com/kidsneuro-lab/300K-RNA/wiki/GTEx-missplicing-events---data-preparation)
This should result in 

# Load SRA v2 splice junctions

<details>
  <summary>tmp_300krna_definition</summary>

```json
{
  "csvOptions": {
    "allowJaggedRows": false,
    "allowQuotedNewlines": false,
    "encoding": "UTF-8",
    "fieldDelimiter": "\t",
    "quote": "\"",
    "skipLeadingRows": 0
  },
  "schema": {
    "fields": [
      {
        "name": "snaptron_id",
        "type": "INTEGER"
      },
      {
        "name": "chromosome",
        "type": "STRING"
      },
      {
        "name": "start",
        "type": "INTEGER"
      },
      {
        "name": "end",
        "type": "INTEGER"
      },
      {
        "name": "length",
        "type": "INTEGER"
      },
      {
        "name": "strand",
        "type": "STRING"
      },
      {
        "name": "annotated",
        "type": "INTEGER"
      },
      {
        "name": "left_motif",
        "type": "STRING"
      },
      {
        "name": "right_motif",
        "type": "STRING"
      },
      {
        "name": "left_annotated",
        "type": "STRING"
      },
      {
        "name": "right_annotated",
        "type": "STRING"
      },
      {
        "name": "samples",
        "type": "STRING"
      },
      {
        "name": "samples_count",
        "type": "INTEGER"
      },
      {
        "name": "coverage_sum",
        "type": "INTEGER"
      },
      {
        "name": "coverage_avg",
        "type": "FLOAT"
      },
      {
        "name": "coverage_median",
        "type": "FLOAT"
      },
      {
        "name": "source_dataset_id",
        "type": "INTEGER"
      }
    ]
  },
  "sourceFormat": "CSV",
  "sourceUris": [
    "gs://intropolis/srav2_junctions.tsv"
  ]
}
```
</details>

```bash
bq mk \
  --external_table_definition=tmp_srav2_junc_definition \
  intropolis.srav2_junc_tmp
```

```sql
CREATE TABLE `k-rna-340204.intropolis.srav2_junc`
CLUSTER BY
  chromosome, sj_start, sj_end
AS
SELECT 
  snaptron_id,
  chromosome,
  start AS sj_start,
  `end` AS sj_end,
  `length` AS sj_length,
  strand,
  annotated,
  left_motif,
  right_motif,
  left_annotated,
  right_annotated,
  SPLIT(SUBSTR(REGEXP_REPLACE(samples, r'(,)(\d+):\d+', '\\1\\2'), 2), ',') AS rail_id,
  ARRAY(SELECT CAST(num AS INT64) FROM UNNEST(SPLIT(SUBSTR(REGEXP_REPLACE(samples, r'(,)\d+:(\d+)', '\\1\\2'), 2), ',')) num) AS rail_id_junc_count,
  samples_count,
  coverage_sum,
  coverage_avg,
  coverage_median,
  source_dataset_id
FROM `k-rna-340204.intropolis.srav2_junc_tmp`;
```

```sql
DROP TABLE `k-rna-340204.intropolis.srav2_junc_tmp`;
```

# Load AGRF

Manually upload `combined_SJ.out.tab` to Google storage

<details>
  <summary>tmp_agrf_junc_definition</summary>

```json
{
  "csvOptions": {
    "allowJaggedRows": false,
    "allowQuotedNewlines": false,
    "encoding": "UTF-8",
    "fieldDelimiter": "\t",
    "quote": "\"",
    "skipLeadingRows": 0
  },
  "schema": {
    "fields": [{"name":"chromosome","type":"STRING"},{"name":"sj_start","type":"INTEGER"},{"name":"sj_end","type":"INTEGER"},{"name":"strand","type":"INTEGER"},{"name":"intron_motif","type":"INTEGER"},{"name":"annotated","type":"INTEGER"},{"name":"uniq_junc_reads","type":"INTEGER"},{"name":"mmap_junc_reads","type":"INTEGER"},{"name":"overhang","type":"INTEGER"},{"name":"sample_id","type":"STRING"}]
  },
  "sourceFormat": "CSV",
  "sourceUris": [
    "gs://intropolis/combined_SJ.out.tab"
  ]
}
```
</details>

```bash
bq mk \
  --external_table_definition=tmp_agrf_junc_definition \
  intropolis.agrf_junc_tmp
```

```sql
CREATE TABLE `k-rna-340204.intropolis.agrf_junc_unnest`
CLUSTER BY
  chromosome, sj_start, sj_end
AS
SELECT chromosome,
       sj_start,
       sj_end,
       CASE WHEN strand = 1 THEN '+'
            WHEN strand = 2 THEN '-'
            ELSE NULL
       END AS strand,
       CASE WHEN intron_motif = 0 THEN 'NONCAN'
            WHEN intron_motif = 1 THEN 'GT/AG'
            WHEN intron_motif = 2 THEN 'CT/AC'
            WHEN intron_motif = 3 THEN 'GC/AG'
            WHEN intron_motif = 4 THEN 'CT/GC'
            WHEN intron_motif = 5 THEN 'AT/AC'
            WHEN intron_motif = 6 THEN 'GT/AT'
       END as intron_motif,
       CASE WHEN annotated = 0 THEN FALSE
            WHEN annotated = 1 THEN TRUE
       END AS annotated,
       uniq_junc_reads,
       mmap_junc_reads,
       overhang,
       sample_id
  FROM `k-rna-340204.intropolis.agrf_junc_tmp`;

CREATE TABLE `k-rna-340204.intropolis.agrf_junc`
CLUSTER BY
  chromosome, sj_start, sj_end
AS
SELECT chromosome,
       sj_start,
       sj_end,
       strand,
       intron_motif,
       annotated,
       MIN(uniq_junc_reads) AS min_uniq_junc_reads,
       AVG(uniq_junc_reads) AS avg_uniq_junc_reads,
       MAX(uniq_junc_reads) AS max_uniq_junc_reads,
       MIN(mmap_junc_reads) AS min_mmap_junc_reads,
       AVG(mmap_junc_reads) AS avg_mmap_junc_reads,
       MAX(mmap_junc_reads) AS max_mmap_junc_reads,
       MIN(uniq_junc_reads + mmap_junc_reads) AS min_junc_reads,
       AVG(uniq_junc_reads + mmap_junc_reads) AS avg_junc_reads,
       MAX(uniq_junc_reads + mmap_junc_reads) AS max_junc_reads,
       ARRAY_AGG(sample_id) AS sample_id,
       COUNT(sample_id) AS sample_count
  FROM `k-rna-340204.intropolis.agrf_junc_unnest`
GROUP BY chromosome, sj_start, sj_end, strand, intron_motif, annotated;
```

```sql
DROP TABLE `k-rna-340204.intropolis.agrf_junc_tmp`;
```