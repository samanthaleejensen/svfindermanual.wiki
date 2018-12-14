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

The following will download and make the executable (see the [Hoffman2 installation instructions](https://github.com/samanthaleejensen/svfindermanual/wiki/LUMPY-Express-on-Hoffman2/) for example output and more explanation):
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

If you're like me and don't have root access where you're installing LUMPY, you can follow [these](https://github.com/samanthaleejensen/svfindermanual/wiki/LUMPY-Express-on-Hoffman2) instructions to properly install it locally. If not, type `cp bin/* /usr/local/bin/.` to move the executables and config file where they need to be for them to be in your path and run from anywhere on your user.

You will not need to repeat these steps again.

You may need to update the configuration file so that LUMPY Express knows where to look for the files it uses. It looks like the new version automatically detects the necessary dependencies, but in case that doesn't work on your server, I've written a description of the `lumpyexpress.config` file [here](https://github.com/samanthaleejensen/svfindermanual/wiki/The-LUMPY-Express-configuration-file).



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
