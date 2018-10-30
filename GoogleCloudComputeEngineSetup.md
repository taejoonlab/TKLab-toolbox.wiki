# From scratch

## Set Up Git Repository
```bash
$ cd ~
$ mkdir git
$ cd git/
$ git clone https://github.com/taejoonlab/TKlab-toolbox.git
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