17 January 2023

Kim moved the fastq files from the MiSeq to the VM. I'll do the basic bioinformatic workflow from there.

## Cutadapt

First thing: load cutadapt conda environment. The assumption is that you're operating from within the primary directory (bristolbay) unless otherwise noted.

`[diana.baetscher@akc0ss-vu-134 bristolbay]$ conda activate cutadaptenv`

rawdata files live here:

`/genetics/edna/workdir/bristolbay/20230111`

make a directory for the primer-trimmed files output from cutadapt:

`/genetics/edna/workdir/bristolbay2022/trimmed`

And the code for trimming:

    # set DATA= to the directory with the rawdata files
    DATA=/genetics/edna/workdir/bristolbay/20230111

    # below, the first set of () creates an array, containing n elements of the desired trimmed and unique names
    NAMELIST=$(ls ${DATA} | sed 's/e*_L001.*//' | uniq)
    echo "${NAMELIST}"

    # this provides the "basename" for the files, each of which has a read 1 and read 2

    # Iterate over all elements in the above array
    for i in ${NAMELIST}; do
       cutadapt --discard-untrimmed -g CTTCTCACTATAATRAC -G GTGAARGVCGAAAAATCG -o trimmed/${i}_R1.fastq.gz -p 
    trimmed/${i}_R2.fastq.gz "$DATA/${i}_L001_R1_001.fastq.gz" "$DATA/${i}_L001_R2_001.fastq.gz";
    done


=== Summary ===

Total read pairs processed:             22,054\
  Read 1 with adapter:                  21,973 (99.6%)\
  Read 2 with adapter:                  21,593 (97.9%)

== Read fate breakdown ==\
Pairs discarded as untrimmed:              511 (2.3%)\
Pairs written (passing filters):        21,543 (97.7%)

Total basepairs processed:     6,642,895 bp\
  Read 1:     3,320,296 bp\
  Read 2:     3,322,599 bp\
Total written (filtered):      5,735,224 bp (86.3%)\
  Read 1:     2,876,948 bp\
  Read 2:     2,858,276 bp

=== First read: Adapter 1 ===

Sequence: CTTCTCACTATAATRAC; Type: regular 5'; Length: 17; Trimmed: 21973 times

Minimum overlap: 3\
No. of allowed errors:\
1-9 bp: 0; 10-17 bp: 1

=== Second read: Adapter 2 ===

Sequence: GTGAARGVCGAAAAATCG; Type: regular 5'; Length: 18; Trimmed: 21593 times

Minimum overlap: 3\
No. of allowed errors:\
1-9 bp: 0; 10-18 bp: 1

`[diana.baetscher@akc0ss-vu-134 ~]$ cd /genetics/edna/workdir/bristolbay/trimmed/`

`[diana.baetscher@akc0ss-vu-134 trimmed]$ pigz -d *.gz`

## DADA2

Switching to the Rstudio server on the VM:

access the Rstudio server here: http://161.55.97.134:8787/

Output from DADA2 saved to `/home/diana.baetscher/git-repos/bristolbay-edna/Rmd/csv_outputs/`


## BLAST

From the `csv_outputs `directory, run the following:

    nohup blastn -db nt -query bristolbay_ASV_seqtab_nochim.csv -perc_identity 96 -qcov_hsp_perc 100 -num_threads 10 -out 
    ../blast_outputs/bristolbay_CytB_trimmed.out -outfmt "6 qseqid sseqid pident length mismatch gapopen qstart qend sstart send evalue bitscore 
    sscinames staxids"


Error:
(cutadaptenv) [diana.baetscher@akc0ss-vu-134 csv_outputs]$ blastn -db nt -query bristolbay_ASV_seqtab_nochim.csv -perc_identity 98 -qcov_hsp_perc 100 -num_threads 10 -out bristolbay_Cytb_blastn.out -outfmt "6 qseqid sseqid pident length mismatch gapopen qstart qend sstart send evalue bitscore sscinames staxids"
(cutadaptenv) [diana.baetscher@akc0ss-vu-134 csv_outputs]$ timed out waiting for input: auto-logout

I have now created empty blast files 2x. It's possible that the sequence data are trash. 

Let's look at just the R1 sequences.

Test blast the R1 ASV outputs:

 R1bristolbay_ASV_seqtab_nochim.csv

Also an empty file.

manually looking at the ASVs in nucleotide blast online = low % query coverage (~35%) and matches to off-target sequence.

## Taxonkit

