# Introduction

Tree House Explorer (THEx) is a novel phylogenomic genome browser that hosts a growing collection of interactive dashboards. It was developed using [Plotly's](https://plotly.com/) open-source framework [Dash](https://dash.plotly.com/) for building extremely powerful and customizable analytical web applications.

# THEx on Windows

THEx for Windows now ships with THExBuilder. However, Trimal and IQ-Tree are not included in the dependencies on Conda, so those have to be manually installed and the paths to the executables provided to the --trimal-path and --iqtree-path arguments. These parameters are also available to Mac and Linux users, so local installations of the two programs can also be used if desired.

# Browser Support

THEx is supported by most major browsers (Google Chrome, Safari, Firefox, etc.) except Internet Explorer.

# Conda Installation

Steps:

1. Install [Miniconda](https://docs.conda.io/en/latest/miniconda.html)
   - Windows 10 installation [documentation](https://docs.conda.io/projects/conda/en/latest/user-guide/install/windows.html)
   - Mac OS installation [documentation](https://docs.conda.io/projects/conda/en/latest/user-guide/install/macos.html)
   - Linux installation [documentation](https://docs.conda.io/projects/conda/en/latest/user-guide/install/linux.html)
2. Add required channels
   > $ conda config --add channels bioconda
   >
   > $ conda config --add channels conda-forge
3. Create a new conda environment
   > $ conda create -n thex_env
4. Activate conda environment
   > $ conda activate thex_env
5. Install THEx
   > $ conda install thex -c ajharris_2374