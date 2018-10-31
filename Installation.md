# Introduction
Forward requires a lot of dependencies in order to work properly. This page will guide you through the whole process of installing each dependency on Linux (For Windows users, these stpes can be followed using WSL).

Before going further, make sure you have root access. Some of the steps must be performed with full permissions. If you are not familiar with UNIX and/or do not have the root access, contact your system administrator.

The instructions below are written on October 31th 2018 so there may be new versions of some programs.

# Prepare your system
## Make sure your system is up-to-date
```shell
sudo apt-get update && sudo apt-get upgrade
```

## Install Anaconda/Miniconda
If you are using WSL or do not have a large amount of free space on your disk, we recommand to use [Miniconda](https://conda.io/miniconda.html). Otherwise, it is easier to use [Anaconda](https://www.anaconda.com/) as it comes packed up with many needed packages right out of the box.

1. Follow the [official instrustions](https://conda.io/docs/user-guide/install/linux.html).
2. Reboot.
```shell
sudo reboot
```
3. Update and clean conda.
```shell
# For Anaconda
conda update conda && conda update anaconda && conda clean --packages --tarballs
# For Miniconda
conda update conda && conda update miniconda&& conda clean --packages --tarballs
```
4. Make sure all the needed packages are installed and up-to-date. (For Miniconda, you may need to install them first using the command `conda install -c miniconda {PACKAGE}`. The available packages are listed here.)
```shell
conda update python ipython ipython-notebook matplotlib networkx numpy scipy sphinx traits dateutil nose pydot
```

## Install Nipype
The main dependency of Forward is [Nipype](https://nipype.readthedocs.io/en/latest/). This package allows the easy creation of pipelines involving all the main neuroimaging tools such as Freesurfer and FSL. For now, some interfaces are only available under the [CRC fork](https://github.com/CyclotronResearchCentre/nipype).

1. Add conda-forge channel.
```shell
conda config --add channels conda-forge
```
2. Install the forked version.
```shell
pip install https://github.com/CyclotronResearchCentre/nipype/archive/master.zip
```
3. Install Python dependencies.
```shell
pip install nibabel rdflib nipy dipy
pip install --upgrade pygraphviz graphviz
```
4. Upgrade the dependencies.
```shell
pip install --upgrade nibabel nipype rdflib nipy dipy pygraphviz graphviz
```