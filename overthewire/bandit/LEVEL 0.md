## Level Goal

The goal of this level is for you to log into the game using SSH. The host to which you need to connect is **bandit.labs.overthewire.org**, on port 2220. The username is **bandit0** and the password is **bandit0**. Once logged in, go to the [Level 1](https://overthewire.org/wargames/bandit/bandit1.html) page to find out how to beat Level 1.

## Commands you may need to solve this level

[ssh](https://manpages.ubuntu.com/manpages/noble/man1/ssh.1.html)

## **Solution:**
```
ssh -p 2220 bandit0@bandit.labs.overthewire.org 
```

`ssh` - used to make a secure encrypted connection to unknown/untrusted hosts in an unsafe network

`-p` `2220` - command to connect to the assigned port to bandit.labs.overthewire.org which 2220

`bandit0` - username 

