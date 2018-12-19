Since LUMPY Express has several dependencies (see my guide to their installation [here](https://github.com/samanthaleejensen/svfindermanual/wiki/Installing-the-LUMPY-Express-dependencies-on-Hoffman2)), in order to run it requires a configuration file. This file, which must either be called `lumpyexpress.config` and in the same directory as your `lumpy` and `lumpyexpress` executables or specified with the `-K` flag, contains all of the paths to these programs. Since the first time I installed LUMPY they have improved their code so that the Makefile auto-generates a `lumpyexpress.config` file and places it in the `bin`, however, you may want to be able to understand what the file contains and how to change it.

The below is what my `lumpyexpress.config` looks like:
```bash
LUMPY_HOME=/u/home/s/samlj/software/lumpy-sv

LUMPY=/u/home/s/samlj/software/lumpy-sv/bin/lumpy
SAMBLASTER=/u/home/s/samlj/bin/samblaster
SAMBAMBA=
SAMTOOLS=/u/local/apps/samtools/1.2/gcc-4.4.7/bin/samtools
PYTHON=/u/local/apps/python/2.7.2/bin/python

PAIREND_DISTRO=/u/home/s/samlj/software/lumpy-sv/scripts/pairend_distro.py
BAMGROUPREADS=/u/home/s/samlj/software/lumpy-sv/scripts/bamkit/bamgroundreads.py
BAMFILTERRG=/u/home/s/samlj/software/lumpy-sv/scripts/bamkit/bamfilterrg.py
BAMLIBS=/u/home/s/samlj/software/lumpy-sv/scripts/bamkit/bamlibs.py
```