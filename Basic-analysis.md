17 January 2023

Kim moved the fastq files from the MiSeq to the VM. I'll do the basic bioinformatic workflow from there.

## Cutadapt

First thing: load cutadapt conda environment. The assumption is that you're operating from within the primary directory (bristolbay2022) unless otherwise noted.

`[diana.baetscher@akc0ss-vu-134 bristolbay2022]$ conda activate cutadaptenv`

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