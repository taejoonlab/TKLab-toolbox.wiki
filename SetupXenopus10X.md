# Setup the programs
## Download cellranger-3 and bcl2fastq2.
```bash
taejoon_kwon@tk-1:~/$
taejoon_kwon@tk-1:~/$ cd work/src
taejoon_kwon@tk-1:~/work/src$ gsutil -m cp  gs://tklab-10x/src/cellranger-3* .
Copying gs://tklab-10x/src/cellranger-3.1.0.tar.gz...
- [1/1 files][  1.1 GiB/  1.1 GiB] 100% Done  71.4 MiB/s ETA 00:00:00           
Operation completed over 1 objects/1.1 GiB.                                      
taejoon_kwon@tk-1:~/work/src$ gsutil -m cp  gs://tklab-10x/src/*.deb .
Copying gs://tklab-10x/src/bcl2fastq2_0v2.20.0.422-2_amd64.deb...
Copying gs://tklab-10x/src/bcl2fastq_1.8.4-2_amd64.deb...                       
/ [2/2 files][  1.8 MiB/  1.8 MiB] 100% Done                                    
Operation completed over 2 objects/1.8 MiB.                                      
taejoon_kwon@tk-1:~/work/src$ ls
bcl2fastq2_0v2.20.0.422-2_amd64.deb  bcl2fastq_1.8.4-2_amd64.deb  cellranger-3.1.0.tar.gz
taejoon_kwon@tk-1:~/work/src$
```

## Install bcl2fastq2
```
taejoon_kwon@tk-1:~/work/src$ sudo dpkg -i bcl2fastq2_0v2.20.0.422-2_amd64.deb 
Selecting previously unselected package bcl2fastq2.
(Reading database ... 60321 files and directories currently installed.)
Preparing to unpack bcl2fastq2_0v2.20.0.422-2_amd64.deb ...
Unpacking bcl2fastq2 (0v2.20.0.422-2) ...
Setting up bcl2fastq2 (0v2.20.0.422-2) ...
```

The .deb file above was created by RPM package using alien package as below.
```
$ wget http://sapac.support.illumina.com/content/dam/illumina-support/documents/downloads/software/bcl2fastq/bcl2fastq2-v2-20-0-linux-x86-64.zip
$ sudo apt-get install unzip alien
$ unzip bcl2fastq2-v2-20-0-linux-x86-64.zip 
$ sudo alien bcl2fastq2-v2.20.0.422-Linux-x86_64.rpm 
$ sudo dpkg -i ./bcl2fastq2_0v2.20.0.422-2_amd64.deb 
```

## Install (untar) cellranger-3
```
taejoon_kwon@tk-1:~/work/src$ tar xvzf cellranger-3.1.0.tar.gz
...
taejoon_kwon@tk-1:~/work/src$
```

# Setup the database
```bash
taejoon_kwon@tk-1:~/work$ rm XENLA_10X.tgz_.gstmp 
taejoon_kwon@tk-1:~/work$ gsutil -m cp gs://tklab-10x/XENLA_10X.tgz .
Copying gs://tklab-10x/XENLA_10X.tgz...
\ [1/1 files][  8.4 GiB/  8.4 GiB] 100% Done  63.9 MiB/s ETA 00:00:00           
Operation completed over 1 objects/8.4 GiB.                                      
taejoon_kwon@tk-1:~/work$ tar xvzf XENLA_10X.tgz 
...
taejoon_kwon@tk-1:~/work$ 
```
# Run mkfastq 
```bash
#!/bin/bash
CR="~/src/10X/cellranger-3.1.0/cellranger"

ID="sample_id"
INPUT_DIR="./SeqRunDIR"

$CR mkfastq --id=$ID --run=$INPUT_DIR --csv="samplesheet-"$ID".csv"
```

* You should know the index info about this. 
* If you do not know, run this script with arbitrary ID info, then use the barcode of 'Undetermined' FASTQ file (on their headers). Check them on 'chromium-indexes-sc3.csv' (available on GitHub) to find the right name of used Index.

# Run count
```bash
#!/bin/bash
ID="sample_id"
FASTQ_DIR="sample_id/outs/fastq_path/HABCDEFG/sample_id"

REF="../XENLA_10X/XENLA_GCA001663975v1_XBv9p2"

# Set expected cell number
EXP_CELLS=5000

# Set the chemistry
SC_CHEM="SC3Pv2"
~/src/10X/cellranger-3.1.1/cellranger count --id=$ID"_count" --transcriptome=$REF\
    --fastqs=$FASTQ_DIR --sample=$ID \
    --chemistry=$SC_CHEM --expect-cells=$EXP_CELLS
```

# Repository
* https://github.com/taejoonlab/TKLab-toolbox/tree/master/10x