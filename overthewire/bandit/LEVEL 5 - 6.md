## Level Goal

The password for the next level is stored in a file somewhere under the **inhere** directory and has all of the following properties:

- human-readable
- 1033 bytes in size
- not executable

## Commands you may need to solve this level

[ls](https://manpages.ubuntu.com/manpages/noble/man1/ls.1.html) , [cd](https://manpages.ubuntu.com/manpages/noble/man1/cd.1posix.html) , [cat](https://manpages.ubuntu.com/manpages/noble/man1/cat.1.html) , [file](https://manpages.ubuntu.com/manpages/noble/man1/file.1.html) , [du](https://manpages.ubuntu.com/manpages/noble/man1/du.1.html) , [find](https://manpages.ubuntu.com/manpages/noble/man1/find.1.html)


## **PROCESS AND INVESTIGATION:**
- I navigated to the inhere directory and after using `ls` command, it showed a dozen of files. When I used `find` command, it then showed that all of it were directories and had tons of files in them. 
![](assets/Pasted%20image%2020261028010510.png)
- Through this test, I hypothesized that I needed to use the `find` command to find a file that has the values of those written in the description.
- At 1st, I only tested how to use `find`
![](assets/Pasted%20image%2020261028012054.png)
- After some scrolling in the link provided about the documentation for `find`, I had an idea and wanted to test it out.

## **SOLUTION:**
- Based on the documentation, the `-size` option detects the what the size of a file is and using it's sub-option `c`. It reads any file thats in bytes.
- using the command `find maybehere0* maybehere1* -size 1033c` . It was able to pinpoint just one directory and file. Using the `cat` command, it then revealed the password for the next level.
![](assets/Pasted%20image%2020261028012530.png)

**Alternative:**
`find ./ -type f -readable ! -executable -size 1033c
