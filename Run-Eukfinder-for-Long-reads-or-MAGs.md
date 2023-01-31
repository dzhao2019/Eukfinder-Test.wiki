<p>input=your-contings.fasta</p>
<p>prefix=your_outname</p>
<p># path to databases</p>
<p>plastdb=PlastDB_Jun2020.fasta.nal</p>
<p>plastmap=PlastDB_Jun2020_map.txt</p>
<p>centrifuge=Centrifuge_NewDB_Sept2020</p>
<p>acc2tax=Acc2Tax_Feb122021/</p>

<p>python eukfinder.py long_seqs -l $input -n 48 -z 6 --mhlen 100 -t False \</p>
<p>&nbsp; &nbsp; &nbsp; -p $plastdb -m $plastmap -a $acc2tax -e 0.01 --pid 60 --cov 30 -o $prefix --cdb $centrifuge</p>

<p># Use 'eukfinder.py long_seqs -h ' for help message</p>
<p># Set '-t T' if it is the first time the program is used</p>