# Running a cromwell workflow on compute1 

These are instructions on how you would run a WDL workflow with cromwell on WashU's compute cluster. **See the full files [here](https://github.com/evelyn-schmidt/evelyn-wiki/tree/main/cromwell-compute1).**


## Setting up the run

find some place to store wkdir
`/storage1/fs1/mgriffit/Active/griffithlab/gc2596/e.schmidt/run_cromwll_compute1/compute1-wdl/rnaseq-wdl-test`

### Make wdls zip -- why idk

```
export DIR=.
rm $DIR/workflows.zip
cd $DIR/analysis-wdls/definitions/
zip -r $DIR/workflows.zip .
cd $DIR

```

### Create and Edit yaml file
- Make sure the yaml only includes varibles needed for the workflow 
- Also that all the varibles start with the workflow name

For example, the yaml:
```
...
# ------------- Reference genome for DNA-seq alignments ---------------
rnaseqStarFusion.reference: "/storage1/fs1/mgriffit/Active/griffithlab/pipeline_test/malachi/refs_backup/May-2023/griffith-lab-workflow-inputs/human_GRCh38_ens105/aligner_indices/bwamem2_2.2.1/all_sequences.fa"
rnaseqStarFusion.reference_fai: "/storage1/fs1/mgriffit/Active/griffithlab/pipeline_test/malachi/refs_backup/May-2023/griffith-lab-workflow-inputs/human_GRCh38_ens105/aligner_indices/bwamem2_2.2.1/all_sequences.fa.fai"
rnaseqStarFusion.reference_dict: "/storage1/fs1/mgriffit/Active/griffithlab/pipeline_test/malachi/refs_backup/May-2023/griffith-lab-workflow-inputs/human_GRCh38_ens105/aligner_indices/bwamem2_2.2.1/all_sequences.dict"


# ------------- Tumor RNA sample input data files and meta-data -----------------
rnaseqStarFusion.unaligned:
  - sequence:
      fastq1: "/storage1/fs1/tfehnige/Active/mdaccwashu/DLBCL_scAtlas/raw_data/bulk_rnaseq/FASTQ/DLBCL_M1_RNA_R1.fastq.gz"
      fastq2: "/storage1/fs1/tfehnige/Active/mdaccwashu/DLBCL_scAtlas/raw_data/bulk_rnaseq/FASTQ/DLBCL_M1_RNA_R2.fastq.gz"
    readgroup: "ID:TUMOR_RNA\tPU:H5HVLDSX7.3\tSM:DLBCL-M1-TumorRNA\tLB:DLBCL-M1-TumorRNA-lib\tPL:Illumina\tCN:WASHU"
rnaseqStarFusion.sample_name: "DLBCL-M1-TumorRNA"
rnaseqStarFusion.strand: unstranded


# ------------- Reference files and settings for STAR-fusion calling
rnaseqStarFusion.cdna_fasta: "/storage1/fs1/mgriffit/Active/griffithlab/pipeline_test/malachi/refs_backup/May-2023/griffith-lab-workflow-inputs/human_GRCh38_ens105/rna_seq_annotation/Homo_sapiens.GRCh38.cdna.all.fa.gz"
rnaseqStarFusion.star_fusion_genome_dir_zip: "/storage1/fs1/mgriffit/Active/griffithlab/pipeline_test/malachi/refs_backup/May-2023/griffith-lab-workflow-inputs/human_GRCh38_ens105/aligner_indices/star-fusion_1.10.1_index.zip"
rna

...
```
the workflow:
```
...
workflow rnaseqStarFusion {
  input {
    File reference
    File reference_fai
    File reference_dict

    Array[SequenceData] unaligned
    String? strand  # enum [first, second, unstranded]
    String sample_name
    
    File star_fusion_genome_dir_zip
    File cdna_fasta

 ...
```

### edit the cromwell command

my testWDL.sh looks like this. 
 ```
export WORK_DIR="/storage1/fs1/mgriffit/Active/griffithlab/gc2596/e.schmidt/run_cromwll_compute1/compute1-wdl/rnaseq-wdl-test"


bsub -q oncology -G compute-oncology -g /mgriffit/wdl -M 22000000 -R 'select[mem>22000] rusage[mem=22000]'\
 -oo $WORK_DIR/logs/out.stdout\
 -eo $WORK_DIR/logs/out.stderr\
 -a 'docker(ghcr.io/genome/genome_perl_environment:compute1-58)'\
 /bin/bash $WORK_DIR/runCromwellWDL.sh\
 --cromwell_config $WORK_DIR/cromwell.config.wdl\
 --sample test \
 --wdl $WORK_DIR/analysis-wdls/definitions/rnaseq_star_fusion.wdl \
 --imports $WORK_DIR/analysis-wdls/definitions/workflows.zip\
 --yaml $WORK_DIR/ranseq-test.yaml \
 --results $WORK_DIR/out\
 --cromwell_jar /storage1/fs1/mgriffit/Active/griffithlab/common/cromwell-jars/cromwell-71.jar\
 --cromwell_server_mem 10g --cromwell_submit_mem 10g


cd $WORK_DIR/
 ```
### Create Scratch

```
export RUN=rnaseq_test1
if ! [ -e /scratch1/fs1/mgriffit/evelyn/$RUN ]; then mkdir -p /scratch1/fs1/mgriffit/evelyn/$RUN; fi
cp -p ./testWDL.sh  /scratch1/fs1/mgriffit/evelyn/$RUN/
cd /scratch1/fs1/mgriffit/evelyn/$RUN
source testWDL.sh
```