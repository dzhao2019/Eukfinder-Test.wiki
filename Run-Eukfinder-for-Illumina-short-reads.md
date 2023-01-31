<p>R1=test_p.1.fastq</p>
<p>R2=test_p.2.fastq</p>
<p>unR=test_un.fastq</p>
<p>ctfgP=test_centrifuge_P</p>
<p>ctfgUP=test_centrifuge_UP</p>
<p>out=test_euk</p>
<p>PlastDB=PlastDB_full_Jun2020/PlastDB_Jun2020.fasta.nal</p>
<p>PlastMap=PlastDB_Jun2020_map.txt</p>
<p>ctfgDB=Centrifuge_NewDB_Sept2020</p>
<p>Acc2TaxDB=Acc2Tax_Feb122021/</p>

<p>eukfinder.py short_seqs --r1 $R1 --r2 $R2 --un $unR --pclass $ctfgP --uclass $ctfgUP -o $out -n 24 -z 6 -t False --max_mem 100 -p $PlastDB -m $PlastMap -a $Acc2TaxDB -e 0.01 --pid 80 --cov 30 --cdb $ctfgDB&nbsp; --mhlen 40</p>

<p>### Use 'eukfinder.py short_seqs -h ' for help message</p>
<p>### Set '-t T' if it is the first time the program is used</p>
