In the empirical data, the asexuals reduce TEs by ca 17.5 (for all) - 23.5% (ca 9 copies lost for full-length TEs (active)) depending on what we look at.

TODO: details, juicy details. Methods, link it to scripts too.

Scripts in can be found in [https://github.com/KamilSJaron/reproductive_mode_TE_dynamics/tree/master/empirics](emipirics)

Reads downloaded from the SRA (BioProject identifier [PRJNA308843](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA308843/))


- rename sra according to samples:
```
for file in *.sra; do read line;  mv -v "${file}" "${line}";  done < ../Names.txt 
```

- convert sra to fastq:
```
for f in *.sra; do ~/Software/sratoolkit.2.5.7-ubuntu64/bin/fastq-dump.2.5.7 --gzip --split-3 $f; done
```

Raw reads were quality filtered by first removing adapter sequences (script provided by Dan Rice), followed by removing the first 10 bases and quality trimming using trimmomatic.
The reads from mated pairs of sexual strains were then merged into one file for each strain and generation combination, which were subsequently named to 2A-5A, 2D-5D, 2C-5C, 2F-5F followed by the generation tag (e.g. 2A-5A-810).

- read trimming:
```
jobscript_trimmomatic.sh
```
- adapter filtering:
```
trim_adaptor_seqs.py
```
- merge sex strains reads:
```
merge_sexpair_reads.sh
```
The insertion detection pipeline required non-overlapping paired-reads with insert, and a large fraction of paired reads in this study were overlapping, ‘artificial’ non-overlapping paired-reads were constructed. First, all overlapping reads were merged using PEAR v0.9.6 with standard parameters. Typically, the paired reads were overlapping about 16 bp. These merged reads were split in half and 20 bp deleted from each read at the overlapping ends using fastx_trimmer, which resulted in read lengths of about 72 bp. These ‘artificial’ non-overlapping read pairs where afterwards merged with the original read set that was non-overlapping. 

- merge overlapping reads: merge_reads.sh
- split again and delete 20 bp and merge with non-overlapping: splitreads.sh

A S. cerevisiae specific, curated and updated TE library that contained all consensus sequences of all TE families found in this species, was gathered from (20). With this library, TE content and positions were identified in the W303 genome using RepeatMasker. 

```
 ~/Software/RepeatMasker406/RepeatMasker -nolow -lib sac_cer_TE_seqs_bergman.fasta -gccalc -s -cutoff 200 -no_is -nolow -norna -gff -u -engine rmblast -pa 8 w303_ref.fasta
```

For overall TE abundance estimates, the fraction of reads mapped to TEs out of total mappable reads was calculated. For that, the TE library was appended to the masked W303 genome and all reads for all strains and generations were mapped using BWA-MEM with standard parameters (28). For all samples, mean per-base coverage was checked with bedtools genomecov (29), upon which 3D-90 was excluded from all further analyses, as coverage was lower than one-fold for this sample. Following stat-reads from the PopoolationTE2 program (30) was utilized to extract the number of total mapped reads and reads mapped to TEs.

- mapping with bwa:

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

