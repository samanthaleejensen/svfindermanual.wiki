LUMPY utilizes paired end reads and split reads to identify deletions, inversions, and duplications. LUMPY has two executables: LUMPY and LUMPY Express. LUMPY is the traditional version which they say is "more customizable" and I say is really, really difficult to get to work. It requires you to choose the parameters for the paired-end and split-read SV detection steps as well as the weights and thresholds for mapping and calling. So I have always worked with LUMPY Express, which is greatly simplified. If someone wants to write an explanation of how to run LUMPY, please let me know. Otherwise, see the [LUMPY GitHub](https://github.com/arq5x/lumpy-sv#lumpy-traditional-usage) for details.

## Install Instructions

#### DEPENDENCIES

In order for LUMPY Express to install and function properly you will need to make sure you also have the following also available:
- *[Samtools (0.1.18+)](http://www.htslib.org/)*  
- *[SAMBLASTER (0.1.19+)](https://github.com/GregoryFaust/samblaster)*
- *[Python 2.7](https://www.python.org/) with [pysam (0.8.3+)](https://github.com/pysam-developers/pysam) and [NumPy (1.8.1+)](http://www.numpy.org/)*
- *[gawk](https://www.gnu.org/software/gawk/)*
  
Click [here](https://github.com/samanthaleejensen/svfindermanual/wiki/Installing-the-Lumpy-Express-dependencies-on-Hoffman2) for an absurdly detailed explanation of how to install these dependencies on Hoffman2. This might also be useful for you if you are trying to install them on a server where you don't have root access.

#### DOWNLOADING LUMPY-EXPRESS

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

If you're like me and don't have root access where you're installing LUMPY, you can follow [these](https://github.com/samanthaleejensen/svfindermanual/wiki/LUMPY-Express-on-Hoffman2) instructions to properly install it locally. If not, type `cp bin/* /usr/local/bin/.` to move the executables and config file where they need to be for them to be in your path and run from anywhere on your user.

Before we can run the executable, however, we need to update the configuration file so that LUMPY Express knows where to look for the files it uses.



---

## Accessible installs on Hoffman2

Coming soon

---

## Wrappers

Coming soon

---

## Example runs

Coming soon

---

## Understanding output

Coming soon

---

*I'M NOT FINISHED CREATING THIS RESOURCE - CHECK BACK IN A BIT FOR AN UPDATED VERSION*
