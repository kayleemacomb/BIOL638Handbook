## Bash Basics for Bioinformatics

Bash (short for **B**ourne **A**gain **S**hell) is a scripting language we learned throughout the beginning months of BIOL638.
The language is used within the command-line interface in Linux-based systems. 
During our class we used bash scripting and commands to navigate between directories and make them, create files, and organize/execute our pojects.

## SSH and Getting in

For our class we worked within a VM (virtual machine) managed by the university. 
If you are not working within terminal directly on your local machine, chances are you are working in a VM or an HPC cluster. 
To get into the VM, we used SSH (Secure Shell) to log in remotely. 
This was just SSH user@vm.rcc.university.ending

## Moving Around

| Command | What it Does |
| --- | --- |
| pwd | shows path to the directory you are currently working in|
| mkdir | creates a directory|
| ls | lists all the files within your pwd |
| cd | changes directories (ex. cd "*insert path*") |
| cp | copy files or directories (need flag) |
| mv | move files |
| rm | remove files |
| touch | create an empty file |


As we learned all these commands to navigate the command line, we had to learn their respective flags as well.
For most of these commands if it involves a whole directory (folder) rather than a file you need an "r" flag. (ex. rm -r Project1/)
If you want to see all the flags for a command just search:

> command --help

# Tips:
- Press Tab to autocomplete file and folder names. Press it twice to see all the options.
- ~ is your home directory, is the folder you are in now, and .. is the folder above it.
- mkdir -p makes the parent folders too and doesn't complain if the folder already exists.
- rm is permanent use rm -i to get a yes/no prompt for each file.
- Leave spaces out of file names use _ or - instead (sample_01.fastq, not sample 01.fastq).


Understanding how to move around a path took some time to understand as well. 
Using ~ will bring you back to your home directory. If you are within another directory ".." will bring you "back" one level.
It is very useful to understand absolute vs. relative paths.

| Path Type | What it Looks Like | 
| --- | --- |
| Absolute | /home/user/project/data/samples.gff (always points to exact location |
| Relative | ../data/samples.gff — steps up one folder (..) to project, then into data |

## Looking inside Files
| Command | What it Does |
| --- | --- |
| head -n "insert number" | show beginning lines |
| tail -n "insert number" | show end lines |
| less | scrolling through a file |
| cat | prints the whole file |
| grep | Find lines that match a pattern | 
| grep -c | Count matching lines | 
| grep -v | Show lines that do not match, inverse grep | 

All of these commands were useful for handling sequencing data and biological data stored in .fasta and .gff files. 
We were able to look through the files and single out certain lines or sequences we wanted to focus on.

## Making and running scripts

We also got started with Bash scripting. 
We used touch to create an empty .sh file, then utilzied nano (text editor) to open the file and write our code. 
There are multiple ways to write a bash script. 
I also used VSCode to remotely sign into the VM, then create and edit files within the file manager, and used the text editor provided by the app. 

Running a script:
> bash my_script.bash

Start every bash script with the shebang:

> #!/bin/bash

# Tips
- ls -l shows permissions (rwx = read, write, execute).
- chmod +x myscript.sh makes a script runnable.
- Ctrl + C stops a command or script that is stuck or too long
- Tab complete to fill in names of files or directories











## Sorting and Counting Data

- `sort -n` sorts numbers from smallest to largest.
- `wc -l` counts the number of lines in a file.
- `uniq` removes consecutive duplicate lines.

The pipe symbol passes the output of one command into another command.

```bash
sort -n lengths.txt | head
```

This displays the 10 smallest values in the file. This is useful when working with exon lengths, like we did in Mini Project 1.




## Using For Loops

For loops allow us to run the same command on multiple files instead of doing each file individually.

```bash
for file in *.gff
do
    echo "$file"
    awk -F '\t' '$3 == "exon" {print $5-$4+1}' "$file"
done
```

This loop goes through each GFF file and calculates the length of each exon. Adding 1 accounts for both the start and end positions.

This is useful when comparing exon lengths across multiple organisms for Mini Project 1.

Remember to end every for loop with `done`.
