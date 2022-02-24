# Pre-requisities
## Data sources
* http://snaptron.cs.jhu.edu/data/gtexv2/junctions.bgz (table definition: tmp_gtexv2_junc_definition)
* http://snaptron.cs.jhu.edu/data/gtexv2/samples.groups.tsv (table definition: tmp_gtexv2_samples_definition)
* 300KRNA.tsv (table definition: tmp_300krna_definition / ensembl)
* 300KRNA_refseq.tsv (table definition: tmp_300krna_definition / refseq)

## Table definitions (for creating an external table in BigQuery)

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
    "skipLeadingRows": 1
  },
  "schema": {
    "fields": [
        {"name": "splice_site_pos", "type": "INTEGER"},
        {"name": "gene_name", "type": "STRING"},
        {"name": "tx_id", "type": "STRING"},
        {"name": "canonical", "type": "INTEGER"},
        {"name": "ss_type", "type": "STRING"},
        {"name": "exon_no", "type": "INTEGER"},
        {"name": "strand", "type": "STRING"},
        {"name": "splicing_event_class", "type": "STRING"},
        {"name": "event_rank", "type": "INTEGER"},
        {"name": "in_gtex", "type": "BOOL"},
        {"name": "in_sra", "type": "BOOL"},
        {"name": "missplicing_inframe", "type": "STRING"},
        {"name": "gtex_sample_count", "type": "INTEGER"},
        {"name": "sra_sample_count", "type": "INTEGER"},
        {"name": "sample_count", "type": "INTEGER"},
        {"name": "skipped_exons_count", "type": "INTEGER"},
        {"name": "skipped_exons_id", "type": "STRING"},
        {"name": "cryptic_distance", "type": "INTEGER"},
        {"name": "chr", "type": "STRING"},
        {"name": "donor_pos", "type": "INTEGER"},
        {"name": "acceptor_pos", "type": "INTEGER"},
        {"name": "assembly", "type": "STRING"},
        {"name": "transcript_type", "type": "STRING"}
    ]
  },
  "sourceFormat": "CSV",
  "sourceUris": [
    "gs://intropolis/300KRNA.tsv"
  ]
}
```
</details>

<details>
  <summary>tmp_gtexv2_junc_definition</summary>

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
    "gs://intropolis/junctions.tsv"
  ]
}
```
</details>

<details>
  <summary>tmp_gtexv2_sample_groups_definition</summary>

```json
{
  "csvOptions": {
    "allowJaggedRows": false,
    "allowQuotedNewlines": false,
    "encoding": "UTF-8",
    "fieldDelimiter": "\t",
    "quote": "\"",
    "skipLeadingRows": 1
  },
  "schema": {
    "fields": [
      {
        "name": "TISSUE",
        "type": "STRING"
      },
      {
        "name": "Description",
        "type": "STRING"
      },
      {
        "name": "num_samples",
        "type": "INTEGER"
      },
      {
        "name": "rail_ids",
        "type": "STRING"
      }
    ]
  },
  "sourceFormat": "CSV",
  "sourceUris": [
    "gs://intropolis/samples.groups.tsv"
  ]
}
```
</details>

<details>
  <summary>tmp_gtexv2_samples_definition</summary>

```json
{
  "csvOptions": {
    "allowJaggedRows": false,
    "allowQuotedNewlines": false,
    "encoding": "UTF-8",
    "fieldDelimiter": "\t",
    "quote": "\"",
    "skipLeadingRows": 1
  },
  "schema": {
    "fields": [
       {
          "name":"rail_id",
          "type":"INTEGER"
       },
       {
          "name":"run_acc",
          "type":"STRING"
       },
       {
          "name":"external_id",
          "type":"STRING"
       },
       {
          "name":"study",
          "type":"STRING"
       },
       {
          "name":"SUBJID",
          "type":"STRING"
       },
       {
          "name":"SEX",
          "type":"INTEGER"
       },
       {
          "name":"AGE",
          "type":"STRING"
       },
       {
          "name":"DTHHRDY",
          "type":"INTEGER"
       },
       {
          "name":"SAMPID",
          "type":"STRING"
       },
       {
          "name":"SMATSSCR",
          "type":"INTEGER"
       },
       {
          "name":"SMCENTER",
          "type":"STRING"
       },
       {
          "name":"SMPTHNTS",
          "type":"STRING"
       },
       {
          "name":"SMRIN",
          "type":"FLOAT"
       },
       {
          "name":"SMTS",
          "type":"STRING"
       },
       {
          "name":"SMTSD",
          "type":"STRING"
       },
       {
          "name":"SMUBRID",
          "type":"STRING"
       },
       {
          "name":"SMTSISCH",
          "type":"INTEGER"
       },
       {
          "name":"SMTSPAX",
          "type":"INTEGER"
       },
       {
          "name":"SMNABTCH",
          "type":"STRING"
       },
       {
          "name":"SMNABTCHT",
          "type":"STRING"
       },
       {
          "name":"SMNABTCHD",
          "type":"STRING"
       },
       {
          "name":"SMGEBTCH",
          "type":"STRING"
       },
       {
          "name":"SMGEBTCHD",
          "type":"STRING"
       },
       {
          "name":"SMGEBTCHT",
          "type":"STRING"
       },
       {
          "name":"SMAFRZE",
          "type":"STRING"
       },
       {
          "name":"SMGTC",
          "type":"BOOL"
       },
       {
          "name":"SME2MPRT",
          "type":"FLOAT"
       },
       {
          "name":"SMCHMPRS",
          "type":"FLOAT"
       },
       {
          "name":"SMNTRART",
          "type":"FLOAT"
       },
       {
          "name":"SMNUMGPS",
          "type":"BOOL"
       },
       {
          "name":"SMMAPRT",
          "type":"FLOAT"
       },
       {
          "name":"SMEXNCRT",
          "type":"FLOAT"
       },
       {
          "name":"SM550NRM",
          "type":"BOOL"
       },
       {
          "name":"SMGNSDTC",
          "type":"INTEGER"
       },
       {
          "name":"SMUNMPRT",
          "type":"INTEGER"
       },
       {
          "name":"SM350NRM",
          "type":"BOOL"
       },
       {
          "name":"SMRDLGTH",
          "type":"INTEGER"
       },
       {
          "name":"SMMNCPB",
          "type":"BOOL"
       },
       {
          "name":"SME1MMRT",
          "type":"FLOAT"
       },
       {
          "name":"SMSFLGTH",
          "type":"INTEGER"
       },
       {
          "name":"SMESTLBS",
          "type":"INTEGER"
       },
       {
          "name":"SMMPPD",
          "type":"FLOAT"
       },
       {
          "name":"SMNTERRT",
          "type":"FLOAT"
       },
       {
          "name":"SMRRNANM",
          "type":"FLOAT"
       },
       {
          "name":"SMRDTTL",
          "type":"FLOAT"
       },
       {
          "name":"SMVQCFL",
          "type":"FLOAT"
       },
       {
          "name":"SMMNCV",
          "type":"BOOL"
       },
       {
          "name":"SMTRSCPT",
          "type":"INTEGER"
       },
       {
          "name":"SMMPPDPR",
          "type":"FLOAT"
       },
       {
          "name":"SMCGLGTH",
          "type":"BOOL"
       },
       {
          "name":"SMGAPPCT",
          "type":"BOOL"
       },
       {
          "name":"SMUNPDRD",
          "type":"INTEGER"
       },
       {
          "name":"SMNTRNRT",
          "type":"FLOAT"
       },
       {
          "name":"SMMPUNRT",
          "type":"FLOAT"
       },
       {
          "name":"SMEXPEFF",
          "type":"FLOAT"
       },
       {
          "name":"SMMPPDUN",
          "type":"FLOAT"
       },
       {
          "name":"SME2MMRT",
          "type":"FLOAT"
       },
       {
          "name":"SME2ANTI",
          "type":"FLOAT"
       },
       {
          "name":"SMALTALG",
          "type":"FLOAT"
       },
       {
          "name":"SME2SNSE",
          "type":"FLOAT"
       },
       {
          "name":"SMMFLGTH",
          "type":"INTEGER"
       },
       {
          "name":"SME1ANTI",
          "type":"FLOAT"
       },
       {
          "name":"SMSPLTRD",
          "type":"FLOAT"
       },
       {
          "name":"SMBSMMRT",
          "type":"FLOAT"
       },
       {
          "name":"SME1SNSE",
          "type":"FLOAT"
       },
       {
          "name":"SME1PCTS",
          "type":"FLOAT"
       },
       {
          "name":"SMRRNART",
          "type":"FLOAT"
       },
       {
          "name":"SME1MPRT",
          "type":"FLOAT"
       },
       {
          "name":"SMNUM5CD",
          "type":"BOOL"
       },
       {
          "name":"SMDPMPRT",
          "type":"INTEGER"
       },
       {
          "name":"SME2PCTS",
          "type":"FLOAT"
       },
       {
          "name":"aligned_readspct_chrm",
          "type":"FLOAT"
       },
       {
          "name":"aligned_readspct_chrx",
          "type":"FLOAT"
       },
       {
          "name":"aligned_readspct_chry",
          "type":"FLOAT"
       },
       {
          "name":"bc_auc_all_reads_all_bases",
          "type":"INTEGER"
       },
       {
          "name":"bc_auc_all_reads_annotated_bases",
          "type":"INTEGER"
       },
       {
          "name":"bc_auc_unique_reads_all_bases",
          "type":"INTEGER"
       },
       {
          "name":"bc_auc_unique_reads_annotated_bases",
          "type":"INTEGER"
       },
       {
          "name":"bc_auc_all_pct",
          "type":"FLOAT"
       },
       {
          "name":"bc_auc_unique_pct",
          "type":"FLOAT"
       },
       {
          "name":"bc_frag_count",
          "type":"INTEGER"
       },
       {
          "name":"bc_frag_kallisto_count",
          "type":"INTEGER"
       },
       {
          "name":"bc_frag_kallisto_mean_length",
          "type":"FLOAT"
       },
       {
          "name":"bc_frag_mean_length",
          "type":"FLOAT"
       },
       {
          "name":"bc_frag_mode_length",
          "type":"INTEGER"
       },
       {
          "name":"bc_frag_mode_length_count",
          "type":"INTEGER"
       },
       {
          "name":"exon_fc_all_pct",
          "type":"FLOAT"
       },
       {
          "name":"exon_fc_unique_pct",
          "type":"FLOAT"
       },
       {
          "name":"exon_fc_count_all_total",
          "type":"INTEGER"
       },
       {
          "name":"exon_fc_count_all_assigned",
          "type":"INTEGER"
       },
       {
          "name":"exon_fc_count_unique_total",
          "type":"INTEGER"
       },
       {
          "name":"exon_fc_count_unique_assigned",
          "type":"INTEGER"
       },
       {
          "name":"gene_fc_all_pct",
          "type":"FLOAT"
       },
       {
          "name":"gene_fc_unique_pct",
          "type":"FLOAT"
       },
       {
          "name":"gene_fc_count_all_total",
          "type":"INTEGER"
       },
       {
          "name":"gene_fc_count_all_assigned",
          "type":"INTEGER"
       },
       {
          "name":"gene_fc_count_unique_total",
          "type":"INTEGER"
       },
       {
          "name":"gene_fc_count_unique_assigned",
          "type":"INTEGER"
       },
       {
          "name":"intron_sum",
          "type":"INTEGER"
       },
       {
          "name":"intron_sum_pct",
          "type":"FLOAT"
       },
       {
          "name":"star_pct_of_chimeric_reads",
          "type":"FLOAT"
       },
       {
          "name":"star_pct_of_chimeric_reads2",
          "type":"FLOAT"
       },
       {
          "name":"star_pct_of_reads_mapped_to_multiple_loci",
          "type":"FLOAT"
       },
       {
          "name":"star_pct_of_reads_mapped_to_multiple_loci2",
          "type":"FLOAT"
       },
       {
          "name":"star_pct_of_reads_mapped_to_too_many_loci",
          "type":"FLOAT"
       },
       {
          "name":"star_pct_of_reads_mapped_to_too_many_loci2",
          "type":"FLOAT"
       },
       {
          "name":"star_pct_of_reads_unmapped_other",
          "type":"FLOAT"
       },
       {
          "name":"star_pct_of_reads_unmapped_other2",
          "type":"FLOAT"
       },
       {
          "name":"star_pct_of_reads_unmapped_too_many_mismatches",
          "type":"FLOAT"
       },
       {
          "name":"star_pct_of_reads_unmapped_too_many_mismatches2",
          "type":"FLOAT"
       },
       {
          "name":"star_pct_of_reads_unmapped_too_short",
          "type":"FLOAT"
       },
       {
          "name":"star_pct_of_reads_unmapped_too_short2",
          "type":"FLOAT"
       },
       {
          "name":"star_all_mapped_reads",
          "type":"INTEGER"
       },
       {
          "name":"star_all_mapped_reads2",
          "type":"INTEGER"
       },
       {
          "name":"star_average_input_read_length",
          "type":"INTEGER"
       },
       {
          "name":"star_average_input_read_length2",
          "type":"INTEGER"
       },
       {
          "name":"star_average_mapped_length",
          "type":"FLOAT"
       },
       {
          "name":"star_average_mapped_length2",
          "type":"FLOAT"
       },
       {
          "name":"star_deletion_average_length",
          "type":"FLOAT"
       },
       {
          "name":"star_deletion_average_length2",
          "type":"FLOAT"
       },
       {
          "name":"star_deletion_rate_per_base",
          "type":"FLOAT"
       },
       {
          "name":"star_deletion_rate_per_base2",
          "type":"FLOAT"
       },
       {
          "name":"star_insertion_average_length",
          "type":"FLOAT"
       },
       {
          "name":"star_insertion_average_length2",
          "type":"FLOAT"
       },
       {
          "name":"star_insertion_rate_per_base",
          "type":"FLOAT"
       },
       {
          "name":"star_insertion_rate_per_base2",
          "type":"FLOAT"
       },
       {
          "name":"star_mapping_speed,_million_of_reads_per_hour",
          "type":"FLOAT"
       },
       {
          "name":"star_mapping_speed,_million_of_reads_per_hour2",
          "type":"FLOAT"
       },
       {
          "name":"star_mismatch_rate_per_base,_pct",
          "type":"FLOAT"
       },
       {
          "name":"star_mismatch_rate_per_base,_pct2",
          "type":"FLOAT"
       },
       {
          "name":"star_number_of_chimeric_reads",
          "type":"INTEGER"
       },
       {
          "name":"star_number_of_chimeric_reads2",
          "type":"INTEGER"
       },
       {
          "name":"star_number_of_input_reads",
          "type":"INTEGER"
       },
       {
          "name":"star_number_of_input_reads2",
          "type":"INTEGER"
       },
       {
          "name":"star_number_of_reads_mapped_to_multiple_loci",
          "type":"INTEGER"
       },
       {
          "name":"star_number_of_reads_mapped_to_multiple_loci2",
          "type":"INTEGER"
       },
       {
          "name":"star_number_of_reads_mapped_to_too_many_loci",
          "type":"INTEGER"
       },
       {
          "name":"star_number_of_reads_mapped_to_too_many_loci2",
          "type":"INTEGER"
       },
       {
          "name":"star_number_of_reads_unmapped_other",
          "type":"INTEGER"
       },
       {
          "name":"star_number_of_reads_unmapped_other2",
          "type":"INTEGER"
       },
       {
          "name":"star_number_of_reads_unmapped_too_many_mismatches",
          "type":"INTEGER"
       },
       {
          "name":"star_number_of_reads_unmapped_too_many_mismatches2",
          "type":"INTEGER"
       },
       {
          "name":"star_number_of_reads_unmapped_too_short",
          "type":"INTEGER"
       },
       {
          "name":"star_number_of_reads_unmapped_too_short2",
          "type":"INTEGER"
       },
       {
          "name":"star_number_of_splices_at_or_ac",
          "type":"INTEGER"
       },
       {
          "name":"star_number_of_splices_at_or_ac2",
          "type":"INTEGER"
       },
       {
          "name":"star_number_of_splices_annotated_sjdb",
          "type":"INTEGER"
       },
       {
          "name":"star_number_of_splices_annotated_sjdb2",
          "type":"INTEGER"
       },
       {
          "name":"star_number_of_splices_gc_or_ag",
          "type":"INTEGER"
       },
       {
          "name":"star_number_of_splices_gc_or_ag2",
          "type":"INTEGER"
       },
       {
          "name":"star_number_of_splices_gt_or_ag",
          "type":"INTEGER"
       },
       {
          "name":"star_number_of_splices_gt_or_ag2",
          "type":"INTEGER"
       },
       {
          "name":"star_number_of_splices_non-canonical",
          "type":"INTEGER"
       },
       {
          "name":"star_number_of_splices_non-canonical2",
          "type":"INTEGER"
       },
       {
          "name":"star_number_of_splices_total",
          "type":"INTEGER"
       },
       {
          "name":"star_number_of_splices_total2",
          "type":"INTEGER"
       },
       {
          "name":"star_uniquely_mapped_reads_pct",
          "type":"FLOAT"
       },
       {
          "name":"star_uniquely_mapped_reads_pct2",
          "type":"FLOAT"
       },
       {
          "name":"star_uniquely_mapped_reads_number",
          "type":"INTEGER"
       },
       {
          "name":"star_uniquely_mapped_reads_number2",
          "type":"INTEGER"
       },
       {
          "name":"junction_count",
          "type":"INTEGER"
       },
       {
          "name":"junction_coverage",
          "type":"INTEGER"
       },
       {
          "name":"junction_avg_coverage",
          "type":"FLOAT"
       },
       {
          "name":"star_number_of_input_reads_both",
          "type":"FLOAT"
       },
       {
          "name":"star_all_mapped_reads_both",
          "type":"FLOAT"
       },
       {
          "name":"star_number_of_chimeric_reads_both",
          "type":"FLOAT"
       },
       {
          "name":"star_number_of_reads_mapped_to_multiple_loci_both",
          "type":"FLOAT"
       },
       {
          "name":"star_number_of_reads_mapped_to_too_many_loci_both",
          "type":"FLOAT"
       },
       {
          "name":"star_number_of_reads_unmapped_other_both",
          "type":"FLOAT"
       },
       {
          "name":"star_number_of_reads_unmapped_too_many_mismatches_both",
          "type":"FLOAT"
       },
       {
          "name":"star_number_of_reads_unmapped_too_short_both",
          "type":"FLOAT"
       },
       {
          "name":"star_uniquely_mapped_reads_number_both",
          "type":"FLOAT"
       },
       {
          "name":"star_pct_mapped_reads_both",
          "type":"FLOAT"
       },
       {
          "name":"star_pct_chimeric_reads_both",
          "type":"FLOAT"
       },
       {
          "name":"star_pct_reads_mapped_to_multiple_loci_both",
          "type":"FLOAT"
       },
       {
          "name":"star_pct_reads_mapped_to_too_many_loci_both",
          "type":"FLOAT"
       },
       {
          "name":"star_pct_reads_unmapped_other_both",
          "type":"FLOAT"
       },
       {
          "name":"star_pct_reads_unmapped_too_many_mismatches_both",
          "type":"FLOAT"
       },
       {
          "name":"star_pct_reads_unmapped_too_short_both",
          "type":"FLOAT"
       },
       {
          "name":"star_uniquely_mapped_reads_pct_both",
          "type":"FLOAT"
       },
       {
          "name":"min_len",
          "type":"INTEGER"
       },
       {
          "name":"max_len",
          "type":"INTEGER"
       },
       {
          "name":"avg_len",
          "type":"FLOAT"
       },
       {
          "name":"no_of_distinct_quality_values",
          "type":"INTEGER"
       },
       {
          "name":"no_of_bases",
          "type":"INTEGER"
       },
       {
          "name":"pctA",
          "type":"FLOAT"
       },
       {
          "name":"pctC",
          "type":"FLOAT"
       },
       {
          "name":"pctG",
          "type":"FLOAT"
       },
       {
          "name":"pctT",
          "type":"FLOAT"
       },
       {
          "name":"pctN",
          "type":"FLOAT"
       },
       {
          "name":"avgQ",
          "type":"FLOAT"
       },
       {
          "name":"errQ",
          "type":"FLOAT"
       }
    ]
  },
  "sourceFormat": "CSV",
  "sourceUris": [
    "gs://intropolis/300KRNA.tsv"
  ]
}
```
</details>

# Preparation of data analysis environment

## Step 1 - Create a new
* Google compute instance (allocate an external 200Gb disk)
* Google cloud storage
* New BigQuery dataset. You may call it `intropolis`

## Step 2 - Copy files to cloud storage bucket

Ensure these are un-gzipped

## Step 3 - Copy table definition files to Google compute instance ###
* tmp_300krna_definition
* tmp_gtexv2_junc_definition
* tmp_gtexv2_samples_definition
* tmp_gtexv2_sample_groups_definition

Note: Ensure compute instance has access to cloud storage bucket and bigquery (You'll have to enable to API when creating the instance)

## Step 4 - Load GTEx splice junctions into BigQuery ###

Create external table
```shell
bq mk \
  --external_table_definition=tmp_gtexv2_junc_definition \
  intropolis.gtexv2_junc_tmp
```

Create a BigQuery data table based on the external table
```sql
CREATE TABLE `k-rna-340204.intropolis.gtexv2_junc`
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
FROM `k-rna-340204.intropolis.gtexv2_junc_tmp`;

-- Summary stats for each junction
CREATE TABLE `k-rna-340204.intropolis.gtexv2_junc_stats`
CLUSTER BY
  chromosome, sj_start, sj_end
AS
SELECT GJ.snaptron_id,
       GJ.chromosome,
       GJ.sj_start,
       GJ.sj_end,
       GJ.sj_length,
       GJ.strand,
       GJ.annotated,
       GJ.left_motif,
       GJ.right_motif,
       GJ.left_annotated,
       GJ.right_annotated, 
       MIN(rail_id_junc_count) min_junc_count,
       AVG(rail_id_junc_count) avg_junc_count,
       GJ.coverage_median AS med_junc_count,
       MAX(rail_id_junc_count) max_junc_count,
       COUNT(*) AS sample_count
  FROM `k-rna-340204.intropolis.gtexv2_junc` GJ, UNNEST(rail_id_junc_count) AS rail_id_junc_count
GROUP BY GJ.snaptron_id, GJ.chromosome, GJ.sj_start, GJ.sj_end, GJ.sj_length, GJ.strand, GJ.annotated, GJ.left_motif, GJ.right_motif, GJ.left_annotated, GJ.right_annotated, GJ.coverage_median;
```

Drop external table
```sql
DROP TABLE `k-rna-340204.intropolis.gtexv2_junc_tmp`;
```

## Step 5 - Load GTEx sample definitions into BigQuery ###
Create external table
```shell
bq mk \
  --external_table_definition=tmp_gtexv2_sample_groups_definition \
  intropolis.gtexv2_sample_groups_tmp
```

Create a BigQuery data table based on the external table
```sql
CREATE TABLE `k-rna-340204.intropolis.gtexv2_sample_groups`
AS
SELECT 
  TISSUE,
  Description,
  num_samples,
  SPLIT(rail_ids,",") AS rail_id
FROM `k-rna-340204.intropolis.gtexv2_sample_groups_tmp`;
```

Drop external table
```sql
DROP TABLE `k-rna-340204.intropolis.gtexv2_sample_groups_tmp`;
```

## Step 6 - Load 300k-rna dataset into BigQuery ###
```shell
bq mk \
  --external_table_definition=tmp_300krna_definition \
  intropolis.300krna_ensembl_tmp

bq mk \
  --external_table_definition=tmp_300krna_refseq_definition \
  intropolis.300krna_refseq_tmp
```

Create a BigQuery data table based on the external table
```sql
CREATE TABLE `k-rna-340204.intropolis.300krna`
CLUSTER BY
  chromosome, sj_start, sj_end
AS
SELECT 
  splice_site_pos,
  gene_name,
  tx_id,
  canonical,
  ss_type,
  exon_no,
  strand,
  splicing_event_class,
  event_rank,
  in_gtex,
  in_sra,
  missplicing_inframe,
  gtex_sample_count,
  sra_sample_count,
  sample_count,
  skipped_exons_count,
  skipped_exons_id,
  cryptic_distance,
  `chr`,
  donor_pos,
  acceptor_pos,
  assembly,
  transcript_type,
  'chr' || `chr` AS chromosome,
  CASE WHEN strand = '+' THEN donor_pos ELSE acceptor_pos END AS sj_start,
  CASE WHEN strand = '+' THEN acceptor_pos ELSE donor_pos END AS sj_end,
  TO_BASE64(SHA1(splice_site_pos || '-' || tx_id || '-' || ss_type || '-' || `chr`)) AS sj_pos_key,
  TO_BASE64(SHA1(splice_site_pos || '-' || tx_id || '-' || ss_type || '-' || `chr` || '-' || donor_pos || '-' || acceptor_pos)) AS sj_event_key
FROM `k-rna-340204.intropolis.300krna_ensembl_tmp`
UNION ALL 
SELECT 
  splice_site_pos,
  gene_name,
  tx_id,
  canonical,
  ss_type,
  exon_no,
  strand,
  splicing_event_class,
  event_rank,
  in_gtex,
  in_sra,
  missplicing_inframe,
  gtex_sample_count,
  sra_sample_count,
  sample_count,
  skipped_exons_count,
  skipped_exons_id,
  cryptic_distance,
  `chr`,
  donor_pos,
  acceptor_pos,
  assembly,
  transcript_type,
  'chr' || `chr` AS chromosome,
  CASE WHEN strand = '+' THEN donor_pos ELSE acceptor_pos END AS sj_start,
  CASE WHEN strand = '+' THEN acceptor_pos ELSE donor_pos END AS sj_end,
  TO_BASE64(SHA1(splice_site_pos || '-' || tx_id || '-' || ss_type || '-' || `chr`)) AS sj_pos_key,
  TO_BASE64(SHA1(splice_site_pos || '-' || tx_id || '-' || ss_type || '-' || `chr` || '-' || donor_pos || '-' || acceptor_pos)) AS sj_event_key
FROM `k-rna-340204.intropolis.300krna_refseq_tmp`;

CREATE TABLE `k-rna-340204.intropolis.300krna_sj_count`
CLUSTER BY
  chromosome, sj_start, sj_end
AS
SELECT rna300.*,
       sj.min_junc_count,
       sj.avg_junc_count,
       sj.med_junc_count,
       sj.max_junc_count
  FROM `k-rna-340204.intropolis.300krna` rna300
LEFT JOIN `k-rna-340204.intropolis.gtexv2_junc_stats` sj
  ON rna300.chromosome = sj.chromosome
  AND rna300.sj_start = sj.sj_start
  AND rna300.sj_end = sj.sj_end
  AND rna300.strand = sj.strand;
```

Drop external table
```sql
DROP TABLE `k-rna-340204.intropolis.300krna_ensembl_tmp`;
DROP TABLE `k-rna-340204.intropolis.300krna_refseq_tmp`;
```
## Step 7 - Create long version of junctions table

Note: This creates a table outlining Summarised sample counts per tissue/splice junction

```sql
CREATE TABLE `k-rna-340204.intropolis.tmp_gtexv2_samples_unnest`
CLUSTER BY
  rail_id
AS
SELECT GS.TISSUE, rail_id
    FROM `k-rna-340204.intropolis.gtexv2_sample_groups` GS, UNNEST(rail_id) as rail_id;

DROP TABLE `k-rna-340204.intropolis.tmp_gtexv2_junc_unnest_p1`;
DROP TABLE `k-rna-340204.intropolis.tmp_gtexv2_junc_unnest_p2`;

CREATE TABLE `k-rna-340204.intropolis.tmp_gtexv2_junc_unnest_p1`
PARTITION BY
  RANGE_BUCKET(key, GENERATE_ARRAY(0, 200000, 40000000))
AS
SELECT ROW_NUMBER() OVER() AS key, GJ.snaptron_id, GJ.chromosome, GJ.sj_start, GJ.sj_end, GJ.strand, GJ.annotated, GJ.left_motif, GJ.right_motif, rail_id, 
FROM  `k-rna-340204.intropolis.gtexv2_junc` GJ, UNNEST(rail_id) as rail_id;

CREATE TABLE `k-rna-340204.intropolis.tmp_gtexv2_junc_unnest_p2`
PARTITION BY
  RANGE_BUCKET(key, GENERATE_ARRAY(0, 200000, 40000000))
AS
SELECT ROW_NUMBER() OVER() AS key, rail_id_junc_count
FROM  `k-rna-340204.intropolis.gtexv2_junc` GJ, UNNEST(rail_id_junc_count) as rail_id_junc_count;

CREATE TABLE `k-rna-340204.intropolis.tmp_gtexv2_junc_unnest`
CLUSTER BY
  rail_id
AS
SELECT P1.snaptron_id, P1.chromosome, P1.sj_start, P1.sj_end, P1.strand, P1.annotated, P1.left_motif, P1.right_motif, P1.rail_id, P2.rail_id_junc_count
FROM `k-rna-340204.intropolis.tmp_gtexv2_junc_unnest_p1` P1
JOIN `k-rna-340204.intropolis.tmp_gtexv2_junc_unnest_p2` P2
USING(key);

CREATE TABLE `k-rna-340204.intropolis.tissue_rna_sj_count_long`
CLUSTER BY
  chromosome, sj_start, sj_end
AS
SELECT SI.TISSUE, 
       JI.chromosome, 
       JI.sj_start, 
       JI.sj_end, 
       JI.strand,
       MIN(JI.rail_id_junc_count) min_junc_count,
       AVG(JI.rail_id_junc_count) avg_junc_count,
       MAX(JI.rail_id_junc_count) max_junc_count,
       COUNT(*) AS sample_count
FROM `k-rna-340204.intropolis.tmp_gtexv2_samples_unnest` SI
JOIN `k-rna-340204.intropolis.tmp_gtexv2_junc_unnest` JI
USING(rail_id)
GROUP BY SI.TISSUE, JI.chromosome, JI.sj_start, JI.sj_end, JI.strand;

DROP TABLE `k-rna-340204.intropolis.tmp_gtexv2_samples_unnest`;
DROP TABLE `k-rna-340204.intropolis.tmp_gtexv2_junc_unnest_p1`;
DROP TABLE `k-rna-340204.intropolis.tmp_gtexv2_junc_unnest_p2`;
DROP TABLE `k-rna-340204.intropolis.tmp_gtexv2_junc_unnest`;
```

| TISSUE | chromosome | sj_start | sj_end  | strand | min_junc_count |   avg_junc_count   | max_junc_count | sample_count |      |
| :----: | :--------: | :------: | :-----: | :----: | :------------: | :----------------: | :------------: | :----------: | :--: |
|  LUNG  |    chr1    | 8866532  | 8867116 |   -    |       1        |        85.0        |      5749      |     133      |      |
|  LUNG  |    chr1    | 3507027  | 3507794 |   -    |       1        |        37.0        |      1921      |     272      |      |
|  LUNG  |    chr1    | 5865373  | 5866372 |   -    |       1        |        37.5        |      405       |     120      |      |
|  LUNG  |    chr1    | 9265237  | 9267375 |   +    |       1        |        51.5        |      3032      |     166      |      |
|  LUNG  |    chr1    | 6651603  | 6652828 |   -    |       1        |  41.0382848392037  |      1764      |     653      |      |
|  LUNG  |    chr1    | 7837150  | 7842671 |   +    |       1        | 38.270897832817354 |      3309      |     646      |      |
|  LUNG  |    chr1    | 3829998  | 3831045 |   -    |       1        | 36.240428790199076 |      4097      |     653      |      |
|  LUNG  |    chr1    | 8337993  | 8339492 |   +    |       1        | 28.958949096880133 |      1026      |     609      |      |
|  LUNG  |    chr1    | 9716620  | 9716969 |   +    |       1        | 29.988235294117658 |      1070      |     340      |      |
|  LUNG  |    chr1    | 8000729  | 8003958 |   +    |       1        | 36.87500000000001  |      1584      |     136      |      |
|  LUNG  |    chr1    | 9740775  | 9741093 |   -    |       1        | 224.62500000000006 |     30322      |     152      |      |

## Step 8 - Create list of tissues

```sql
CREATE TABLE `k-rna-340204.intropolis.300krna_tissues`
AS
SELECT DISTINCT TISSUE 
  FROM `k-rna-340204.intropolis.tissue_rna_sj_count_long`;
```

# Analyse Tissue specific splice junctions expressions

## Obtain tissue specific events for each splice junctions ranked by sample counts
```sql
CREATE TABLE `k-rna-340204.intropolis.300krna_tissue_sj_count_long`
CLUSTER BY
  chromosome, sj_start, sj_end
AS
SELECT rna300.*,
       sj.TISSUE,
       COALESCE(sj.sample_count, 0) AS tissue_sample_count,
       COALESCE(sj.min_junc_count, 0) AS tissue_min_junc_count,
       COALESCE(sj.avg_junc_count, 0) AS tissue_avg_junc_count,
       COALESCE(sj.max_junc_count, 0) AS tissue_max_junc_count,
       TO_BASE64(SHA1(rna300.splice_site_pos || '-' || rna300.tx_id || '-' || rna300.ss_type || '-' || `chr` || '-' || sj.TISSUE)) AS tissue_junction_key,
       ROW_NUMBER() OVER (PARTITION BY rna300.splice_site_pos, rna300.tx_id, rna300.ss_type, `chr`, sj.TISSUE ORDER BY COALESCE(sj.sample_count, 0) DESC) AS tissue_sample_count_rank,
       COUNT(1) OVER (PARTITION BY rna300.splice_site_pos, rna300.tx_id, rna300.ss_type, `chr`, sj.TISSUE) AS tissue_sample_count_max_rank
  FROM `k-rna-340204.intropolis.300krna` rna300
LEFT JOIN  `k-rna-340204.intropolis.tissue_rna_sj_count_long` sj
  ON rna300.chromosome = sj.chromosome
  AND rna300.sj_start = sj.sj_start
  AND rna300.sj_end = sj.sj_end
  AND rna300.strand = sj.strand
 WHERE rna300.in_gtex = TRUE
  AND rna300.canonical = 1
  AND rna300.splicing_event_class != 'normal splicing';
```

## Prepare analysis tables
```sql
CREATE TABLE `k-rna-340204.intropolis.tissue_rna_sj_count`
CLUSTER BY
  chromosome, sj_start, sj_end
AS
WITH SAMPLES_INFO AS (
  SELECT GS.TISSUE, rail_id
    FROM `k-rna-340204.intropolis.gtexv2_sample_groups` GS, UNNEST(rail_id) as rail_id
), JUNC_INFO AS (
   SELECT GJ.snaptron_id, GJ.chromosome, GJ.sj_start, GJ.sj_end, GJ.strand, GJ.annotated, GJ.left_motif, GJ.right_motif, rail_id
     FROM  `k-rna-340204.intropolis.gtexv2_junc` GJ, UNNEST(rail_id) as rail_id
)
SELECT * FROM (
  SELECT SI.TISSUE, JI.chromosome, JI.sj_start, JI.sj_end, JI.strand, COUNT(*) AS sample_count
    FROM SAMPLES_INFO SI, JUNC_INFO JI
  WHERE SI.rail_id = JI.rail_id
  GROUP BY SI.TISSUE, JI.chromosome, JI.sj_start, JI.sj_end, JI.strand
)
PIVOT
(
  MAX(sample_count) AS sample_count
  FOR TISSUE IN ('SPLEEN','FALLOPIAN_TUBE','SKIN','LIVER','VAGINA','BLOOD','KIDNEY','NERVE','STOMACH','BREAST','BRAIN','PITUITARY','ADRENAL_GLAND','BONE_MARROW','COLON','SALIVARY_GLAND','STUDY_NA','MUSCLE','LUNG','PROSTATE','ADIPOSE_TISSUE','ESOPHAGUS','THYROID','PANCREAS','SMALL_INTESTINE','UTERUS','CERVIX_UTERI','OVARY','BLOOD_VESSEL','HEART','BLADDER','TESTIS')
);
```

| splice_site_pos | gene_name |      tx_id      | canonical | ss_type  | exon_no | strand |   splicing_event_class    | event_rank | in_gtex | in_sra | missplicing_inframe | gtex_sample_count | sra_sample_count | sample_count | skipped_exons_count | skipped_exons_id | cryptic_distance | chr  | donor_pos | acceptor_pos | assembly | transcript_type | chromosome | sj_start |  sj_end  |          sj_pos_key          |         sj_event_key         |     TISSUE     | tissue_sample_count | tissue_min_junc_count | tissue_avg_junc_count | tissue_max_junc_count |     tissue_junction_key      | tissue_sample_count_rank | tissue_sample_count_max_rank |      |
| :-------------: | :-------: | :-------------: | :-------: | :------: | :-----: | :----: | :-----------------------: | :--------: | :-----: | :----: | :-----------------: | :---------------: | :--------------: | :----------: | :-----------------: | :--------------: | :--------------: | :--: | :-------: | :----------: | :------: | :-------------: | :--------: | :------: | :------: | :--------------------------: | :--------------------------: | :------------: | :-----------------: | :-------------------: | :-------------------: | :-------------------: | :--------------------------: | :----------------------: | :--------------------------: | :--: |
|    31910113     |  PTP4A2   | ENST00000647444 |     1     | acceptor |    5    |   -    |     cryptic acceptor      |     19     |  true   | false  |        FALSE        |         1         |        0         |      1       |        null         |       null       |       -927       |  1   | 31911695  |   31911039   |   hg38   |     ensembl     |    chr1    | 31911039 | 31911695 | +4RHhcHl5VBMtsLV7DMQvgxhoTs= | /ikyBHeyYcQYf0aDMmt01OkZiWY= |     MUSCLE     |          1          |           1           |          1.0          |           1           | k3FJD1TbVDNx371BIXhys1psoss= |            7             |              7               |      |
|    31910113     |  PTP4A2   | ENST00000647444 |     1     | acceptor |    5    |   -    |     cryptic acceptor      |     11     |  true   |  true  |        TRUE         |         4         |        9         |      13      |        null         |       null       |       -751       |  1   | 31911695  |   31910863   |   hg38   |     ensembl     |    chr1    | 31910863 | 31911695 | +4RHhcHl5VBMtsLV7DMQvgxhoTs= | 9clq8Lst/3mMcVvOYFxZ8fBaAdw= |      SKIN      |          1          |          12           |         12.0          |          12           | mFxXDTDgxttiDtWP+c1CFMJYEXI= |            7             |              8               |      |
|    31910113     |  PTP4A2   | ENST00000647444 |     1     | acceptor |    5    |   -    |     cryptic acceptor      |     11     |  true   |  true  |        TRUE         |         4         |        9         |      13      |        null         |       null       |       -751       |  1   | 31911695  |   31910863   |   hg38   |     ensembl     |    chr1    | 31910863 | 31911695 | +4RHhcHl5VBMtsLV7DMQvgxhoTs= | 9clq8Lst/3mMcVvOYFxZ8fBaAdw= |      LUNG      |          1          |           1           |          1.0          |           1           | nQR8k7l6octHs81BfaZvq7aCMnM= |            7             |              8               |      |
|    31910113     |  PTP4A2   | ENST00000647444 |     1     | acceptor |    5    |   -    |     cryptic acceptor      |     11     |  true   |  true  |        TRUE         |         4         |        9         |      13      |        null         |       null       |       -751       |  1   | 31911695  |   31910863   |   hg38   |     ensembl     |    chr1    | 31910863 | 31911695 | +4RHhcHl5VBMtsLV7DMQvgxhoTs= | 9clq8Lst/3mMcVvOYFxZ8fBaAdw= | ADIPOSE_TISSUE |          1          |           1           |          1.0          |           1           | 1+pL+T7D98tfJte1X307aa530y4= |            7             |              7               |      |
|    31910113     |  PTP4A2   | ENST00000647444 |     1     | acceptor |    5    |   -    |     cryptic acceptor      |     11     |  true   |  true  |        TRUE         |         4         |        9         |      13      |        null         |       null       |       -751       |  1   | 31911695  |   31910863   |   hg38   |     ensembl     |    chr1    | 31910863 | 31911695 | +4RHhcHl5VBMtsLV7DMQvgxhoTs= | 9clq8Lst/3mMcVvOYFxZ8fBaAdw= |     COLON      |          1          |           3           |          3.0          |           3           | ++ypLqYiVebw1R8YGkB+QWOIWIs= |            5             |              7               |      |
|    31910113     |  PTP4A2   | ENST00000647444 |     1     | acceptor |    5    |   -    | exon skipping (annotated) |     2      |  true   |  true  |        TRUE         |       18112       |      144511      |    162623    |          1          |        5         |       null       |  1   | 31911695  |   31908961   |   hg38   |     ensembl     |    chr1    | 31908961 | 31911695 | +4RHhcHl5VBMtsLV7DMQvgxhoTs= | CURxkk4+TepFZpAByEr5hkLNOkg= |      LUNG      |         638         |           1           |   50.12852664576805   |         11420         | nQR8k7l6octHs81BfaZvq7aCMnM= |            1             |              8               |      |
|    31910113     |  PTP4A2   | ENST00000647444 |     1     | acceptor |    5    |   -    | exon skipping (annotated) |     2      |  true   |  true  |        TRUE         |       18112       |      144511      |    162623    |          1          |        5         |       null       |  1   | 31911695  |   31908961   |   hg38   |     ensembl     |    chr1    | 31908961 | 31911695 | +4RHhcHl5VBMtsLV7DMQvgxhoTs= | CURxkk4+TepFZpAByEr5hkLNOkg= |    BLADDER     |         21          |           1           |  26.952380952380953   |          110          | NrmVQGVVPX+75RbtzrwXRZjNdi0= |            1             |              4               |      |
|    31910113     |  PTP4A2   | ENST00000647444 |     1     | acceptor |    5    |   -    | exon skipping (annotated) |     2      |  true   |  true  |        TRUE         |       18112       |      144511      |    162623    |          1          |        5         |       null       |  1   | 31911695  |   31908961   |   hg38   |     ensembl     |    chr1    | 31908961 | 31911695 | +4RHhcHl5VBMtsLV7DMQvgxhoTs= | CURxkk4+TepFZpAByEr5hkLNOkg= |    PROSTATE    |         252         |           1           |  40.329365079365054   |         1651          | 7TmwQyXN/9ecZzWsZJMhuNC6RFA= |            1             |              4               |      |
|    31910113     |  PTP4A2   | ENST00000647444 |     1     | acceptor |    5    |   -    | exon skipping (annotated) |     2      |  true   |  true  |        TRUE         |       18112       |      144511      |    162623    |          1          |        5         |       null       |  1   | 31911695  |   31908961   |   hg38   |     ensembl     |    chr1    | 31908961 | 31911695 | +4RHhcHl5VBMtsLV7DMQvgxhoTs= | CURxkk4+TepFZpAByEr5hkLNOkg= |      SKIN      |        1743         |           1           |   61.95180722891567   |         30582         | mFxXDTDgxttiDtWP+c1CFMJYEXI= |            1             |              8               |      |

```sql
CREATE TABLE `k-rna-340204.intropolis.300krna_per_tissue`
CLUSTER BY
  chromosome, sj_start, sj_end
AS
SELECT rna300.*,
       sj.sample_count_SPLEEN, sj.sample_count_FALLOPIAN_TUBE, sj.sample_count_SKIN, sj.sample_count_LIVER, sj.sample_count_VAGINA, sj.sample_count_BLOOD, sj.sample_count_KIDNEY, sj.sample_count_NERVE, sj.sample_count_STOMACH, sj.sample_count_BREAST, sj.sample_count_BRAIN, sj.sample_count_PITUITARY, sj.sample_count_ADRENAL_GLAND, sj.sample_count_BONE_MARROW, sj.sample_count_COLON, sj.sample_count_SALIVARY_GLAND, sj.sample_count_STUDY_NA, sj.sample_count_MUSCLE, sj.sample_count_LUNG, sj.sample_count_PROSTATE, sj.sample_count_ADIPOSE_TISSUE, sj.sample_count_ESOPHAGUS, sj.sample_count_THYROID, sj.sample_count_PANCREAS, sj.sample_count_SMALL_INTESTINE, sj.sample_count_UTERUS, sj.sample_count_CERVIX_UTERI, sj.sample_count_OVARY, sj.sample_count_BLOOD_VESSEL, sj.sample_count_HEART, sj.sample_count_BLADDER, sj.sample_count_TESTIS
  FROM `k-rna-340204.intropolis.300krna` rna300
LEFT JOIN  `k-rna-340204.intropolis.tissue_rna_sj_count` sj
  ON rna300.chromosome = sj.chromosome
  AND rna300.sj_start = sj.sj_start
  AND rna300.sj_end = sj.sj_end
  AND rna300.strand = sj.strand;
```