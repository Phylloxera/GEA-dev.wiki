## Citation
The paper describing the GEA pipeline is in preparation. If you use GEA in published research, cite the GitHub page: https://github.com/Phylloxera/GEA-dev including version and date accessed. It is good practice to cite the [software](https://github.com/Phylloxera/GEA-dev/wiki/tools) wrapped by the GEA pipeline.
## Steps to run GEA on example data:
1. Download the container. E.g., curl -L -O https://github.com/Phylloxera/GEA-dev/releases/download/geacont/geacont.tgz
2. Extract the container to your $HOME/software directory. E.g., tar -xzvf geacont.tgz -C $HOME/software/
3. Extract the bash script to $HOME/software. E.g., apptainer exec $HOME/software/geacont cp /usr/local/src/GEAbash $HOME/software/
4. Download some test data (a few libraries from [Guragain et al., 2023](https://doi.org/10.1016/j.jfp.2022.100031)). E.g., 
5. 
