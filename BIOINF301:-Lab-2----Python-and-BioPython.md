## Python novice (from Software Carpentry)

Let's go through some basic introductions to Python. We'll be using a part of the excellent [Software Carpentry](http://software-carpentry.org/) workshops.

---

Remember some useful tips for working in the terminal and ipython, and cutting and pasting:

1. Remember to use Tab completion where appropriate.
2. Remember to use the up and down keys to cycle through (and rerun if you want) previous commands.
3. To paste text into terminal you can use CNTRL-SHIFT-V (not CNTRL-V like you are used to).
4. A much simpler and faster way to cut and paste is to highlight the text, and press the middle mouse button (push down on the mouse wheel) when in terminal.
5. Python uses indentation (tabs) to define things like loops. So, if you're cutting and pasting a python command in and it's not working, it's probably because the indentation isn't pasting across correctly. Try cutting and pasting *one line at a time* to avoid this issue.

To get set up, let's download the workshop materials. As with the Shell lab, we'll grab a github repository, by opening a terminal and entering:

```
cd
git clone https://github.com/Bioinformatics-Institute/python-novice-inflammation.git
cd python-novice-inflammation/data
```
**Remember that you need to be in the python-novice-inflammation directory to correctly load the files you'll be working with.**

Read the [Introduction](http://swcarpentry.github.io/python-novice-inflammation/).

We'll be using ipython instead of the Jupyter Notebook. Throughout this lab, to enter ipython and start typing Python or BioPython commands, simply enter
```
ipython
```
You'll see a different command line like this:
```
In [1]:
```
To exit ipython, you would enter
```
exit()
```
Which would take you back to the BASH command line.

We'll spend until approximately 12.00 on:

1. [Analysing Patient data](http://swcarpentry.github.io/python-novice-inflammation/01-numpy/)
2. [Repeating actions with loops](http://swcarpentry.github.io/python-novice-inflammation/02-loop/)
3. [Storing Multiple Values in Lists](http://swcarpentry.github.io/python-novice-inflammation/03-lists/)
4. [Analyzing Data from Multiple Files](http://swcarpentry.github.io/python-novice-inflammation/04-files/)

Please note, when you get to *4*, the commands:
```
print(glob.glob('data/inflammation*.csv'))
```
should be
```
print(glob.glob('inflammation*.csv'))
```
and
```
filenames = sorted(glob.glob('data/inflammation*.csv'))
```
should be
```
filenames = sorted(glob.glob('inflammation*.csv'))
```

Remember that the beige boxes are optional problems: **We don't have time to run these today**, but you're encouraged to come back and try these in your own time.

---

###Python-novice extension for BIOINF301: Biopython

At 12pm, as an extension to the python novice workshop, we will install BioPython and use it to work with real biological data.
Biopython is not initially installed, so we will need to do a bit of installation first. This will take up 70MB of your 250MB limit. For this reason, **if you have lots of stuff in your home directory, you'll need to clear some stuff out.** For most people this won't be a problem.

---


To see the total size of all the files in your home directory, jump out to your BASH command line, and run:
```
cd
du -ch | grep total
```
Here we are changing back to our home directory, and running a command that asks for disk usage in all directories, then piping this output to a command that searches for the line with the word "total" on it (which is all we are interested in at this point). As long as there is less than about 150MB of stuff in your home directory, you are OK. If there is more than 150MB, please remove unnecessary files or ask a helper what to do.

Let's check our home directory:
```
pwd
```
For me this produces an output like this:
```
/afs/ec.auckland.ac.nz/users/d/j/djon002/unixhome
```
Yours will obviously be different. Now we need to set a new variable so that BioPython can be installed correctly. Please enter the following in terminal:
```
cd  # Go back to your home directory if you are not already there
touch .bashrc  # Make a hidden file configuration file called .bashrc, everything in this file will be run when you open a terminal
nano .bashrc  # Open your new hidden file in nano
```
**While in nano**, enter the following two lines, **using your own home directory location, not mine**, and save the file using CNTRL-O, then exit nano using CNTRL-X :
```
PYTHONPATH="/afs/ec.auckland.ac.nz/users/d/j/djon002/unixhome"
export PYTHONPATH
```
This creates a hidden configuration file that tells the system that a part of Python (i.e. BioPython) is in the directory you specify. 

Please **close your terminal and reopen another terminal**. This new terminal will look for the .bashrc file and apply the settings (and so will every terminal you open from now on).

Now we are ready to install BioPython. Please enter the following in terminal, but **using your own home directory location, not mine**:
```
easy_install -d /afs/ec.auckland.ac.nz/users/d/j/djon002/unixhome -f http://biopython.org/DIST/ biopython
```
You'll see a bunch of installation messages, some warnings (don't worry!) and BioPython will install (as long as you have an internet connection).
Let's check BioPython is installed. In terminal, start iPython:
```
ipython
```
In iPython, type
```
import Bio
```
If you get an error message, something has gone wrong: please contact a helper. If there is no error message, BioPython is installed.
That's it! Now BioPython can be used within iPython like any other Python module.




---

## Basic use of Biopython I: the Seq object, string manipulation

Much of this lab is derived from the excellent [BioPython tutorial and Cookbook](http://biopython.org/DIST/docs/tutorial/Tutorial.html)

If you're not already in iPython, enter iPython:
```
ipython
```
Now we're in iPython, and can run Python commands. iPython also has a number of extra commands to add functionality to Python, but running iPython or running Python is really the same. You could run all the commands in this tutorial in a normal python terminal (which you would enter by typing python in a terminal window).
Let's manually enter in a DNA sequence.
```
from Bio.Seq import Seq
my_seq = Seq("ATGGGTGGATTAAAAGGTAAGGGGAGGACCTTTCCTGGT")
my_seq
```
Output:
```
Out[5]: Seq('ATGGGTGGATTAAAAGGTAAGGGGAGGACCTTTCCTGGT', Alphabet())
```
You'll notice that you have not set the alphabet. For all we know, this is actually a protein sequence that happens to be extremely rich in Alanine, Cysteine, Glycine and Threonine. Let's make sure that Biopython knows this is a DNA sequence and not a protein sequence.
```
from Bio.Alphabet import IUPAC
my_seq = Seq("ATGGGTGGATTAAAAGGTAAGGGGAGGACCTTTCCTGGT", IUPAC.unambiguous_dna)
my_seq
```
In BioPython, sequences are really a special type of *string*; a string is a list of characters. So this means we can use normal Python methods on the string. For example, we can get a particular letter in the string (or "access an element of the string"):

```
my_seq[0]
```

How would we get the second letter? the eighth? Remember in python, numbering of positions in a string starts at 0!
Since this is a string, we can get a slice:
```
my_seq[2:12]
```
How long is the sequence? Let's use the len() method:

```
len(my_seq)
```
How many Adenines are in the sequence? Let's use the count() method.

```
my_seq.count("A")
```
How many strings of two consecutive Cytosines are in the sequence?
```
my_seq.count("CC")
```
We can put these commands together to calculate the GC percentage of the sequence.
```
100 * float(my_seq.count("G") + my_seq.count("C")) / len(my_seq)
```
Basically, anything you can do with normal Python strings, you can do with Seq objects.
For example, you can add two sequences together (in this fake example the same sequence twice:
```
my_seq + my_seq
```
This only works for two Seq objects using the same alphabet (ie DNA and DNA, RNA and RNA).
Let's move on to methods that are specific to BioPython.

---
## Basic use of Biopython II: DNA, RNA and protein sequence methods

BioPython includes a lot of methods that are only applicable to biological data.
For example, we can transcribe, translate, complement, or reverse complement.

Let's *transcribe* our DNA sequence into RNA.
```
my_seq.transcribe()
```
Notice how the alphabet has changed to "IUPACUnambiguousRNA", and that the Thymines are replaced by Uracils. This obviously mimics what happens to real DNA when it's transcribed into RNA.

How can we mimic the entire process of turning a gene into a protein?
```
my_RNA_seq = my_seq.transcribe()
my_RNA_seq

my_protein_seq = my_RNA_seq.translate()
my_protein_seq
```
We can perform simple operations to complement, or reverse complement sequences.
```
my_seq.complement()
my_seq.reverse_complement()
```
To see a list of methods that can be run on my_seq, try typing
```
my_seq.
```
..and press TAB.
Not all methods can be applied to all Seq objects, for reasons which are clear if you understand the biology.
What happens when you try this?
```
my_protein_seq.reverse_complement()
```
..or this?
```
my_seq.back_transcribe()
```
Let's look at an example of adding information to a method that quite significantly changes the outputs.
We can translate our DNA sequence:
```
my_seq.translate()
```
No issues here. But what if this DNA sequence came from a mitochondria, which uses a different translation table, because mitochondria have a different set of tRNAs to the rest of the cell?

```
my_seq.translate(table="Vertebrate Mitochondrial")
```
Here we find that, if this really was a mitochondrial gene, it would have a stop codon in the middle of it! 

---

## Basic use of Biopython III: Importing data from Genbank

Let's import a single record from Entrez. **Please use your own e-mail address here instead of mine.**
We import the Entrez library (to allow us to access the database), and the SeqIO library (to allow us to translate "genbank" format sequence records into a BioPython object (the Seq object). Then, we import a single record into seq_record_handle; currently it's still in a format that BioPython can't use. So, we use SeqIO to convert seq_record_handle from "genbank" (or "gb") format into a BioPython Seq object.

```
from Bio import Entrez
from Bio import SeqIO
Entrez.email = "dan.jones@auckland.ac.nz"
seq_record_handle = Entrez.efetch(db="nucleotide", rettype="gb", retmode="text", id="6273291")
seq_record = SeqIO.read(seq_record_handle, "gb") #using "gb" as an alias for "genbank"
seq_record_handle.close()
```
We've imported a single sequence record from Entrez, an online sequence database. Let's examine it:
```
seq_record
```
We can see it's a DNA sequence of a chloroplast gene.
What methods can you run on the seq_record object? Try it out!

```
seq_record.
```
(and press TAB to see the list of possible methods).

Finally, let's try importing a number of sequence records at once:

```
from Bio import Entrez
from Bio import SeqIO
Entrez.email = "dan.jones@auckland.ac.nz"
my_seq_list = Entrez.efetch(db="nucleotide", rettype="gb", retmode="text",
                       id="6273291,6273290,6273289")

```
Here, we've imported a number of records (in this case three) and assigned them to the object "my_seq_list". However, they have not been converted to BioPython Seq objects yet, so simply looking at "my_seq_list" won't show any useful information.

We can use a loop to iterate over the list, and import each record in the list into a BioPython Seq object. Then, for each Seq object, we can get out a bunch of information about each Seq object: the sequence ID, the first 50 characters of the description, the length of the sequence, the number of "features" (exons, start sites, etc) that are in the record, and where the record is from (ie what species or organelle type).


(Currently glitching on some computers: this section is not needed for the assignment, but I am working on it)
```
for seq_record in SeqIO.parse(my_seq_list, "gb"):
    print("%s %s..." % (seq_record.id, seq_record.description[:50]))
    print("Sequence length %i, %i features, from: %s"
          % (len(seq_record), len(seq_record.features), seq_record.annotations["source"]))
my_seq_list.close()
```
Where are these sequence records from?
How long are they?
What is this gene and what does it do?

---
## You're done! Thanks for attending Lab 2 of BIOINF301.

Remember that BioPython and Python are now installed and can be reused at any time, but only on the computers in the SBS basement computer lab (here).

At 12.30, we'll release the assignment for Lab 2. This will be due in two weeks time (at 5pm on Monday the 22nd August).

