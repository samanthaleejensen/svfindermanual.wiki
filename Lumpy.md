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
### I'M NOT FINISHED CREATING THIS RESOURCE SO THIS IS ONLY THE UNEDITED VERSION OF THE LUMPY INSTRUCTIONS FROM 2 YEARS AGO - CHECK BACK IN A BIT FOR AN UPDATED VERSION
