#### v0 software:
1. Assembly (raw input only).  
a. [shovill](github.com/tseemann/shovill) v1.1.0 settings: --trim   
   - [BWA MEM](doi.org/10.48550/arXiv.1303.3997)
   - [FLASh](doi.org/10.1093/bioinformatics/btr507)
   - [KMC](doi.org/10.1093/bioinformatics/btx304)
   - [Lighter](doi.org/10.1186/s13059-014-0509-9)
   - [pigz](zlib.net/pigz/)
   - [Pilon](doi.org/10.1371/journal.pone.0112963)
   - [samclip](github.com/tseemann/samclip)
   - [SAMtools](doi.org/10.1093/gigascience/giab008)
   - [seqtk](github.com/lh3/seqtk)
   - [SPAdes](doi.org/10.1089/cmb.2012.0021)
   - [Trimmomatic](doi.org/10.1093/bioinformatics/btu170)
   - [Velvet](doi.org/10.1101/gr.074492.107)  
b. [SKESA](doi.org/10.1186/s13059-018-1540-z) v2.4.0 default settings. Contigs annotated as 'Circ_' are annotated as plasmids and synthesized across the run to results/skesa_plasmids.fa
2. Annotation (raw input or contig input)  
a. [PlasmidFinder](doi.org/10.1007/978-1-4939-9877-7_20) v2020-02-07 settings: -t 0.9 -l 0.8 -mp blastn  
b. [MLST](doi.org/10.1128/jcm.06094-11) v2023-02-06 default settings (run for both species when the GEAbash -t option is set to both)  
c. [SerotypeFinder](doi.org/10.1128/jcm.00008-15) v2018-09-24 for _E. coli_. Settings: -t 0.95 -l 0.8  
d. [SeqSero2](doi.org/10.1128/AEM.01746-19) v1.1 for _Salmonella_. Settings: -m k  
e. [ResFinder](doi.org/10.1093/jac/dkaa345) v4.3 settings: -acq -c -t 0.9 -l 0.8 -t_p 0.9 -l_p 0.8 -b blastn  
f. [BLAST+](doi.org/10.1186/1471-2105-10-421) v2.12 (blastn) to search against the [5loci database](https://github.com/Phylloxera/5loci) v2023-04-28. Settings: -task megablast -outfmt '6 std'.  
g. [VirulenceFinder](doi.org/10.1128/jcm.03617-13) v2020-02-06 for _E. coli_. Settings: -mp blastn -t 0.95 -l 0.80  
h. [Ezclermont](doi.org/10.1099/acmi.0.000143) v0.7 for _E. coli_ with default settings.  
i. [FimTyper](doi.org/10.1128/jcm.00737-17) v1.1 for _E. coli_. Settings: -k '95.0' -l 0.8  
j. [stats.sh](jgi.doe.gov/data-and-tools/software-tools/bbtools/bb-tools-user-guide/statistics-guide/) v2020-03-03

#### v1
##### additions:
1. Pre-assembly
a. [seqkit](doi.org/10.1002/imt2.191) v2.1.0. fq2fa, sort, head, and stats tools are used to size select down sample long sequencing reads to retain the longest n reads where n is set by the user. Default 16000
2. Assembly
a. [Flye](doi.org/10.1038/s41587-019-0072-8) v2.9.4 settings: --user specified input type
   - [intervaltree](github.com/ekg/intervaltree)
   - [lemon](http://lemon.cs.elte.hu/trac/lemon)
   - [libcuckoo](doi.org/10.1145/2592798.2592820)
   - [minimap2](doi.org/10.1093/bioinformatics/bty191)
   - [samtools](doi.org/10.1093/gigascience/giab008)
###### upgrades:
1. Assembly
a. [SPAdes](doi.org/10.1002/cpbi.102). v4.0.0 upgraded from v3.15. The default assembler used by shovill.
2. Annotation
a. [VirulenceFinder](doi.org/10.1128/jcm.03617-13) v3.0.1. Settings change: -b blastn
b. [ResFinder](doi.org/10.1093/jac/dkaa345) v4.6.0
c. [SeqSero2](doi.org/10.1128/AEM.01746-19) v1.3.1