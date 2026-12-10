KodeKloud\_Linux Basic Commands





T1:

What is the home directory for the user called bob?



echo $HOME



echo: prints text or variables to the terminal.



$: Tells the shell to expand the variable to its stored value before echo prints it.





Using "$HOME" inside double quotes is good practice in scripts in case your home path ever contains spaces.



ANS: /home/bob





T2:



Which of the following commands will show you your home directory?





ANS: echo $HOME



T3:

In the command echo Welcome, what does the word Welcome represent with respect to the command?



Welcome is the argument



Argument: a value or piece of input you pass to a command when you run it.



ANS: Argument





T4:

What type of command is git? Use the type command with its -t option to find out.



The type command shows how the shell interprets a command name. With the -t option, it prints a single word that describes the command type.





type -t git



type: asks the shell what type of command.



type -t echo



type git





file: git is an executable program file stored somewhere in your PATH (such as /usr/bin/git). This is the normal result when Git is installed.



alias: git is a shell shortcut/alias pointing to another command.



function: git is a shell function defined in your session or startup files.



builtin: git is built directly into your shell (like echo or cd).



keyword: git is a reserved shell word (like if or for).





ANS: File





T5:

Now, let's create some directories! Refer to the diagram below and create the directory called birds in /home/bob.





You are logged in as bob, and the terminal starts in bob's home directory /home/bob. You can use absolute paths such as /home/bob/birds or paths relative to your current directory, such as birds. Run cd \~ first if you have moved to another directory.



None of the tasks in this lab need sudo. Directories created with sudo belong to root, and bob cannot move them later. If a command does prompt you for bob's password, it is caleston123.



Note: If the image is not clear, please right-click on the image and open it in a new tab.



mkdir: makes a directory



mkdir birds



rmdir: deleted directory



success!



T6:



Next, create the directories /home/bob/fish/salmon.





Use the -p option to create both directories in one go



mkdir -p fish/salmon



Success!



T7:

Now, create all the remaining directories as per the diagram below: elephant and monkey under mammals, eagle under birds, snake and frog under reptile, and salamander under amphibian. All of these are inside /home/bob.





Linux paths use a forward slash / between directory names, for example reptile/snake. A backslash does not separate directories: mkdir reptile\\snake creates a single directory called reptilesnake.



success!



T9:

Moving along. Let's now move the directory called frog from reptile to the directory amphibian.





The diagram below shows how the directories should look after the move.



If mv reports Permission denied, the directories were probably created with sudo. Give them back to bob with sudo chown -R bob:bob /home/bob/reptile /home/bob/amphibian and enter bob's password caleston123 when prompted.





mv: moves or renames a directory.



mv /home/bob/reptile/frog /home/bob/amphibian



success!



T10:

Next, rename the directory snake in /home/bob/reptile to crocodile.





The diagram below shows how the directories should look after the rename.



**mv /home/bob/reptile/snake /home/bob/reptile/crocodile**



Success!





T11:

rmdir: deletes a directory.

\-r: recursive / the file and all its contents



success!







