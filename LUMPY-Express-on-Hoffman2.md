This page assumes that you have already verified that you have access to the LUMPY-Express prerequisites. We will be using their location later when we build our config file so if you don't know that you have the necessary dependencies, see [Installing the LUMPY-Express dependencies on Hoffman2](https://github.com/samanthaleejensen/svfindermanual/wiki/Installing-the-LUMPY-Express-dependencies-on-Hoffman2).

You should be able to follow the first few steps of LUMPY installation without any problems on Hoffman2, since the `make` command for this package doesn't require any root access. Just in case, however, I've included example output to help you tell if things are going wrong.

### DOWNLOAD AND MAKE SOFTWARE

First, download the software using git:

`git clone --recursive https://github.com/arq5x/lumpy-sv.git`

That should output something like this:
```console
[samlj@login4 ~]$ git clone --recursive https://github.com/arq5x/lumpy-sv.git
Initialized empty Git repository in /u/flashscratch/flashscratch2/s/samlj/lumpy-sv/.git/
remote: Enumerating objects: 3079, done.
remote: Total 3079 (delta 0), reused 0 (delta 0), pack-reused 3079
Receiving objects: 100% (3079/3079), 183.52 MiB | 69.88 MiB/s, done.
Resolving deltas: 100% (1647/1647), done.
Submodule 'lib/htslib' (https://github.com/samtools/htslib.git) registered for path 'lib/htslib'
Submodule 'scripts/bamkit' (https://github.com/cc2qe/bamkit.git) registered for path 'scripts/bamkit'
Initialized empty Git repository in /u/flashscratch/flashscratch2/s/samlj/lumpy-sv/lib/htslib/.git/
remote: Enumerating objects: 16, done.
remote: Counting objects: 100% (16/16), done.
remote: Compressing objects: 100% (13/13), done.
remote: Total 10342 (delta 6), reused 8 (delta 1), pack-reused 10326
Receiving objects: 100% (10342/10342), 7.75 MiB | 7.39 MiB/s, done.
Resolving deltas: 100% (7212/7212), done.
Submodule path 'lib/htslib': checked out 'd2d9c76ade2df2b63b9cf79ae8decda1dfadc042'
Initialized empty Git repository in /u/flashscratch/flashscratch2/s/samlj/lumpy-sv/scripts/bamkit/.git/
remote: Enumerating objects: 66, done.
remote: Total 66 (delta 0), reused 0 (delta 0), pack-reused 66
Unpacking objects: 100% (66/66), done.
Submodule path 'scripts/bamkit': checked out '148ef1d3ac05ef7a033ed5ef42749c21956718d6'
```
When I previously installed LUMPY, I didn't include the `--recursive` element and nothing bad happened, however now without it installation failed. The new version of LUMPY Express does a few things differently, so perhaps the submodules are necessary now.

You should now be able to see a folder called `lumpy-sv`:
```console
[samlj@login4 ~]$ ls
bin lumpy-sv software
[samlj@login4 ~]$ cd lumpy-sv/
[samlj@login4 ~]$ ls
data  lib  LICENSE  lumpy_tests  Makefile  README.md  scripts  src  test
```

The [LUMPY `README`](https://github.com/arq5x/lumpy-sv#quick-start) says to simply make the executable here:
```
cd lumpy-sv
make
```
That is what I did when I previously installed LUMPY on Hoffman2. However when I tried to install the most recent version it failed: 
```console
[samlj@login4 lumpy-sv]$ make
configure.ac:26: error: possibly undefined macro: m4_esyscmd_s
      If this token and others are legitimate, please use m4_pattern_allow.
      See the Autoconf documentation.
autoreconf: /usr/bin/autoconf failed with exit status: 1
cd lib/htslib && \
	./configure --disable-bz2 --disable-lzma --enable-libcurl
checking for gcc... gcc
checking for C compiler default output file name... a.out
checking whether the C compiler works... yes
checking whether we are cross compiling... no
checking for suffix of executables...
checking for suffix of object files... o
checking whether we are using the GNU C compiler... yes
checking whether gcc accepts -g... yes
checking for gcc option to accept ISO C89... none needed
checking for ranlib... ranlib
checking for pkg-config... /usr/bin/pkg-config
checking pkg-config is at least version 0.9.0... yes
checking for special C compiler options needed for large files... no
checking for _FILE_OFFSET_BITS value needed for large files... no
checking shared library type... plain .so
checking how to run the C preprocessor... gcc -E
checking for grep that handles long lines and -e... /bin/grep
checking for egrep... /bin/grep -E
checking for ANSI C header files... yes
checking for sys/types.h... yes
checking for sys/stat.h... yes
checking for stdlib.h... yes
checking for string.h... yes
checking for memory.h... yes
checking for strings.h... yes
checking for inttypes.h... yes
checking for stdint.h... yes
checking for unistd.h... yes
checking for stdlib.h... (cached) yes
checking for unistd.h... (cached) yes
checking for getpagesize... yes
checking for working mmap... yes
checking for gmtime_r... yes
checking whether fdatasync(int) is declared... no
checking for library containing log... -lm
checking for zlib.h... yes
checking for inflate in -lz... yes
checking for curl_easy_pause in -lcurl... yes
checking for CCHmac... no
checking for library containing HMAC... -lcrypto
configure: creating ./config.status
config.status: creating config.mk
config.status: creating htslib.pc.tmp
config.status: error: cannot find input file: config.h.in
make: *** [htslib] Error 1
```

When I ran `make all`, I saw the expected success output (there is a lot of output so I'm only showing the beginning and end):
```console
[samlj@login4 lumpy-sv]$ make all
cd lib/htslib && \
	./configure --disable-bz2 --disable-lzma --enable-libcurl
checking for gcc... gcc
checking for C compiler default output file name... a.out
checking whether the C compiler works... yes
checking whether we are cross compiling... no
checking for suffix of executables...
checking for suffix of object files... o
checking whether we are using the GNU C compiler... yes
checking whether gcc accepts -g... yes
checking for gcc option to accept ISO C89... none needed
checking for ranlib... ranlib
checking for pkg-config... /usr/bin/pkg-config
checking pkg-config is at least version 0.9.0... yes
checking for special C compiler options needed for large files... no
checking for _FILE_OFFSET_BITS value needed for large files... no
checking shared library type... plain .so
checking how to run the C preprocessor... gcc -E
checking for grep that handles long lines and -e... /bin/grep
checking for egrep... /bin/grep -E
...
SV_SplitRead.cpp: In member function ‘bool SV_SplitRead::is_sane()’:
SV_SplitRead.cpp:538: warning: comparison between signed and unsigned integer expressions
  * compiling SV_SplitReadReader.cpp
  * compiling SV_PairReader.cpp
  * compiling SV_BedpeReader.cpp
  * compiling SV_BamReader.cpp
SV_BamReader.cpp: In member function ‘virtual void SV_BamReader::process_input_chr_pos(std::string, CHR_POS, UCSCBins<SV_BreakPoint*>&)’:
SV_BamReader.cpp:208: warning: comparison between signed and unsigned integer expressions
  * compiling SV_InterChromBamReader.cpp
  * compiling SV_EvidenceReader.cpp
  * compiling SV_Tools.cpp
SV_Tools.cpp: In function ‘int read_distro_file(std::string, double**, int*, int*)’:
SV_Tools.cpp:143: warning: ‘last’ may be used uninitialized in this function
  * compiling SV_VcfVariant.cpp
  * compiling log_space.cpp
  * linking lumpy

[samlj@login4 lumpy-sv]$ ▊
```
Don't worry about the warning messages - LUMPY Express will run fine. When it finishes, move into the `bin/` folder that was created (`lumpy-sv/bin`) and you will be able to see the `lumpyexpress` executable:
```console
[samlj@login4 lumpy-sv]$ cd bin/
[samlj@login4 bin]$ ls
lumpy  lumpyexpress  lumpyexpress.config  lumpy_filter
[samlj@login4 bin]$ ▊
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

### CHECK THE CONFIGURATION FILE

You may need to update the configuration file so that LUMPY Express knows where to look for the files it uses. It looks like the new version automatically detects the necessary dependencies, but in case that doesn't work on your server, I've written a description of the `lumpyexpress.config` file [here](https://github.com/samanthaleejensen/svfindermanual/wiki/The-LUMPY-Express-configuration-file).
