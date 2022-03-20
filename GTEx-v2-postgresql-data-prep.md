# Transforming missplicing data to normalised format

```sql
-- DROP TABLE `k-rna-340204.missplicing_db.missplicing_stats`;
-- DROP TABLE `k-rna-340204.missplicing_db.ref_tx`;
-- DROP TABLE `k-rna-340204.missplicing_db.ref_exons`;
-- DROP TABLE `k-rna-340204.missplicing_db.ref_splice_sites`;
-- DROP TABLE `k-rna-340204.missplicing_db.ref_missplicing_event`;
-- DROP TABLE `k-rna-340204.missplicing_db.ref_tissues`;
-- DROP TABLE `k-rna-340204.missplicing_db.tissue_missplicing_stats`;

CREATE TABLE `k-rna-340204.missplicing_db.missplicing_stats`
AS
SELECT ROW_NUMBER() OVER() AS misspl_stat_id,
       RANK() OVER (ORDER BY gene_name, tx_id, assembly) AS transcript_id,
       RANK() OVER (ORDER BY gene_name, tx_id, assembly, exon_no) AS exon_id,
       RANK() OVER (ORDER BY gene_name, tx_id, exon_no, splice_site_pos, ss_type, assembly) AS ss_id,
       RANK() OVER (ORDER BY assembly, chromosome, donor_pos, acceptor_pos) AS misspl_event_id,
       splicing_event_class,
       event_rank,
       in_gtex,
       in_sra,
       CASE WHEN missplicing_inframe = 'TRUE' THEN TRUE
            WHEN missplicing_inframe = 'FALSE' THEN FALSE
            ELSE NULL
        END AS missplicing_inframe,
        gtex_sample_count,
        sra_sample_count,
        skipped_exons_count,
        skipped_exons_id,
        cryptic_distance,
        min_junc_count,
        avg_junc_count,
        med_junc_count,
        max_junc_count,
        -- To drop later
        sj_event_key,
        exon_no,
        tx_id,
        gene_name,
        strand,
        canonical,
        transcript_type,
        assembly,
        splice_site_pos,
        ss_type,
        chromosome,
        donor_pos,
        acceptor_pos
  FROM `k-rna-340204.intropolis.300krna_sj_count` tmp;

CREATE TABLE `k-rna-340204.missplicing_db.ref_tx`
AS
SELECT DISTINCT 
       transcript_id,
       gene_name,
       tx_id,
       strand,
       CASE WHEN canonical = 1 THEN true ELSE false END AS canonical,
       transcript_type,
       assembly
  FROM `k-rna-340204.missplicing_db.missplicing_stats`;
        
CREATE TABLE `k-rna-340204.missplicing_db.ref_exons`
AS
SELECT DISTINCT 
       exon_id,
       transcript_id,
       exon_no
  FROM `k-rna-340204.missplicing_db.missplicing_stats`;

CREATE TABLE `k-rna-340204.missplicing_db.ref_splice_sites`
AS
SELECT DISTINCT 
       ss_id,
       exon_id,
       splice_site_pos,
       ss_type
  FROM `k-rna-340204.missplicing_db.missplicing_stats` ms;

CREATE TABLE `k-rna-340204.missplicing_db.ref_missplicing_event`
AS
SELECT DISTINCT 
       misspl_event_id,
       chromosome,
       donor_pos,
       acceptor_pos,
       assembly
  FROM `k-rna-340204.missplicing_db.missplicing_stats`;

CREATE TABLE `k-rna-340204.missplicing_db.ref_tissues`
AS
SELECT ROW_NUMBER() OVER() AS tissue_id,
       tissue,
       num_samples,
       tissue_category,
       CASE WHEN tissue IN ('Cells - Cultured fibroblasts','Cells - EBV-transformed lymphocytes','Muscle - Skeletal','Whole Blood') THEN true ELSE false END as clinically_accessible
  FROM `k-rna-340204.intropolis.gtexv2_samples`
WHERE tissue IS NOT NULL;

CREATE TABLE `k-rna-340204.missplicing_db.tissue_missplicing_stats`
AS
SELECT ROW_NUMBER() OVER() AS tissue_misspl_stat_id,
       ms.misspl_stat_id,
       ts.tissue_id,
       tissue_junc_count_rank AS event_rank,
       tissue_sample_count,
       tissue_min_junc_count AS min_junc_count,
       tissue_avg_junc_count AS avg_junc_count,
       tissue_max_junc_count AS max_junc_count
  FROM `k-rna-340204.intropolis.300krna_tissue_sj_count_long` sj
JOIN `k-rna-340204.missplicing_db.ref_tissues` ts
  ON sj.tissue = ts.tissue
JOIN `k-rna-340204.missplicing_db.missplicing_stats` ms
  ON sj.sj_event_key = ms.sj_event_key;

ALTER TABLE `k-rna-340204.missplicing_db.missplicing_stats` DROP COLUMN sj_event_key;
ALTER TABLE `k-rna-340204.missplicing_db.missplicing_stats` DROP COLUMN exon_no;
ALTER TABLE `k-rna-340204.missplicing_db.missplicing_stats` DROP COLUMN tx_id;
ALTER TABLE `k-rna-340204.missplicing_db.missplicing_stats` DROP COLUMN gene_name;
ALTER TABLE `k-rna-340204.missplicing_db.missplicing_stats` DROP COLUMN strand;
ALTER TABLE `k-rna-340204.missplicing_db.missplicing_stats` DROP COLUMN canonical;
ALTER TABLE `k-rna-340204.missplicing_db.missplicing_stats` DROP COLUMN transcript_type;
ALTER TABLE `k-rna-340204.missplicing_db.missplicing_stats` DROP COLUMN assembly;
ALTER TABLE `k-rna-340204.missplicing_db.missplicing_stats` DROP COLUMN splice_site_pos;
ALTER TABLE `k-rna-340204.missplicing_db.missplicing_stats` DROP COLUMN ss_type;
ALTER TABLE `k-rna-340204.missplicing_db.missplicing_stats` DROP COLUMN chromosome;
ALTER TABLE `k-rna-340204.missplicing_db.missplicing_stats` DROP COLUMN donor_pos;
ALTER TABLE `k-rna-340204.missplicing_db.missplicing_stats` DROP COLUMN acceptor_pos;
```

# Postgresql Schema prepare

```sql
-- Drop table
--DROP TABLE misspl_app.tissue_missplicing_stats;
--DROP TABLE misspl_app.missplicing_stats;
--DROP TABLE misspl_app.ref_missplicing_event;
--DROP TABLE misspl_app.ref_splice_sites;
--DROP TABLE misspl_app.ref_exons;
--DROP TABLE misspl_app.ref_tissues;
--DROP TABLE misspl_app.ref_tx;


CREATE TABLE misspl_app.ref_tx (
    transcript_id serial4 NOT NULL,
    gene_name varchar NOT NULL,
    tx_id varchar NOT NULL,
    strand bpchar(1) NOT NULL,
    canonical bool NOT NULL,
    transcript_type varchar NOT NULL,
    assembly varchar NOT NULL,
    CONSTRAINT ref_tx_pk PRIMARY KEY (transcript_id),
    CONSTRAINT ref_tx_un_1 UNIQUE (gene_name, tx_id, assembly)
);

CREATE TABLE misspl_app.ref_exons (
    exon_id serial4 NOT NULL,
    transcript_id int4 NOT NULL,
    exon_no int4 NOT NULL,
    CONSTRAINT ref_exons_pk PRIMARY KEY (exon_id),
    CONSTRAINT ref_exons_fk FOREIGN KEY (transcript_id) REFERENCES misspl_app.ref_tx(transcript_id) ON DELETE CASCADE ON UPDATE CASCADE
);


CREATE TABLE misspl_app.ref_splice_sites (
    ss_id SERIAL4 NOT NULL,
    exon_id int4 NOT NULL,
    splice_site_pos int4 NOT NULL,
    ss_type varchar NOT NULL,
    CONSTRAINT ref_ss_pk PRIMARY KEY (ss_id),
    CONSTRAINT ref_ss_fk_2 FOREIGN KEY (exon_id) REFERENCES misspl_app.ref_exons(exon_id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT ref_ss_un_1 UNIQUE (exon_id, splice_site_pos, ss_type)
);

CREATE TABLE misspl_app.ref_missplicing_event (
    misspl_event_id SERIAL4 NOT NULL,
    chromosome varchar NOT NULL,
    donor_pos int4 NOT NULL,
    acceptor_pos int4 NOT NULL,
    assembly varchar NOT NULL,
    CONSTRAINT ref_misspl_evnt_pk PRIMARY KEY (misspl_event_id),
    CONSTRAINT ref_misspl_evnt_un_1 UNIQUE (chromosome, donor_pos, acceptor_pos, assembly)
);

CREATE TABLE misspl_app.missplicing_stats (
    misspl_stat_id SERIAL4 NOT NULL,
    transcript_id int4 NOT NULL,
    exon_id int4 NOT NULL,
    ss_id int4 NOT NULL,
    misspl_event_id int4 NOT NULL,
    splicing_event_class varchar,
    event_rank int4 NOT NULL,
    in_gtex boolean,
    in_sra boolean,
    missplicing_inframe boolean NOT NULL,
    gtex_sample_count int4,
    sra_sample_count int4,
    skipped_exons_count int4,
    skipped_exons_id varchar,
    cryptic_distance int4,
    min_junc_count int4,
    avg_junc_count float,
    med_junc_count float,
    max_junc_count int4
);

ALTER TABLE misspl_app.missplicing_stats ADD CONSTRAINT ref_ms_pk PRIMARY KEY (misspl_stat_id);
ALTER TABLE misspl_app.missplicing_stats ADD CONSTRAINT ref_ms_fk_1 FOREIGN KEY (transcript_id) REFERENCES misspl_app.ref_tx(transcript_id) ON DELETE CASCADE ON UPDATE CASCADE;
ALTER TABLE misspl_app.missplicing_stats ADD CONSTRAINT ref_ms_fk_2 FOREIGN KEY (exon_id) REFERENCES misspl_app.ref_exons(exon_id) ON DELETE CASCADE ON UPDATE CASCADE;
ALTER TABLE misspl_app.missplicing_stats ADD CONSTRAINT ref_ms_fk_3 FOREIGN KEY (ss_id) REFERENCES misspl_app.ref_splice_sites(ss_id) ON DELETE CASCADE ON UPDATE CASCADE;
ALTER TABLE misspl_app.missplicing_stats ADD CONSTRAINT ref_ms_fk_4 FOREIGN KEY (misspl_event_id) REFERENCES misspl_app.ref_missplicing_event(misspl_event_id) ON DELETE CASCADE ON UPDATE CASCADE;


CREATE TABLE misspl_app.ref_tissues (
    tissue_id SERIAL4 NOT NULL,
    tissue varchar NOT NULL,
    num_samples int4 NOT NULL,
    tissue_category varchar NOT NULL,
    clinically_accessible boolean NOT NULL,
    CONSTRAINT ref_tissues_pk PRIMARY KEY (tissue_id),
    CONSTRAINT ref_tissues_un_1 UNIQUE (tissue)
);

CREATE TABLE misspl_app.tissue_missplicing_stats (
    tissue_misspl_stat_id SERIAL4 NOT NULL,
    misspl_stat_id int4 NOT NULL,
    tissue_id int4 NOT NULL,
    event_rank int4 NOT NULL,
    tissue_sample_count int4 NOT NULL,
    min_junc_count int4 NOT NULL,
    avg_junc_count float NOT NULL,
    max_junc_count int4 NOT NULL
);

ALTER TABLE misspl_app.tissue_missplicing_stats ADD CONSTRAINT ref_tms_pk PRIMARY KEY (tissue_misspl_stat_id);
ALTER TABLE misspl_app.tissue_missplicing_stats ADD CONSTRAINT ref_tms_fk_1 FOREIGN KEY (misspl_stat_id) REFERENCES misspl_app.missplicing_stats(misspl_stat_id) ON DELETE CASCADE ON UPDATE CASCADE;
ALTER TABLE misspl_app.tissue_missplicing_stats ADD CONSTRAINT ref_tms_fk_2 FOREIGN KEY (tissue_id) REFERENCES misspl_app.ref_tissues(tissue_id) ON DELETE CASCADE ON UPDATE CASCADE;
CREATE INDEX tissue_missplicing_stats_misspl_stat_id_idx ON misspl_app.tissue_missplicing_stats USING btree (misspl_stat_id);

CREATE TABLE misspl_app.misspl_events_300k_hg38_tx (
    gene_tx_id int4 NOT NULL GENERATED ALWAYS AS IDENTITY,
    gene_name varchar NULL,
    tx_id varchar NULL,
    canonical int4 NULL,
    strand varchar NULL,
    assembly bpchar(4) NULL,
    transcript_type varchar NULL,
    CONSTRAINT misspl_events_300k_hg38_tx_gene_tx_id_key UNIQUE (gene_tx_id)
);
CREATE INDEX idx_300k_hg38_tx_gene ON misspl_app.misspl_events_300k_hg38_tx USING btree (gene_name);
CREATE INDEX idx_300k_hg38_tx_gene_tx ON misspl_app.misspl_events_300k_hg38_tx USING btree (gene_name, tx_id);


CREATE TABLE misspl_app.misspl_events_300k_hg38_events (
    splice_site_pos int4 NULL,
    ss_type varchar NULL,
    exon_no int4 NULL,
    splicing_event_class varchar NULL,
    event_rank int4 NULL,
    in_gtex bool NULL,
    in_sra bool NULL,
    missplicing_inframe bool NULL,
    gtex_sample_count int4 NULL,
    max_uniq_reads int4 NULL,
    sra_sample_count int4 NULL,
    sample_count int4 NULL,
    skipped_exons_count int4 NULL,
    skipped_exons_id varchar NULL,
    cryptic_distance int4 NULL,
    chr varchar NULL,
    donor_pos int4 NULL,
    acceptor_pos int4 NULL,
    gene_tx_id int4 NULL,
    CONSTRAINT fk_300k_hg38_event_tx_id FOREIGN KEY (gene_tx_id) REFERENCES misspl_app.misspl_events_300k_hg38_tx(gene_tx_id)
);
CREATE INDEX idx_300k_hg38_evnt_gene_tx_id ON misspl_app.misspl_events_300k_hg38_events USING btree (gene_tx_id);

CREATE TABLE misspl_app.misspl_events_40k_hg19_tx (
    gene_tx_id int4 NOT NULL GENERATED ALWAYS AS IDENTITY,
    gene_name varchar NULL,
    tx_id varchar NULL,
    canonical int4 NULL,
    strand varchar NULL,
    assembly bpchar(4) NULL,
    transcript_type varchar NULL,
    CONSTRAINT misspl_events_40k_hg19_tx_gene_tx_id_key UNIQUE (gene_tx_id)
);
CREATE INDEX idx_tx_gene ON misspl_app.misspl_events_40k_hg19_tx USING btree (gene_name);
CREATE INDEX idx_tx_gene_tx ON misspl_app.misspl_events_40k_hg19_tx USING btree (gene_name, tx_id);


CREATE TABLE misspl_app.misspl_events_40k_hg19_events (
    splice_site_pos int4 NULL,
    ss_type varchar NULL,
    exon_no int4 NULL,
    splicing_event_class varchar NULL,
    event_rank int4 NULL,
    in_gtex bool NULL,
    in_intropolis bool NULL,
    missplicing_inframe bool NULL,
    gtex_sample_count int4 NULL,
    intropolis_sample_count int4 NULL,
    sample_count int4 NULL,
    gtex_q99_uniq_map_reads int4 NULL,
    gtex_max_uniq_map_reads int4 NULL,
    intropolis_max_reads int4 NULL,
    gtex_multimap_flag int4 NULL,
    skipped_exons_count int4 NULL,
    skipped_exons_id varchar NULL,
    cryptic_distance int4 NULL,
    chr varchar NULL,
    donor_pos int4 NULL,
    acceptor_pos int4 NULL,
    gene_tx_id int4 NULL,
    CONSTRAINT fk_event_tx_id FOREIGN KEY (gene_tx_id) REFERENCES misspl_app.misspl_events_40k_hg19_tx(gene_tx_id)
);
CREATE INDEX idx_evnt_gene_tx_id ON misspl_app.misspl_events_40k_hg19_events USING btree (gene_tx_id);
CREATE INDEX idx_evnt_sstype ON misspl_app.misspl_events_40k_hg19_events USING btree (ss_type);
```

# Sample data to load into Postgresql

```sql
SELECT * FROM `k-rna-340204`.missplicing_db.ref_tx WHERE gene_name IN ('DMD','EMD');

SELECT * FROM `k-rna-340204`.missplicing_db.ref_tissues;

SELECT * 
FROM `k-rna-340204`.missplicing_db.ref_exons 
WHERE transcript_id  IN (SELECT transcript_id FROM `k-rna-340204`.missplicing_db.ref_tx WHERE gene_name IN ('DMD','EMD'));

SELECT * 
FROM `k-rna-340204`.missplicing_db. ref_splice_sites 
WHERE transcript_id  IN (SELECT transcript_id FROM `k-rna-340204`.missplicing_db.ref_tx WHERE gene_name IN ('DMD','EMD'));

SELECT *
FROM `k-rna-340204`.missplicing_db.missplicing_stats
WHERE transcript_id  IN (SELECT transcript_id FROM `k-rna-340204`.missplicing_db.ref_tx WHERE gene_name IN ('DMD','EMD'));

SELECT *
FROM `k-rna-340204`.missplicing_db.tissue_missplicing_stats 
WHERE misspl_stat_id IN (
SELECT misspl_stat_id 
FROM `k-rna-340204`.missplicing_db.missplicing_stats
WHERE transcript_id  IN (SELECT transcript_id FROM `k-rna-340204`.missplicing_db.ref_tx WHERE gene_name IN ('DMD','EMD')));

SELECT *
FROM `k-rna-340204`.missplicing_db.ref_missplicing_event 
WHERE misspl_event_id  IN (SELECT misspl_event_id 
FROM `k-rna-340204`.missplicing_db.missplicing_stats
WHERE transcript_id  IN (SELECT transcript_id FROM `k-rna-340204`.missplicing_db.ref_tx WHERE gene_name IN ('DMD','EMD')));
```

# Export data from Bigquery to Google cloud

```bash
bq extract --location=us-east1 \
--compression GZIP \
--noprint_header \
--destination_format CSV \
--field_delimiter "\t" \
k-rna-340204:missplicing_db.missplicing_stats \
"gs://db_300k/missplicing_stats_*.tsv.gz"

bq extract --location=us-east1 \
--compression GZIP \
--noprint_header \
--destination_format CSV \
--field_delimiter "\t" \
k-rna-340204:missplicing_db.ref_exons \
gs://db_300k/ref_exons.tsv.gz

bq extract --location=us-east1 \
--compression GZIP \
--noprint_header \
--destination_format CSV \
--field_delimiter "\t" \
k-rna-340204:missplicing_db.ref_missplicing_event \
gs://db_300k/ref_missplicing_event.tsv.gz

bq extract --location=us-east1 \
--compression GZIP \
--noprint_header \
--destination_format CSV \
--field_delimiter "\t" \
k-rna-340204:missplicing_db.ref_splice_sites \
gs://db_300k/ref_splice_sites.tsv.gz

bq extract --location=us-east1 \
--compression GZIP \
--noprint_header \
--destination_format CSV \
--field_delimiter "\t" \
k-rna-340204:missplicing_db.ref_tissues \
gs://db_300k/ref_tissues.tsv.gz

bq extract --location=us-east1 \
--compression GZIP \
--noprint_header \
--destination_format CSV \
--field_delimiter "\t" \
k-rna-340204:missplicing_db.ref_tx \
gs://db_300k/ref_tx.tsv.gz

bq extract --location=us-east1 \
--compression GZIP \
--noprint_header \
--destination_format CSV \
--field_delimiter "\t" \
k-rna-340204:missplicing_db.tissue_missplicing_stats \
"gs://db_300k/tissue_missplicing_stats_*.tsv.gz"
```

# Import data into PostgreSQL

```bash
gcloud sql import csv \
  knc-missplicing-db2 \
  gs://db_300k/ref_tissues.tsv.gz \
  --database=missplicing \
  --table=misspl_app.ref_tissues \
  --user=misspl_owner \
  --fields-terminated-by="09"

gcloud sql import csv \
  knc-missplicing-db2 \
  gs://db_300k/ref_tx.tsv.gz \
  --database=missplicing \
  --table=misspl_app.ref_tx \
  --user=misspl_owner \
  --fields-terminated-by="09"

gcloud sql import csv \
  knc-missplicing-db2 \
  gs://db_300k/ref_exons.tsv.gz \
  --database=missplicing \
  --table=misspl_app.ref_exons \
  --user=misspl_owner \
  --fields-terminated-by="09"

gcloud sql import csv \
  knc-missplicing-db2 \
  gs://db_300k/ref_splice_sites.tsv.gz \
  --database=missplicing \
  --table=misspl_app.ref_splice_sites \
  --user=misspl_owner \
  --fields-terminated-by="09"

gcloud sql import csv \
  knc-missplicing-db2 \
  "gs://db_300k/ref_missplicing_event.tsv.gz" \
  --database=missplicing \
  --table=misspl_app.ref_missplicing_event \
  --user=misspl_owner \
  --fields-terminated-by="09"

gcloud sql import csv \
  knc-missplicing-db2 \
  "gs://db_300k/missplicing_stats_000000000000.tsv.gz" \
  --database=missplicing \
  --table=misspl_app.missplicing_stats \
  --user=misspl_owner \
  --fields-terminated-by="09" \
  --async
```

```shell
#!/bin/sh

for GCF_FILE in `gsutil ls "gs://db_300k/missplicing_stats*"`; do
    echo Loading ${GCF_FILE}

    gcloud sql import csv \
      knc-missplicing-db2 \
      "${GCF_FILE}" \
      --database=missplicing \
      --table=misspl_app.missplicing_stats \
      --user=misspl_owner \
      --fields-terminated-by="09" \
      --quiet
done

for GCF_FILE in `gsutil ls "gs://db_300k/tissue_missplicing_stats*"`; do
    echo Loading ${GCF_FILE}

    gcloud sql import csv \
      knc-missplicing-db2 \
      "${GCF_FILE}" \
      --database=missplicing \
      --table=misspl_app.tissue_missplicing_stats \
      --user=misspl_owner \
      --fields-terminated-by="09" \
      --quiet \
      --async
done
```