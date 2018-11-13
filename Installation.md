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

1. Follow the [official instructions](https://conda.io/docs/user-guide/install/linux.html).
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

## Install FSL
[FSL](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FSL) is a useful library for MRI, fMRI and other brain imaging techniques.

1. Follow the [official instructions](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FslInstallation/Linux).

## Install FreeSurfer
[FreeSurfer](https://surfer.nmr.mgh.harvard.edu/) is a processing and analyzing tool created for human brain MRI.

1. Follow the [official instructions](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall).
2. At the step where you have to create the environment variable `SUBJECTS_DIR`, make sure to choose an accessible folder, it will be used by Forward too. (The path can be changed at any time)

## Install Matlab
Some Nipype workflows require an up and running version of Matlab. We will not go through the process of installing it. If you do not have it, see with your administration to get a license key.

## Install SPM12
[SPM](https://www.fil.ion.ucl.ac.uk/spm/) is a toolbox used for analyzis of brain imaging data.

1. Download the toolbox.
```shell
cd ~/Downloads
wget "http://www.fil.ion.ucl.ac.uk/spm/download/restricted/eldorado/spm12.zip"
```
2. Unzip the archive inside the MAtlab toolbox directory.
```shell
sudo unzip ~/Downloads/spm12.zip -d /usr/local/MATLAB/{VERSION}/toolbox/
```
3. Add the following line to the `.bashrc` file.
```shell
export SPM_PATH=/usr/local/MATLAB/{VERSION}/toolbox/spm12/
```
4. Add the following lines to the `startup.m` file.
```matlab
%----------- SPM12 -----------
spm_path = getenv('SPM_PATH');
if spm_path,
   addpath(spm_path);
end
```
5. Test if SPM is correctly installed.
```shell
matlab -r "spm fmri"
```

## Install ANTs
[ANTs](http://stnava.github.io/ANTs/) is a tool used for registration, segmentation  and other MRI analysis.

1. Download the last release from [the Github](https://github.com/ANTsX/ANTs/releases).
2. Uncompress it under `usr/local/ants`.
3. Add the following lines to the `.bashrc` file.
```shell
export PATH=/usr/local/ants/bin:$PATH
export ANTSPATH=/usr/local/ants/bin/
```

## Install AFNI
[AFNI](https://afni.nimh.nih.gov/afni/) is a software developped for fMRI analysis.

1. Follow the [official instructions](https://afni.nimh.nih.gov/pub/dist/doc/htmldoc/background_install/main_toc.html) (This takes a long time to install R so let it run over night).
2. If you want to reset bash as your default shell, type:
```shell
chsh -s /bin/bash
```

## Install Gmsh and GetDP
[Gmsh](http://gmsh.info/) is a finite element software and [GetDP](http://getdp.info/) is a finite element solver.

1. Follow the [official instructions](https://gitlab.onelab.info/getdp/getdp/wikis/GetDP-compilation).

## Install MNE
[MNE](https://martinos.org/mne/stable/index.html) is a Python software for visualization and analysis of MEG, EEG and other neurophysiological data.

1. Install it from PyPI.
```shell
pip install mne
```

## Install SuperLU
[SuperLU](http://crd-legacy.lbl.gov/~xiaoye/SuperLU/) is a general purpose library for the direct solution of large, sparse, nonsymmetric systems of linear equations. It is required by MeshFix.

1. Install cmake.
```shell
sudo apt install cmake
```
2. Download SuperLU from Github.
```shell
cd ~/Downloads
wget -o superlu.zip "https://github.com/xiaoyeli/superlu/archive/master.zip"
```
3. Unzip it.
```shell
unzip superlu.zip
```
4. Go under the uncompressed folder and build the program.
```shell
mkdir build
cd build
cmake ..
make
sudo make install
```

## Install MeshFix
[MeshFix](https://github.com/fangq/meshfix) is a useful tool for repairing and cleaning your mesh.

1. Download MeshFix from Github.
```shell
cd ~/Downloads
wget -o meshfix.zip "https://github.com/MarcoAttene/MeshFix-V2.1/archive/master.zip"
```
2. Unzip it.
```shell
unzip meshfix.zip
```
3. Go under the uncompressed folder and build the program.
```shell
mkdir build
cd build
cmake ..
make
```
4. Move the `meshfix` file under the install directory you want (i.e. `/usr/local/meshfix`)
```shell
mv meshfix /usr/local/meshfix/
```
5. Add the following line to the `.bashrc` file.
```shell
export PATH=/usr/local/meshfix:$PATH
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
5. Test if Nipype is installed. In a Python shell type:
```python
import nipype
```

## Install Forward
Now that you have installed all the dependencies, you can proceed to the installation of Forward.

1. Download it from the Github.
```shell
cd ~/Downloads
wget -o forward.zip https://github.com/CyclotronResearchCentre/forward/archive/master.zip
```
2. Unzip it.
```shell
unzip forward.zip
```
3. Go inside of the uncompressed directory and install the package.
```shell
python setup.py install
```