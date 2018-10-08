In the empirical data, the asexuals reduce TEs by ca 17.5 (for all) - 23.5% (ca 9 copies lost for full-length TEs (active)) depending on what we look at.

TODO: details, juicy details. Methods, link it to scripts too.

Reads downloaded from the SRA (BioProject identifier PRJNA308843)

RAW READS

- rename sra according to samples:

for file in *.sra; do read line;  mv -v "${file}" "${line}";  done < ../Names.txt 

find . -type f -exec mv '{}' '{}'.sra \;


- convert sra to fastq:

for f in *.sra; do ~/Software/sratoolkit.2.5.7-ubuntu64/bin/fastq-dump.2.5.7 --gzip --split-3 $f; done

Raw reads were quality filtered by first removing adapter sequences (script provided by Dan Rice), followed by removing the first 10 bases and quality trimming using trimmomatic.
The reads from mated pairs of sexual strains were then merged into one file for each strain and generation combination, which were subsequently named to 2A-5A, 2D-5D, 2C-5C, 2F-5F followed by the generation tag (e.g. 2A-5A-810).

- trimmomatic script in empirics folder: jobscript_trimmomatic.sh
- adapter filtering script in empirics folder: trim_adaptor_seqs.py
- merge script in empirics folder: merge_sexpair_reads.sh

The reads from mated pairs of sexual strains were then merged into one file for each strain and generation combination, which were subsequently named to 2A-5A, 2D-5D, 2C-5C, 2F-5F followed by the generation tag (e.g. 2A-5A-810).

