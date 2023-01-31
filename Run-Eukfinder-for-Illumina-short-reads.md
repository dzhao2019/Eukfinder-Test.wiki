R1=test_p.1.fastq
R2=test_p.2.fastq
unR=test_un.fastq
ctfgP=test_centrifuge_P
ctfgUP=test_centrifuge_UP
out=test_euk
PlastDB=PlastDB_full_Jun2020/PlastDB_Jun2020.fasta.nal
PlastMap=PlastDB_Jun2020_map.txt
ctfgDB=Centrifuge_NewDB_Sept2020
Acc2TaxDB=Acc2Tax_Feb122021/

eukfinder.py short_seqs --r1 $R1 --r2 $R2 --un $unR --pclass $ctfgP --uclass $ctfgUP -o $out -n 24 -z 6 -t False --max_mem 100 -p $PlastDB -m $PlastMap -a $Acc2TaxDB -e 0.01 --pid 80 --cov 30 --cdb $ctfgDB  --mhlen 40

# Use 'eukfinder.py short_seqs -h ' for help message
# Set '-t T' if it is the first time the program is used

