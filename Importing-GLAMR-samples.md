Samples are typically imported into GLAMR via two mechanisms:
1. Download from NCBI using SRA accessions tracked in the sample metadata database.
2. Copying or linking of local files.

In both cases, a few steps have to happen:
* Samples to import must be identified
* GLAMR SampleIDs must be allocated for the samples being imported & recorded in the sample metadata database
* An import table must be created
     * For NCBI downloads, this table includes the accession
     * For local files, this table includes the path to staged reads
* Sample directories must be created in data/omics/{sample_type}/{SampleID}
* Project directories must be created [if they don't already exist] in data/projects/{StudyID}
* Sample directories must be symlinked to their respective project directories
* Import must be validated and logged