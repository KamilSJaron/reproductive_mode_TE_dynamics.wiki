In the empirical data, the asexuals reduce TEs by ca 17.5 (for all) - 23.5% (ca 9 copies lost for full-length TEs (active)) depending on what we look at.


**Scripts in can be found in the /empirics folder.**


### Gather reads

Reads downloaded from the SRA (BioProject identifier [PRJNA308843](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA308843/))


- rename sra according to samples:
```
for file in *.sra; do read line;  mv -v "${file}" "${line}";  done < ../Names.txt 
```
- convert sra to fastq:
```
for f in *.sra; do ~/Software/sratoolkit.2.5.7-ubuntu64/bin/fastq-dump.2.5.7 --gzip --split-3 $f; done
```


### Raw read quality filtering and processing:

- removing adapter sequences (script by Dan Rice):
```
trim_adaptor_seqs.py
```
- read quality trimming:
```
jobscript_trimmomatic.sh
```
- merge reads of mated sexual strains and and renaming:
```
merge_sexpair_reads.sh
```
- creation of 'artifical' non-overlapping paired-end reads to allow usage for insertion pipeline
```
merge_reads.sh
```
```
splitreads.sh
```


### TE abundance estimates

- identification of TE content and positions in the ancestral 'starting' strain W303 genome using RepeatMasker and a curated yeast TE library: 
```
 ~/Software/RepeatMasker406/RepeatMasker -nolow -lib sac_cer_TE_seqs_bergman.fasta -gccalc -s -cutoff 200 -no_is -nolow -norna -gff -u -engine rmblast -pa 8 w303_ref.fasta
```

- mapping reads to the masked W303 genome with appended TE library with bwa-mem and get coverage for each element (following PopoolationTE2 guidelines):
```
map_reads_get_coverage.sh
```
- to calculate fraction of reads mapping
```
read_stat_processing.sh
```


### TE insertion estimates

- run the McClintock pipeline to get TE insertion estimates (run on Vital-it cluster)
```
modules_mcclintock.sh
```
```
run_McClintock_pipe.sh
```


- get coverage for each sample from McClintock generated bwa mapping:
```
find ./w303_ref/ -name '*.sorted.bam' -exec sh -c 'bedtools genomecov -d -ibam $0 -g w303_ref/reference/w303_ref.fasta > $0.cov' {} \; find ./w303_ref/ -name '*.cov' -exec cp {} ./coverage/ \;

```
- calculate median coverage from these files
```
for f in *.cov; do sort -n -k3 $f | awk -v var="$f" ' { a[i++]=$3; } END { print var,a[int(i/2)];}' | sed 's/.sort.bam.cov//g' | sed 's/\(.*\)-/\1 /'; done >> cov.median
```


