## Citation
The paper describing the GEA pipeline is in preparation. If you use GEA in published research, cite the GitHub page: https://github.com/Phylloxera/GEA-dev including version and date accessed. It is good practice to cite the [software](https://github.com/Phylloxera/GEA-dev/wiki/tools) wrapped by the GEA pipeline.
## Steps to run GEA on example data:
1. Download the container. E.g., curl -L -O https://github.com/Phylloxera/GEA-dev/releases/download/geacont/geacont.tgz
2. Extract the container to your $HOME/software directory. E.g., tar -xzvf geacont.tgz -C $HOME/software/
3. Extract the bash script to $HOME/software. E.g., apptainer exec $HOME/software/geacont cp /usr/local/src/GEAbash $HOME/software/
4. Make a folder for putting your test data. E.g., mkdir geatest && cd geatest
5. Download some test data (a few libraries from [Guragain et al., 2023](https://doi.org/10.1016/j.jfp.2022.100031)). E.g., curl -L -O https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/029/433/975/GCF_029433975.1_ASM2943397v1/GCF_029433975.1_ASM2943397v1_genomic.fna.gz --next -L -O https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/029/434/035/GCF_029434035.1_ASM2943403v1/GCF_029434035.1_ASM2943403v1_genomic.fna.gz --next -L -O https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/029/434/335/GCF_029434335.1_ASM2943433v1/GCF_029434335.1_ASM2943433v1_genomic.fna.gz
6. Extract the assemblies. E.g., gunzip * && cd ..
7. Run the pipeline with default options. E.g., $HOME/software/GEAbash -I geatest
## Logging
The pipeline's progress is written to the console. This is fine for small assembly datasets. For larger or raw datasets, consider using [redirection](https://www.google.com/search?q=unix+redirection) and/or [backgrounding](https://www.google.com/search?q=unix+background+command).
## Databases
The GEA pipeline creates local copies of the databases that it uses to annotate genomes. These are placed in your $HOME/share folder.
## Results