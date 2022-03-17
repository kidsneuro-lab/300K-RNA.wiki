A number of steps are involved in developing the 300k-RNA database

1. This repository can be used to combine the recount3 SRA & GTEx datasets into an amalgamated dataset consisting of all missplicing events. The output of this workflow is two files
  
    - 300KRNA.tsv
    
    - 300KRNA_refseq.tsv
    
2. The files from step 1 are then transformed into GTEx tissue specific stats using the steps below. These have been written specifically for GCP / Bigquery
  
    [GTEx missplicing events data preparation · kidsneuro-lab/300K-RNA Wiki · GitHub](https://github.com/kidsneuro-lab/300K-RNA/wiki/GTEx-missplicing-events---data-preparation)
  
3. The 300k-RNA data is then transformed into a normalised database structure using the steps below. This will result in a number of tables
  
    [Prep 300k-RNA data in normalised format](https://github.com/kidsneuro-lab/300K-RNA/wiki/GTEx-v2-postgresql-data-prep#transforming-missplicing-data-to-normalised-format)

4. The PostgreSQL schema to load the normalised data is specified here

    [300k-RNA database schema](https://github.com/kidsneuro-lab/300K-RNA/wiki/GTEx-v2-postgresql-data-prep#postgresql-schema-prepare)