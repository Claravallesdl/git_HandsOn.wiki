# 4. EN‐TEx ATAC‐seq data: downstream analyses

## Task 4.1: Move to folder ATAC-seq, and create folders to store bigBed data files and peaks analyses files. Make sure the files are organized in a consistent way as done for ChIP-seq.
Initial clarification: The commands used will be found within code boxes, and the obtained results to be shown will be below the corresponding command highlighted in bold.

We are currently working in the directory epigenomics_uvic, which contains the following directories:

    ~/epigenomics_uvic ls
**`ATAC-seq  ChIP-seq  bin  docker  handsOn_images  nextflow  test`**
    
To replicate the same directory structure as the one in the ChIP-seq directory, we navigate to the ATAC-seq directory, create the necessary directories inside it, and check the contents afterward.
 
    cd ATAc-seq

    mkdir -p data annotation analyses
    ls
**`analyses  annotation  data`**

## Task 4.2: Retrieve from a newly generated metadata file ATAC-seq peaks (bigBed narrow, pseudoreplicated peaks, assembly GRCh38) for stomach and sigmoid_colon for the same donor used in the previous sections. Hint: have a look at what we did [here](https://github.com/bborsari/epigenomics_uvic/wiki/3.1.-EN%E2%80%90TEx-ChIP%E2%80%90seq-data:-how-to-navigate-the-portal-and-run-the-chipnf-pipeline#2-how-to-find-experiments-and-programmatically-download-files-from-the-encode-portal-). Make sure your md5sum values coincide with the ones provided by ENCODE.

From the [ENCODE](https://www.encodeproject.org/) website, we select the following:

Data > Epigenomes from four individuals (ENTEx) > Individual number 2 (ENCDO451RUA) > Functional genomics experiments from this donor (view all)

Select the parameters:
* Assay type: DNA accessibility
* Assay title: ATAC-seq
* Biosamples: stomach and sigmoid colon

After selecting the desired data, we obtain the following download link:

    https://www.encodeproject.org/metadata/?replicates.library.biosample.donor.uuid=d370683e-81e7-473f-8475-7716d027849b&status=released&status=submitted&status=in+progress&assay_title=ATAC-seq&biosample_ontology.term_name=sigmoid+colon&biosample_ontology.term_name=stomach&assay_slims=DNA+accessibility&type=Experiment

and we save download it:

../bin/download.metadata.sh https://www.encodeproject.org/metadata/?replicates.library.biosample.donor.uuid=d370683e-81e7-473f-8475-7716d027849b&status=released&status=submitted&status=in+progress&assay_title=ATAC-seq&biosample_ontology.term_name=sigmoid+colon&biosample_ontology.term_name=stomach&assay_slims=DNA+accessibility&type=Experiment

Now, we explore the row names of metadata.tsv to locate the information we want to know (IDs):

    head -1 metadata.tsv 
**`File_accession  File_format     File_type       File_format_type        Output_type     File_assembly   Experiment_accession    Assay   Donor(s)Biosample_term_id       Biosample_term_name     Biosample_type ...`**

## Task 4.3:For each tissue, run an intersection analysis using BEDTools report:

### 1) the number of peaks that intersect promoter regions
 
### 2) the number of peaks that fall outside gene coordinates (whole gene body, not just the promoter regions). Hint: have a look at what we did [here](https://github.com/bborsari/epigenomics_uvic/wiki/3.2.-EN%E2%80%90TEx-ChIP%E2%80%90seq-data:-downstream-analyses#51-genes-with-peaks-of-h3k4me3-in-each-tissue) and [here](https://github.com/bborsari/epigenomics_uvic/wiki/3.2.-EN%E2%80%90TEx-ChIP%E2%80%90seq-data:-downstream-analyses#22-prepare-a-bed-file-with-gene-body-coordinates-of-protein-coding-genes).

# 5. Distal regulatory activity