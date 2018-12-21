Since LUMPY Express has several dependencies (see my guide to their installation [here](https://github.com/samanthaleejensen/svfindermanual/wiki/Installing-the-LUMPY-Express-dependencies-on-Hoffman2)), in order to run it requires a configuration file. This file, which must either be called `lumpyexpress.config` and in the same directory as your `lumpy` and `lumpyexpress` executables or specified with the `-K` flag, contains all of the paths to these programs. Since the first time I installed LUMPY they have improved their code so that the Makefile auto-generates a `lumpyexpress.config` file and places it in the `bin`, however, you may want to be able to understand what the file contains and how to change it.

The below is what my `lumpyexpress.config` looks like:
```bash
LUMPY_HOME=/u/home/s/samlj/software/lumpy-sv

LUMPY=/u/home/s/samlj/software/lumpy-sv/bin/lumpy
HEXDUMP=/usr/bin/hexdump
SAMBLASTER=/u/home/s/samlj/bin/samblaster
SAMBAMBA=
SAMTOOLS=/u/local/apps/samtools/1.2/gcc-4.4.7/bin/samtools
PYTHON=/u/local/apps/python/2.7.2/bin/python

PAIREND_DISTRO=/u/home/s/samlj/software/lumpy-sv/scripts/pairend_distro.py
BAMGROUPREADS=/u/home/s/samlj/software/lumpy-sv/scripts/bamkit/bamgroundreads.py
BAMFILTERRG=/u/home/s/samlj/software/lumpy-sv/scripts/bamkit/bamfilterrg.py
BAMLIBS=/u/home/s/samlj/software/lumpy-sv/scripts/bamkit/bamlibs.py
```

### LUMPY_HOME and LUMPY

These two are pretty self explanatory: `LUMPY_HOME` is our install directory that contains all the LUMPY scripts. This will be the folder where you cloned the git repository. For example, if following the [Hoffman2 instructions](https://github.com/samanthaleejensen/svfindermanual/wiki/LUMPY-Express-on-Hoffman2) I typed `git clone --recursive https://github.com/arq5x/lumpy-sv.git` in my home directory and saw a folder called `lumpy-sv/` created at `/u/home/s/samlj/lumpy-sv`, that's what I would type here. Make sure that if you move your `lumpy-sv/` folder that you also modify the `lumpyexpress.config` file as well or running LUMPY Express will fail.

`LUMPY` is where your executable is saved. If you followed my [instructions](https://github.com/samanthaleejensen/svfindermanual/wiki/LUMPY-Express-on-Hoffman2) this will be in your local bin: `/u/home/s/samlj/bin/lumpy` for me. You can also use the executable that's still in the `lumpy-sv` folder (`/u/home/s/samlj/lumpy-sv/bin/lumpy`). I think this is automatically what the new version of LUMPY will find when it generates the `lumpyexpress.config` file.

### HEXDUMP

This is a new addition to the configuration file with LUMPY 0.2.13. The authors wanted to enable use of LUMPY even when the file is a CRAM ([a further compressed form of BAM](http://www.internationalgenome.org/faq/what-are-cram-files/)). `hexdump` is a utility for displaying files in hexidecimal decimal, octal, or ACII that the LUMPY creators use to convert the given CRAM file to a BAM for parsing with LUMPY (see the [manual](http://man7.org/linux/man-pages/man1/hexdump.1.html) for more information).

### SAMBLASTER

### SAMBAMBA or SAMTOOLS

### PYTHON

### LUMPY SCRIPTS