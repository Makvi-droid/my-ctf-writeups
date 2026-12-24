## Level Goal

The password for the next level is stored in the only human-readable file in the **inhere** directory. Tip: if your terminal is messed up, try the “reset” command.

## Commands you may need to solve this level

[ls](https://manpages.ubuntu.com/manpages/noble/man1/ls.1.html) , [cd](https://manpages.ubuntu.com/manpages/noble/man1/cd.1posix.html) , [cat](https://manpages.ubuntu.com/manpages/noble/man1/cat.1.html) , [file](https://manpages.ubuntu.com/manpages/noble/man1/file.1.html) , [du](https://manpages.ubuntu.com/manpages/noble/man1/du.1.html) , [find](https://manpages.ubuntu.com/manpages/noble/man1/find.1.html)

## **PROCESS AND INVESTIGATION:**
- As usual I used `ls` command to see the contents in the file and it was the same inhere directory so I naturally went inside it to check the directory using `ls`. It then showed several files or directories.
![](assets/Pasted%20image%2020261028004430.png)
- Based on the description, I tried to use `file` command 1st to see if there are any txt files in each folder and the command I used was `file ./*` and this is the result.
![](assets/Pasted%20image%2020261028005108.png)

## **SOLUTION:**
- Based on the evidence above, we can see that after executing the `file ./*` command, an ASCII text showed up and this is the only human-readable text I know.
- I then used the command `cat ./-file07` and there it showed the password for the next level.