###Python-novice extension for BIOINF301: Biopython

As an extension to the python novice workshop, we will install BioPython and use it to work with real biological data.
Biopython is not initially installed, so we will need to do a bit of installation first. This will take up 70MB of your 250MB limit. For this reason, **if you have lots of stuff in your home directory, you'll need to clear some stuff out.** For most people this won't be a problem.

To see the total size of all the files in your home directory, you can open a terminal and run:
```
cd
du -ch | grep total
```
Here we are changing back to our home directory, and running a command that asks for disk usage in all directories, then piping this output to a command that searches for the line with the word "total" on it (which is all we are interested in at this point). As long as there is less than about 150MB of stuff in your home directory, you are OK. If there is more than 150MB, please remove unneccessary files or ask a helper what to do.


