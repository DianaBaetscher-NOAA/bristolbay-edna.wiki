19 January 2023

Wes tried an alternative analysis method since the standard input with cutadapt and DADA2 wasn't producing any blast results.

He flashed the R1 and R2 files; got ~10% reads combined, and then ran those through DADA2.

I blasted the resulting ASV file from Wes on the eDNA VM using the following parameters:

`[diana.baetscher@akc0ss-vu-134 data]$ blastn -db nt -query asv_fasta_bristolbay2022.fa -perc_identity 96 -qcov_hsp_perc 80 -num_threads 10 -out bristolbay2022_Wes_ASVs.out -outfmt "6 qseqid sseqid pident length mismatch gapopen qstart qe
nd sstart send evalue bitscore sscinames staxids"`

I'll run the blast results through taxonkit to complete the taxonomy:

### Taxonkit

# activate conda env

    [diana.baetscher@akc0ss-vu-134 data]$ conda activate cutadaptenv
    (cutadaptenv) [diana.baetscher@akc0ss-vu-134 data]$ which taxonkit
    ~/.conda/envs/cutadaptenv/bin/taxonkit


# run taxonkit
# and then limit the number of lineage names

(cutadaptenv) [diana.baetscher@akc0ss-vu-134 csv_outputs]$ cat bristolbay2022_Wes_ASVs.out | taxonkit lineage -c -i 14 > bristolbay2022_taxonomy.out

22:57:59.086 [WARN] taxid 2978582 not found
22:57:59.088 [WARN] taxid 2978582 not found
22:57:59.088 [WARN] taxid 2978582 not found
22:57:59.091 [WARN] taxid 2978582 not found
22:57:59.091 [WARN] taxid 2978582 not found
22:57:59.091 [WARN] taxid 2978582 not found
22:57:59.123 [WARN] taxid 2978582 not found
22:57:59.123 [WARN] taxid 2978582 not found
22:57:59.124 [WARN] taxid 2978582 not found
22:57:59.126 [WARN] taxid 2978582 not found
22:57:59.126 [WARN] taxid 2978582 not found
22:57:59.126 [WARN] taxid 2978582 not found
22:57:59.142 [WARN] taxid 2978582 not found
22:57:59.143 [WARN] taxid 2978582 not found
22:57:59.143 [WARN] taxid 2978582 not found
22:57:59.147 [WARN] taxid 2978582 not found
22:57:59.147 [WARN] taxid 2978582 not found
22:57:59.147 [WARN] taxid 2978582 not found
22:57:59.147 [WARN] taxid 2978582 not found
22:57:59.147 [WARN] taxid 2978582 not found
22:57:59.147 [WARN] taxid 2978582 not found
22:57:59.147 [WARN] taxid 2978582 not found
22:57:59.148 [WARN] taxid 2978582 not found
22:57:59.148 [WARN] taxid 2978582 not found
22:57:59.150 [WARN] taxid 2978582 not found
22:57:59.151 [WARN] taxid 2978582 not found
22:57:59.151 [WARN] taxid 2978582 not found
22:57:59.154 [WARN] taxid 2978582 not found
22:57:59.154 [WARN] taxid 2978582 not found
22:57:59.154 [WARN] taxid 2978582 not found
22:57:59.162 [WARN] taxid 2978582 not found
22:57:59.170 [WARN] taxid 2973616 not found
22:57:59.171 [WARN] taxid 2895496 was deleted
22:57:59.171 [WARN] taxid 2933816 not found
22:57:59.171 [WARN] taxid 2895496 was deleted
22:57:59.171 [WARN] taxid 2895496 was deleted

    (cutadaptenv) [diana.baetscher@akc0ss-vu-134 csv_outputs]$ taxonkit reformat bristolbay2022_taxonomy.out -i 16 > bristolbay2022_CytB_96perc_taxlineage.txt
