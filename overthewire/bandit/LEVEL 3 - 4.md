## Level Goal

The password for the next level is stored in a hidden file in the **inhere** directory.

## Commands you may need to solve this level

[ls](https://manpages.ubuntu.com/manpages/noble/man1/ls.1.html) , [cd](https://manpages.ubuntu.com/manpages/noble/man1/cd.1posix.html) , [cat](https://manpages.ubuntu.com/manpages/noble/man1/cat.1.html) , [file](https://manpages.ubuntu.com/manpages/noble/man1/file.1.html) , [du](https://manpages.ubuntu.com/manpages/noble/man1/du.1.html) , [find](https://manpages.ubuntu.com/manpages/noble/man1/find.1.html)


## **Process and Investigation:**
- using the ls command, the terminal showed a directory called `inhere` and I used the cd command to enter the directory.
![](assets/Pasted%20image%2020261028003259.png)
- I used `ls` command again to list down the files but as the challenge said, it is a hidden file. Based on the listed commands needed, I used the find command and with it. It showed some a file. 
![](assets/Pasted%20image%2020261028003428.png)

## **Solution:**
- Using the concept of level 2 - 3, I used the `cat` command and used `""` to read it as a string
- `cat '...Hiding-From-You'`
![](assets/Pasted%20image%2020261028003705.png)

