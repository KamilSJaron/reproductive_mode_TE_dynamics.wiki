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

- idenetification of TE content and positions in the ancestral 'starting' strain W303 genome using RepeatMasker and a curated yeast TE library: 
```
 ~/Software/RepeatMasker406/RepeatMasker -nolow -lib sac_cer_TE_seqs_bergman.fasta -gccalc -s -cutoff 200 -no_is -nolow -norna -gff -u -engine rmblast -pa 8 w303_ref.fasta
```

For overall TE abundance estimates, the fraction of reads mapped to TEs out of total mappable reads was calculated. For that, the TE library was appended to the masked W303 genome and all reads for all strains and generations were mapped using BWA-MEM with standard parameters (28). For all samples, mean per-base coverage was checked with bedtools genomecov (29), upon which 3D-90 was excluded from all further analyses, as coverage was lower than one-fold for this sample. Following stat-reads from the PopoolationTE2 program (30) was utilized to extract the number of total mapped reads and reads mapped to TEs.

- mapping reads to the masked W303 genome with appended TE library with bwa-mem:
```
TO ADD THIS
```

- get coverage for each sample from McClintock generated bwa mapping:
```
find ./w303_ref/ -name '*.sorted.bam' -exec sh -c 'bedtools genomecov -d -ibam $0 -g w303_ref/reference/w303_ref.fasta > $0.cov' {} \; find ./w303_ref/ -name '*.cov' -exec cp {} ./coverage/ \;

```

- to get fraction of reads mapped from bam files:

STAT-READS from PopoolationTE:
```
for f in *.bam; do java -jar ../../software/popte2-v1.10.04.jar stat-reads --bam $f --hier ../te-hierarchy.txt --output $f.read_stat.txt; done
```

Process output: read_stat_processing.sh


```
for f in *txt.2; do awk 'BEGIN{OFS="\t"}{print $0, FILENAME}' $f; done | grep 'reads_mapped_to_te_with_mq' | cut -f 3,4 | sed 's/.sort.bam.read_stat.txt.2//g' | sed 's/\(.*\)-/\1 /' > read_stats.txt
```

