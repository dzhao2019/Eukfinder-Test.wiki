shell example:

# Read preparation
R1=Illumina_1.fastq
R2=Illumina_2.fastq
host=GCF_000001405.39_GRCh38.p13_genomic.fna
CentrifugeDB=Centrifuge_NewDB_Sept2020/
Adapter=TrueSeq2_NexteraSE-PE.fa

eukfinder.py read_prep --r1 $R1 --r2 $R2 -n 20 --hcrop 10 -l 15 -t 15 --wsize 40 --qscore 25 --mlen 40 --hg $host -o Eukfinder_output --cdb $CentrifugeDB -i$Adapter  --mhlen 40

