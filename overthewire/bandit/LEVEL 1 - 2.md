## Level Goal

The password for the next level is stored in a file called **-** located in the home directory

## Commands you may need to solve this level

[ls](https://manpages.ubuntu.com/manpages/noble/man1/ls.1.html) , [cd](https://manpages.ubuntu.com/manpages/noble/man1/cd.1posix.html) , [cat](https://manpages.ubuntu.com/manpages/noble/man1/cat.1.html) , [file](https://manpages.ubuntu.com/manpages/noble/man1/file.1.html) , [du](https://manpages.ubuntu.com/manpages/noble/man1/du.1.html) , [find](https://manpages.ubuntu.com/manpages/noble/man1/find.1.html)

## Helpful Reading Material

- [Google Search for “dashed filename”](https://www.google.com/search?q=dashed+filename)
- [Advanced Bash-scripting Guide - Chapter 3 - Special Characters](https://linux.die.net/abs-guide/special-chars.html)

## **Process:**
- after using the ls command, it only showed me a dash 
![](file:///C:/Users/ADMIN/Downloads/Screenshot%202026-10-27%20225054.jpg)
- after using file command to know what kind of file it is, it only showed an error message saying `/dev/stdin: very short file (no magic)`
- a `-` is a character that is used for using flags for different commands. So the terminal is expecting an option like file `-a` to execute.

## **Solution:**
```
cat "./-"
```

`cat` - command to read a file.
`"./-"` - `""` is used to read it as a string, `.` means "the current directory you are currently in.", `/` separates the folder from the file name.
So `./-` tells `cat`: "Go to the current folder and open the actual file whose filename happens to be a dash."
 