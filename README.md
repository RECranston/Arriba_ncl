# Arriba_ncl

Here are three bash scripts and one R script which run an end-to-end analysis of RNA-sequencing fusion detection (including `.fastq.gz` trimming) using [Arriba](https://github.com/suhrig/arriba) on the Newcastle University server (Comet) with slurm scheduler. Can be run on paired-end and single-ended RNA-sequencing data.

The scripts include:  
* `trimming.sh`:
    * For trimming of raw `.fastq.gz` files using [TrimGalore](https://github.com/felixkrueger/trimgalore)
    * Includes quality checking using [FastQC](https://github.com/s-andrews/fastqc)
* `arriba_prep.sh`:
    * Arriba release (v2.5.1), associated references and genome build (GRCh38) and annotation (GENCODE38) are downloaded and compiled where necessary.
    * STAR indexes are generated.
    * Required R packages are installed in a local directory.
* `arriba_run.sh`
    * STAR alignment is performed using [Arriba-recommended parameters](https://github.com/suhrig/arriba/wiki/03-Workflow) and outputs are saved to disk to allow manual inspection in IGV if required.
    * Arriba fusion analysis is performed incorporating the use of the associated blacklist, protein domain information and information about known fusions (included in the Arriba release).
    * Post-analysis `.bam` files are sorted and indexed using samtools.
    * Fusions are plotted using the provided `draw_fusions.R` script with the locally installed libraries (installed during `arriba_prep.sh`).
    * `arriba_run.sh` is run as a slurm job array for parallel processing of multiple samples.
* `tsv_conversion.R`
   * Helper R script which will convert `.tsv` files into `.xlsx` files for easy manual review.
  
### Setup

* Create a new directory and move into it.
* Git clone this repository.
  ```
  git clone https://github.com/RECranston/Arriba_ncl.git
  ```
* Change into the cloned directory `cd Arriba_ncl`. Make the `.sh` and `install_R_packages.R` scripts executable
  ```
  chmod 777 *.sh
  chmod 777 *.R
  ```
* Edit the script header of `trimming.sh`,  `arriba_prep.sh` and `arriba_run.sh` to assign the correct account name to the sbatch run.
* Make a directory for the job logs:
  ```
  mkdir -p logs
  ```
* Run the setup script.
  ```
  sbatch ./arriba_prep.sh
  ```
* The defined arriba release will now be downloaded and compiled. Defined genome files and annotations will be downloaded and associated STAR indexes will be generated.
* Move all fastq.gz files for analysis (or symlink using `ln -s`) to a sub-directory within the current directory.

### Run the pipeline
* Prepare the tab-separated sample sheet for trimming the `fastq.gz` files and save as a `.txt` file.  
  For single-ended data, there should be two columns - sample name and file name.  
  For paired-end data, the should be three columns - sample name, R1 file name and R2 file name.  
  Single ended:
  ```
  sample_name  sample1_L001.fastq.gz
  ```
  Paired end:  
  ```
  sample_name  sample1_L001_R1.fastq.gz  sample1_L001_R2.fastq.gz
  ```  
  If there are more than one pair of `fastq.gz` files for paired end data, split these across multiple lines keeping R1 and R2 paired files together.  
  Paired end with multiple file pairs:
  ```
  sample_name_A  sample1_L001_R1.fastq.gz  sample1_L001_R2.fastq.gz
  sample_name_B  sample1_L002_R1.fastq.gz  sample1_L002_R2.fastq.gz
  ```
* Trim the `fastq.gz` files. Edit the `--array` header to specify total number of jobs and number of jobs to run at once. In the run command, specify the script, `.txt` sample sheet, `input_dir/` `output_dir/` and either `PAIRED_END` for paired end data or `SINGLE_END` for single-ended data. For example:
  ```
  sbatch trimming.sh my_sample_sheet.txt fastq_dir/ trimmed_dir/ PAIRED_END
  sbatch trimming.sh my_sample_sheet.txt fastq_dir/ trimmed_dir/ SINGLE_END
  ```
* Once trimming is completed, prepare a tab-separated `.txt` file of the trimmed `fastq.gz` files in a similar way for either single-ended or paired-end data. Note the file suffixes are different between trimmed single-ended and paired-end files.  
  Single ended:
  ```
  sample_name  sample1_R1_trimmed.fastq.gz
  ```
  Paired end:  
  ```
  sample_name  sample1_L001_R1_val_1.fastq.gz  sample1_L001_R2_val_2.fastq.gz
  ```  
  If there are more than one pair of trimmed `fastq.gz` files for paired end data, concatenate these in one line keeping R1 and R2 paired files together.  
  Paired end with multiple file pairs:  
  ```
  sample_name  sample1_L001_R1_val_1.fastq.gz  sample1_L001_R2_val_2.fastq.gz  sample1_L002_R1_val_1.fastq.gz  sample1_L002_R2_val_2.fastq.gz  sample1_L003_R1_val_1.fastq.gz  sample1_L003_R2_val_2.fastq.gz
  ```
* Parameters required for arriba_run.sh can be checked by running ./arriba_run.sh in the terminal:
  ```
  sbatch ./arriba_run.sh [tab delimited sample sheet] [input fastq dir (relative)] [output dir (relative)] [PAIRED_END|SINGLE_END]
  ```
* `[tab delimited sample sheet]` is the name of the sample sheet (`.txt` file) of fastq.gz file locations and associated sample names created during the setup stage.
* `[input fastq dir (relative)]` is the location of the directory containing the fastq.gz files relative to the current directory e.g. `trimmed_fastq/` (note the trailing “/”). This is the directory which was created and populated during the setup stage.
* Similarly `[output dir (relative)]` is the location of the directory where the output data is to be stored, relative to the current directory e.g. `arriba_output/` (note the trailing “/”).
* `[PAIRED_END|SINGLE_END]` specifies whether the input data is paired-end or single-end.
* Please edit the script header to assign the correct account name to the sbatch run and the correct number of jobs in the array, and jobs to be simultaneously performed. This can usually be defined by the number of rows in the sample sheet e.g. `cat sample_sheet.txt | wc -l`.   
  E.g. this example runs samples 1-10 from the sample sheet, running two samples at a time.
  ```
  #SBATCH --array=1-10%2
  ```
* Run the script using your custom input and specify either `SINGLE_END` for single-ended data or `PAIRED_END` for paired end data e.g.:
  ```
  sbatch ./arriba_run.sh sample_sheet.txt trimmed_fastq/ arriba_output/ PAIRED_END
  sbatch ./arriba_run.sh sample_sheet.txt trimmed_fastq/ arriba_output/ SINGLE_END
  ```
* Resulting data is saved to the defined output directory including `.bam`, `.bam.bai`, `.pdf` reports from `draw_fusions.R`, and `.tsv` files containing detected fusions and discarded fusion calls.
* Helper `tsv_conversion.R` script can be used to convert `.tsv` output files into `.xlsx` files for easy manual review. `tsv_conversion.R` requires editing to include file input and output paths.
