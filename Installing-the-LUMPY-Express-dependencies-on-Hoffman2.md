In order for the software to install and function properly you will need to make sure you also have the following also available on your Hoffman2 account:
- ### *[Samtools (0.1.18+)](http://www.htslib.org/)*  

  Hoffman2 already has Samtools downloaded on the cluster. However, your user will not be able to access it unless you load it to your user.

  Type the following to get it:

  `module load samtools`

  The default version is Samtools 0.1.19, however you can get alternate versions by typing the version number after:

  ```console
  [samlj@login4 ~]$ module load samtools/1.2
    Unloading the conflicting module 'samtools/0.1.19'
  ```
  You will need to load Samtools each time you begin a new session on Hoffman2. I include the module load statement in my job script:

  ```bash
  . /u/local/Modules/default/init/modules.sh
  module load python/2.7
  module load samtools/1.2`
  ```
- ### [SAMBLASTER (0.1.19+)](https://github.com/GregoryFaust/samblaster)  

  Using the link above, download Samblaster to your personal directory using git:

  `git clone https://github.com/GregoryFaust/samblaster.git`

  Running that should look something like this:
  ```console
  [samlj@login4 ~]$ git clone https://github.com/GregoryFaust/samblaster.git
    Initialized empty Git repository in /u/home/s/samlj/samblaster/.git/
    remote: Counting objects: 201, done.
    remote: Total 201 (delta 0), reused 0 (delta 0), pack-reused 201
    Receiving objects: 100% (201/201), 279.69 KiB | 99 KiB/s, done.
    Resolving deltas: 100% (112/112), done.
  [samlj@login4 ~]$ ls
  bin  samblaster  software
  ```
  Move into the samblaster folder:

  `cd samblaster/`  

  And make the software:

  `make`

  Running those steps should look similar to this:
  ```console
  [samlj@login4 ~]$ cd samblaster/
  [samlj@login4 samblaster]$ ls
  LICENSE.txt  Makefile  README.md  samblaster.cpp  SAMBLASTER_Supplemental.pdf  sbhash.cpp  sbhash.h
  [samlj@login4 samblaster]$ make
  g++ -Wall -03 -D BUILDNUM=22 -c samblaster.cpp -o samblaster.o
  g++ -Wall -03 -D BUILDNUM=22 -c sbhash.cpp -o sbhash.o
  g++ -o samblaster samblaster.o sbhash.o
  ```
  If you type `samblaster` now you should see the following:
  ```console
  [samlj@login4 samblaster]$ ls 
  LICENSE.txt  Makefile  README.md  samblaster samblaster.cpp  samblaster.o SAMBLASTER_Supplemental.pdf  sbhash.h sbhash.cpp sbhash.o
  [samlj@login4 samblaster]$ samblaster
  samblaster: Version 0.1.22
  samblaster: Inputting from stdin
  samblaster: Outputting to stdout
  ▊
  ```
  Type `CTRL-C` to exit samblaster environment:
  ```console
  samblaster: Version 0.1.22
  samblaster: Inputting from stdin
  samblaster: Outputting to stdout
  ^C
  [samlj@login4 samblaster]$ ▊
  ```

  For both Lumpy-Express and Samblaster we will need our own `/bin`, since Hoffman2 does not give us write access to `/usr/bin` on the cluster. You can solve this problem by creating a `/bin` of your own in the home folder. 
  ```console
  [samlj@login4 samblaster]$ cd ..
  [samlj@login4 ~]$ ls
  bin  samblaster  software
  [samlj@login4 ~]$ cd bin/
  /u/home/s/samlj/bin
  ```
  As you can see, I already have one, but you would create your own by navigating to the folder you'd like to be in and typing the following:

  `mkdir bin`

  Now you should move the executable into this new bin:
  
  `cp samblaster ~/bin/.`

  In order to tell software where to look for commands, however, you will need to change your path variable in your `.bash_profile`, which is sort of the instruction manual for your account.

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

  You will have to exit Hoffman2 and start a new session in order for these changes to be visible.

  Once you begin your new session, you should be able to access the samblaster executable from anywhere on your user.

  ```console
  [samlj@login4 ~]$ samblaster
  samblaster: Version 0.1.22
  samblaster: Inputting from stdin
  samblaster: Outputting to stdout
  ▊
  ```

  You will not need to repeat these steps again.

- ### *[Python 2.7](https://www.python.org/) with [pysam (0.8.3+)](https://github.com/pysam-developers/pysam) and [NumPy (1.8.1+)](http://www.numpy.org/)*
  
  The default Python version on Hoffman2 is 2.6 as you can see below:
  ```console
  [samlj@login4 ~]$ module load python
  [samlj@login4 ~]$ python --version
  Python 2.6.6
  ```
  We can see all of the available Python versions and then choose to load version 2.7 as follows:
  ```console
  [samlj@login4 ~]$ module avail python
  ------------------------------------------ /u/local/Modules/modulefiles -------------------------------------------
  python/2.6(default)  python/2.7.13_shared python/3.4           python/3.7.0
  python/2.7           python/2.7.3         python/3.6.1         python/anaconda2
  python/2.7.13        python/3.1           python/3.6.1_shared  python/anaconda3
  [samlj@login4 ~]$ module load python/2.7
	Unloading the conflicting module 'python/2.6'

  The 'python/2.6' module is being unloaded
  [samlj@login4 ~]$ python --version
  Python 2.7.2
  ```
  You can test if python modules pysam and numpy are available on this version of python by typing them into the interpreter:
  ```console
  [samlj@login4 ~]$ python
  Python 2.7.2 (default, Mar  7 2012, 13:27:55)
  [GCC 4.4.6 20110731 (Red Hat 4.4.6-3)] on linux2
  Type "help", "copyright", "credits" or "license" for more information.
  >>> import pysam
  >>> pysam
  <module 'pysam' from '/u/home/s/samlj/.local/lib/python2.7/site-packages/pysam/__init__.pyc'>
  >>> numpy
  <module 'numpy' from '/u/local/apps/python/2.7.2/lib/python2.7/site-packages/numpy/__init__.pyc'>
  >>> ▊
  ```
  If they are not present you will see an error message:
  ```console
  >>> import pysam
  Traceback (most recent call last):
    File "<stdin>", line 1, in <module>
  ImportError: No module named pysam
  ```
  If you see that message when trying to import the module, exit the Python interpreter and use the following command to download it to your user:
  ```console
  >>> quit()
  [samlj@login4 ~]$ pip install pysam --user
  ```
  If that command is giving an error message, check that you have loaded Python 2.7 or higher. Version 2.6 does not have the pip tool installed. Also note that any of these modules you download will only be available on the Python version you downloaded it on. You will not have to download these Python modules each session as long as you remember to load the correct Python version each time.

- ### *[gawk](https://www.gnu.org/software/gawk/)*

  This dependency has been added since I last installed LUMPY-Express. However, apparently Hoffman2 has gawk automatically because when I check it shows up:
  ```console
  [samlj@login4 ~]$ gawk
  Usage: gawk [POSIX or GNU style options] -f progfile [--] file ...
  Usage: gawk [POSIX or GNU style options] [--] 'program' file ...
  POSIX options:		GNU long options:
	-f progfile		--file=progfile
	-F fs			--field-separator=fs
	-v var=val		--assign=var=val
	-m[fr] val
	-O			--optimize
	-W compat		--compat
	-W copyleft		--copyleft
	-W copyright		--copyright
	-W dump-variables[=file]	--dump-variables[=file]
	-W exec=file		--exec=file
	-W gen-po		--gen-po
	-W help			--help
	-W lint[=fatal]		--lint[=fatal]
	-W lint-old		--lint-old
	-W non-decimal-data	--non-decimal-data
	-W profile[=file]	--profile[=file]
	-W posix		--posix
	-W re-interval		--re-interval
	-W source=program-text	--source=program-text
	-W traditional		--traditional
	-W usage		--usage
	-W use-lc-numeric	--use-lc-numeric
	-W version		--version

  To report bugs, see node `Bugs' in `gawk.info', which is
  section `Reporting Problems and Bugs' in the printed version.

  gawk is a pattern scanning and processing language.
  By default it reads standard input and writes standard output.

  Examples:
	gawk '{ sum += $1 }; END { print sum }' file
	gawk -F: '{ print $1 }' /etc/passwd
  [samlj@login4 samlj]$ which gawk
  /bin/gawk
  ```
  Let me know if I'm mistaken about this and I'll add a section on how to install `gawk`.

---

That's all the dependencies for LUMPY-Express! To return to the main LUMPY article click [here](https://github.com/samanthaleejensen/svfindermanual/wiki/LUMPY). Click [here](https://github.com/samanthaleejensen/svfindermanual/wiki/LUMPY-Express-on-Hoffman2) to go directly to the page about downloading LUMPY-Express on Hoffman2 and the path for the existing install.
