# Load GTEx v2 splice junctions

See [GTEx missplicing  events data prep](https://github.com/kidsneuro-lab/300K-RNA/wiki/GTEx-missplicing-events---data-preparation)
This should result in 

# Load srav2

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
