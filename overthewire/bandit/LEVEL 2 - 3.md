## Level Goal

The password for the next level is stored in a file called `--spaces in this filename--` located in the home directory

## Commands you may need to solve this level

[ls](https://manpages.ubuntu.com/manpages/noble/man1/ls.1.html) , [cd](https://manpages.ubuntu.com/manpages/noble/man1/cd.1posix.html) , [cat](https://manpages.ubuntu.com/manpages/noble/man1/cat.1.html) , [file](https://manpages.ubuntu.com/manpages/noble/man1/file.1.html) , [du](https://manpages.ubuntu.com/manpages/noble/man1/du.1.html) , [find](https://manpages.ubuntu.com/manpages/noble/man1/find.1.html)

## Helpful Reading Material

- [Google Search for “spaces in filename”](https://www.google.com/search?q=spaces+in+filename)

## **PROCESS AND INVESTIGATION:**
- after using ls, it showed the name of the file in the description
![](assets/Pasted%20image%2020261027230855.png)
- using the command `file "--spaces in this filename--"` , it only showed an error saying:
![](assets/Pasted%20image%2020261027231455.png)

- using the concept in bandit level 1 - 2, I tried to use the same tactic to see if anything shows and it showed what type of file it is.
`file "./--spaces in this filename--"` 
![](assets/Pasted%20image%2020261027231643.png)

## **SOLUTION:**
- based on the evidence in our investigation, I hypothesize what if I can use this same concept to the cat command. And it did indeed show the password for the next level.
`cat './--spaces in this filename--'`

![](file:///C:/Users/ADMIN/Downloads/Screenshot%202026-10-27%20231952.jpg)


## **COMMAND BREAKDOWN:**
- **`cat`**
    **The Action:** Short for "concatenate." This is the command used to read a file and output its text directly to your terminal screen.
    
- **`./`**
    **The Target Fix (Leading Dashes):** Tells Linux to look explicitly inside the **current working directory** (`.` = current directory, `/` = folder separator).
    - _Why it's needed:_ Standard command-line tools interpret arguments starting with dashes (`-` or `--`) as option flags (like `--help`). Prefixing the path with `./` changes the first character from a dash to a dot (`.`), forcing `cat` to treat it as a literal file path rather than an invalid flag.
    
- **`'...'`**
    **The Argument Fix (Spaces):** Single quotes instruct the shell to process everything inside them **literally**.
    - _Why it's needed:_ The Linux shell treats spaces as separators between different arguments. Without quotes, `cat` would treat the single file as four separate filenames (`./--spaces`, `in`, `this`, and `filename--`). Wrapping the path in quotes preserves the spaces as part of one unified filename.
