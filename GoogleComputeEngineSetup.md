# From scratch

## Set Up Git Repository
```bash
$ cd ~
$ mkdir git
$ cd git/
$ git clone https://github.com/taejoonlab/TKlab-toolbox.git
```

## Update all installed packages
```bash
$ sudo apt-get update
$ sudo apt-get dist-upgrade
$ sudo apt-get autoremove
```

## Install Albacore for MinION data
You can download a whl file from https://community.nanoporetech.com/downloads or gs://tklab-ngs/tools/.
```bash
$ sudo apt install python3-pip
$ pip3 install ont_albacore-2.3.1-cp36-cp36m-manylinux1_x86_64.whl
```

Check your installation by running 'read_fast5_basecaller.py'.

## Install Guppy for MinION data
For GPU, Nvidia driver is better supported on xenial (16.04 LTS). Create the VM instance with xenial, not bionic (18.04 LTS).

```bash
$ ~/git/TKLab-toolbox/setup/install-cuda-xenial.sh
$ ~/git/TKLab-toolbox/setup/install-ont.sh
```

## Install Cell Ranger for 10X 
Download bcl2fastq from Illumina (http://sapac.support.illumina.com/sequencing/sequencing_software/bcl2fastq-conversion-software.html) and install.
```bash
$ wget http://sapac.support.illumina.com/content/dam/illumina-support/documents/downloads/software/bcl2fastq/bcl2fastq2-v2-20-0-linux-x86-64.zip
$ sudo apt-get install unzip alien
$ unzip bcl2fastq2-v2-20-0-linux-x86-64.zip 
$  sudo alien bcl2fastq2-v2.20.0.422-Linux-x86_64.rpm 
$  sudo dpkg -i ./bcl2fastq2_0v2.20.0.422-2_amd64.deb 
```

Download cellranger from 10X Genomics (https://support.10xgenomics.com/single-cell-gene-expression/software/downloads/latest) or gs://tklab-ngs/tools/ and Install.
```bash
$ curl -o cellranger-2.2.0.tar.gz "http://cf.10xgenomics.com/releases/cell-exp/cellranger-2.2.0.tar.gz?(with encrypted code)"
$ tar xvzf cellranger-2.2.0.tar.gz 
```
## Install MiniConda
```bash
$ ./TKlab-toolbox/setup/install-Miniconda.sh
```

There are three questions. First question is for the license agreement.
```
Do you accept the license terms? [yes|no]
[no] >>>
``` 
Say **yes**.

Second question is for the installation path. If you do not have any specific preference, it will be installed on 'miniconda3' directory under your home directory.
```
Miniconda3 will now be installed into this location:
/home/(your ID)/miniconda3

  - Press ENTER to confirm the location
  - Press CTRL-C to abort the installation
  - Or specify a different location below

[/home/(your ID)/miniconda3] >>>
```
If you want to use the default setting, just **TYPE (ENTER)**. Otherwise, provide the path you want to install Miniconda.

The last question is to set up the PATH. By using this function, you can type all programs installed through conda, without providing the path information. 
```
Do you wish the installer to prepend the Miniconda3 install location
to PATH in your /home/taejoon_kwon/.bashrc ? [yes|no]
[no] >>> 
```
If you do not have any specific reason, just say ** yes**.

## Update Conda
```bash
$ conda update --all
```

If you run 'conda' for the first time after installation, you may see 'the command not found' error. 
(1) If you set up your PATH at the end of Miniconda installation (if you say 'yes' for the third question), just reload the setting as below (it will be automatically processed when you log in next time, so you do not need to do it each time).
```bash
$ . ~/.bashrc
```
(2) If you install Miniconda in different path, provide the full path to run conda script. 
```bash
$ /your_miniconda_path/conda update --all
```

## Install Bioconda packages
```bash
$ ./TKlab-toolbox/setup/install-bioconda.sh
```
See [[https://github.com/taejoonlab/TKlab-toolbox/blob/master/setup/install-bioconda.sh]] for the list of packages.