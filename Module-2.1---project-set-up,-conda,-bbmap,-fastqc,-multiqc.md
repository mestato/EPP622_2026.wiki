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

## Conda set up

**If you already have a working conda installation, skip the install**


## Bbmap for coverage
## Fastqc
## Multiqc

