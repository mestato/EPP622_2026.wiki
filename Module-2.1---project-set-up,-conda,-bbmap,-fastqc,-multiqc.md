Groups of Students 

Group 1 | Group 2 | Group 3 | Group 4 | Group 5 | LabDemo
-- | -- | -- | -- | -- | --
Somnath Aryal | Rachel Salani | Sydney Reeves | Areli Gonzalez-Sandoval | Nandiny Ghosh | Meg
Mai Abdelmotaleb | Laura Dixson | Jacob Padilla Zamora | Anugya Bhattarai | Lark Trott | 
Eshita Shahanaz | Skylar Calkins | Lily Cooper | Ainun Nadhifah | Amanda Penicks | 
Marne Quigg | Jigyasa Somani | Ryan Kucera | Kalyssa McNutt | Emily Walker | 
Dusty Prater | Bryan Nsoh | Ella Pollock | Alyssa Counce | Alexandra Duckworth | 
 | | | | | | 21_FP_OH_FSB_F_1
 | | | | | | 21_FP_OH_FSB_F_10
 | | | | | | 21_FP_OH_FSB_F_11
 | | | | | | 21_FP_OH_FSB_F_12
 | | | | | | 21_FP_OH_FSB_F_13
 | | | | | | 21_FP_OH_FSB_F_14
 | | | | | | 21_FP_OH_FSB_F_15
 | | | | | | 21_FP_OH_FSB_F_16
 | | | | | | 21_FP_OH_FSB_F_17
 | | | | | | 21_FP_OH_FSB_F_18
 | | | | | | 21_FP_OH_FSB_F_19


Each group has 10 files and a fun easter egg courtesy of Zane.

## Project set up
Log in and navitage to our class project directory. Project directories have much more space than home directories.

```
ssh <yourusername>@sphinx.ag.utk.edu
cd /lustre/isaac24/proj/UTK0505/
```
Create a folder to hold your lab work and lets start building some organizational structure.
```
mkdir <yourusername>
cd <yourusername>
mkdir raw_data
mkdir analyses
cd raw_data
```
Copy the ten files you have been assigned into your raw_data folder.
```copy_files.sh
for file in /lustre/isaac24/proj/UTK0505/module2_data/lab_data/*fastq.gz
do
	echo $file
	cp $file .
done
```

Make your raw data read only

[Learn about permissions](https://www.linuxfoundation.org/blog/blog/classic-sysadmin-understanding-linux-file-permissions)

```
chmod u-w *gz
cd ..
chmod u-w raw_data
```
Now try to delete. It should fail. 

OR better yet, [symbolically link]() the files. Important points about symbolic links:
* Use the -s flag every time or bad things can happen
* Use ls to determine both which "files" are actually symbolic links and where they are pointing

Open up permissions, delete the copies, make symbolic links. 
```
cd raw_data
cp copy_data.sh link_data.sh
```
Modify link_data.sh
```
for file in /lustre/isaac24/proj/UTK0505/module2_data/lab_data/*fastq.gz
do
	echo $file
	ln -s $file .
done
```

Now run it
```
bash link_data.sh
ls -la
```

## Miniconda set up

**If you already have a working anaconda, miniconda, or mamba installation, skip the install**

First, make sure your SCRATCHDIR variable is set to the isaac24 scratch location in your ~/.bashrc

```bash

# add to your ~/.bashrc
export SCRATCHDIR="/lustre/isaac24/scratch/<your username here>"
source ~/.bashrc
echo $SCRATCHDIR
```
Don't try to move on with this lab until `echo $SCRATCHDIR` returns `/lustre/isaac24/scratch/<your username here>`


Now install miniconda with its files living in scratch instead of your home directory.

```bash
mkdir -p $SCRATCHDIR/miniconda3
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O $SCRATCHDIR/miniconda3/miniconda.sh
bash $SCRATCHDIR/miniconda3/miniconda.sh -b -u -p $SCRATCHDIR/miniconda3
rm $SCRATCHDIR/miniconda3/miniconda.sh
source $SCRATCHDIR/miniconda3/bin/activate
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
$SCRATCHDIR/miniconda3/bin/conda init
source .bashrc
```

Close and reopen a new terminal. Check that everything is working with 
```
conda list
```

[Getting Started with Conda](https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html)

---
> Essential Conda Command List

> Create a new environment:
> ```bashconda create --name my_env python=3.11```
---
Use code with caution.(Replaces my_env with your desired name and specifies the Python version).List all environments:bashconda env list
Use code with caution.(or conda info --envs). The active environment will have an asterisk * next to it.Activate an environment:bashconda activate my_env
Use code with caution.Deactivate the current environment:bashconda deactivate
Use code with caution.Delete an environment:bashconda env remove --name my_env
Use code with caution. [[1](https://docs.olcf.ornl.gov/software/python/conda_basics.html)] (https://docs.olcf.ornl.gov/software/python/conda_basics.html), [[2](https://docs.conda.io/docs/user-guide/getting-started.html)] (https://docs.conda.io/docs/user-guide/getting-started.html)2. Managing PackagesBefore installing packages, make sure you have activated the environment you want to change. [[1](https://docs.conda.io/docs/user-guide/getting-started.html)] (https://docs.conda.io/docs/user-guide/getting-started.html)Install a package:bashconda install numpy
Use code with caution.Install from a specific channel:bashconda install -c conda-forge requests
Use code with caution.(The -c flag tells Conda to search a specific repository like conda-forge).List installed packages in the active environment:bashconda list
Use code with caution.



## Bbmap for coverage
## Fastqc
## Multiqc

