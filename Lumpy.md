Lumpy-Express is a software tool designed to discover structural variants in genetic data. It will be useful to you if you are trying to find areas of an individual’s genome that have large deletions, inversions, and duplications.

---

### DEPENDENCIES

In order for the software to install and function properly you will need to make sure you also have the following also available on your Hoffman2 account:
- *[Samtools (0.1.18+)](http://www.htslib.org/)*  
  Hoffman2 already has Samtools downloaded on the cluster. However, your user will not be able to access it unless you load it to your user.

  Type the following to get it:

  `module load samtools`

  The default version is Samtools 0.1.19, however you can get alternate versions by typing the version number after:

  ```
  [samlj@login4 ~]$ module load samtools/1.2
    Unloading the conflicting module 'samtools/0.1.19'
  ```
  You will need to load Samtools each time you begin a new session on Hoffman2. I include the module load statement in my job script:

  ```bash
  . /u/local/Modules/default/init/modules.sh
  module load python/2.7
  module load samtools/1.2`
  ```
- [SAMBLASTER (0.1.19+)](https://github.com/GregoryFaust/samblaster)  
  Using the link above, download Samblaster to your personal directory using git:

  `git clone https://github.com/GregoryFaust/samblaster.git`

  Running that should look something like this:
  ```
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
  ```
  [samlj@login4 ~]$ cd samblaster/
  [samlj@login4 samblaster]$ ls
  LICENSE.txt  Makefile  README.md  samblaster.cpp  SAMBLASTER_Supplemental.pdf  sbhash.cpp  sbhash.h
  [samlj@login4 samblaster]$ make
  g++ -Wall -03 -D BUILDNUM=22 -c samblaster.cpp -o samblaster.o
  g++ -Wall -03 -D BUILDNUM=22 -c sbhash.cpp -o sbhash.o
  g++ -o samblaster samblaster.o sbhash.o
  ```
  If you type `samblaster` now you should see the following:
  ```
  [samlj@login4 samblaster]$ ls 
  LICENSE.txt  Makefile  README.md  samblaster samblaster.cpp  samblaster.o SAMBLASTER_Supplemental.pdf  sbhash.h sbhash.cpp sbhash.o
  [samlj@login4 samblaster]$ samblaster
  samblaster: Version 0.1.22
  samblaster: Inputting from stdin
  samblaster: Outputting to stdout
  ▊
  ```
  Type `CTRL-C` to exit samblaster environment:
  ```
  samblaster: Version 0.1.22
  samblaster: Inputting from stdin
  samblaster: Outputting to stdout
  ^C
  [samlj@login4 samblaster]$ ▊
  ```

  For both Lumpy-Express and Samblaster we will need our own `/bin`, since Hoffman2 does not give us write access to `/usr/bin` on the cluster. You can solve this problem by creating a `/bin` of your own in the home folder. 
  ```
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
  ```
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

  ```
  [samlj@login4 ~]$ samblaster
  samblaster: Version 0.1.22
  samblaster: Inputting from stdin
  samblaster: Outputting to stdout
  ▊
  ```

  You will not need to repeat these steps again.

---
*I'M NOT FINISHED CREATING THIS RESOURCE SO THIS IS ONLY THE UNEDITED VERSION OF THE LUMPY INSTRUCTIONS FROM 2 YEARS AGO - CHECK BACK IN A BIT FOR AN UPDATED VERSION*
