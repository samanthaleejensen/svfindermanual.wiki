This page assumes that you have already verified that you have access to the LUMPY-Express prerequisites. We will be using their location later when we build our config file so if you don't know that you have the necessary dependencies, see [Installing the LUMPY-Express dependencies on Hoffman2](https://github.com/samanthaleejensen/svfindermanual/wiki/Installing-the-LUMPY-Express-dependencies-on-Hoffman2).

You should be able to follow the first few steps of LUMPY installation without any problems on Hoffman2, since the `make` command for this package doesn't require any root access. The following will make the executable (see the [main LUMPY instructions](https://github.com/samanthaleejensen/svfindermanual/wiki/LUMPY/_edit) for example output):
```
git clone --recursive https://github.com/arq5x/lumpy-sv.git
cd lumpy-sv/
make all
```

When it finishes, move into the `bin/` folder that was created (`lumpy-sv/bin`) and you will be able to see the `lumpyexpress` executable:
```console
[samlj@login4 lumpy-sv]$ cd bin/
[samlj@login4 bin]$ ls
lumpy  lumpyexpress  lumpyexpress.config  lumpy_filter
[samlj@login4 bin]$ ▊
```
### CREATE LOCAL BIN
You should already have created your own `/bin` file when you downloaded Samblaster, but just in case you found a way around that, you should create one now since Hoffman2 does not give us write access to `/usr/bin` on the cluster. If you've already completed this step, skip to the [next section](#MOVE-EXECUTABLES-TO-BIN).

To create your `/bin`, navigate to where you would like this directory to be. Mine is in my home folder:
```console
[samlj@login4 bin]$ cd 
[samlj@login4 ~]$ ls
bin  lumpy-sv samblaster software
[samlj@login4 ~]$ cd bin/
/u/home/s/samlj/bin
```
You would create your own by navigating to the folder you'd like to be in and typing the following:

`mkdir bin`

In order to tell Hoffman2 where to look for commands, however, you will need to change your path variable in your `.bash_profile`, which is sort of the instruction manual for your account.

To view your `.bash_profile` file, make sure you are in your home directory:

`cd`
  
You should be able to see your `.bash_profile` with the command `ls -la`:
```console
[samlj@login4 ~]$ ls -la
total 164
drwx------  21 samlj wyan  4096 Aug 3 11:36  .
drwxr-xr-x 210 root  root 16384 Aug 3 11:30  .
-rw-------   1 samlj wyan 32614 Aug 2 01:44  .bash_history
-rw-r--r--   1 samlj wyan    33 Jun 3  2009  .bash_logout
-rw-r--r--   1 samlj wyan   157 Jul 20 12:10 .bash_logout
...
```

And open it with your preferred editor:
  
`vim .bash_profile`

You will need to make sure that your path variable maps to your newly created bin folder. Your `.bash_profile` should look something like the following:
```bash
  # .bash_profile

  # Get the aliases and functions
  if [ -f ~/.bashrc ]; then
            . ~/.bashrc
  fi

  # User specific environment and startup programs
  PATH=$PATH:$HOME/bin
  export PATH
  ```
Your `$PATH` variable will likely not be the same. If so, push `i` to get into INSERT mode in VIM and change it to match mine. Then type `ESC` to get out of INSERT mode and `:wq` to quit VIM.

### MOVE EXECUTABLES TO BIN  

Now you should move the LUMPY executables into this new bin:
  
`cp ~/lumpy-sv/bin/* ~/bin/.`

You will have to exit Hoffman2 and start a new session in order for these changes to be visible.

Once you begin your new session, you should be able to access these executables from anywhere on your user.

```console
[samlj@login4 ~]$ lumpy

Program: ********** (v 0.2.13)
Author:  Ryan Layer (rl6sf@virginia.edu)
Summary: Find structural variations in various signals.

Usage:   ********** [OPTIONS]

  Options:
	-g	Genome file (defines chromosome order)
	-e	Show evidence for each call
	-w	File read windows size (default 1000000)
	-mw	minimum weight for a call
	-msw	minimum per-sample weight for a call
	-tt	trim threshold
	-x	exclude file bed file
	-t	temp file prefix, must be to a writeable directory
	-P	output probability curve for each variant
	-b	output BEDPE instead of VCF
	-sr	bam_file:<file name>,
		id:<sample name>,
		back_distance:<distance>,
		min_mapping_threshold:<mapping quality>,
		weight:<sample weight>,
		min_clip:<minimum clip length>,
		read_group:<string>

	-pe	bam_file:<file name>,
		id:<sample name>,
		histo_file:<file name>,
		mean:<value>,
		stdev:<value>,
		read_length:<length>,
		min_non_overlap:<length>,
		discordant_z:<z value>,
		back_distance:<distance>,
		min_mapping_threshold:<mapping quality>,
		weight:<sample weight>,
		read_group:<string>

	-bedpe	bedpe_file:<bedpe file>,
		id:<sample name>,
		weight:<sample weight>
[samlj@login4 ~]$ lumpyexpress
Sourcing executables from /u/home/s/samlj/bin/lumpyexpress.config ...

Checking for required python modules (/u/local/apps/python/2.7.2/bin/python)...

usage:   lumpyexpress [options]

options:
     -B FILE  full BAM file(s) (comma separated) (required)
     -S FILE  split reads BAM file(s) (comma separated)
     -D FILE  discordant reads BAM files(s) (comma separated)
     -o FILE  output file [fullBam.bam.vcf]
     -x FILE  BED file to exclude
     -P       output probability curves for each variant
     -m INT   minimum sample weight for a call [4]
     -r FLOAT trim threshold [0]
     -T DIR   temp directory [./output_prefix.XXXXXXXXXXXX]
     -k       keep temporary files

     -K FILE  path to lumpyexpress.config file
                (default: same directory as lumpyexpress)
     -v       verbose
     -h       show this message

Error: -B is required
```

You will not need to repeat these steps again. 
