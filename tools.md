#### GEA wraps the following tools:
1. Assembly (raw input only)
a. [shovill](https://github.com/tseemann/shovill) settings: --trim
b. [SKESA](doi.org/10.1186/s13059-018-1540-z) default settings. Contigs annotated as 'Circ_' are annotated as plasmids and synthesized across the run to results/skesa_plasmids.fa
2. Annotation (raw input or contig input)
a. [plasmidfinder]() settings: -t 0.9 -l 0.8 -mp blastn
b. [MLST]() default settings (run for both species when the GEAbash -t option is set to both)
* [SerotypeFinder]() for ecoli. Settings.
* [Seqsero2]() for salmonella. Settings.
* [resfinder]() settings.
* [blast]() to search against the [5loci database](). Settings.
* [virulencefinder]() for ecoli. Settings.
* [EZClermont]() for ecoli. Settings.
* [fimtyper]() for ecoli. Settings.