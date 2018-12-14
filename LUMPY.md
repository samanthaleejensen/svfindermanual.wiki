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
When I previously installed LUMPY, I didn't include the `--recursive` element and nothing bad happened, so it's possible that that just installs all the dependencies as well. The new version of LUMPY Express automatically looks for and builds your lumpyexpress.config file, so I think that's probably what that's doing here. I'll show you how to do that manually later.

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
