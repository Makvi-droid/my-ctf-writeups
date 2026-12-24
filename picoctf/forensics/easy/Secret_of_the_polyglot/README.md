**CTF NAME:** PICOCTF / CYLAB
**CHALLENGE NAME:** SECRET OF THE POLYGLOT
**CHALLENGE CATEGORY**: FORENSICS

![](assets/Pasted%20image%2020261003153326.png)

## **TL;DR**

---
### **Initial Observations:**
- The challenge wanted me to download a file and it showed a pdf file called flag2of2-final.pdf which made me think that its a part of the flag.
![](assets/Pasted%20image%2020261003153746.png)

- At 1st I tried to look at its metadata and pasted the value of Fingerprints into cyberchef but it only showed this:
![](assets/Pasted%20image%2020261003154023.png)
![](assets/Pasted%20image%2020261003154042.png)

- The hint said that the file can be opened in different ways so I tried to open it in notepad. The txt file showed some clues I think can point to the plag which ise
	- The txt file showed a PNG word which is close to the hint that it can be opened in different ways.
	- ![](assets/Pasted%20image%2020261003154425.png)

### **Exploitation:**
- I used an online tool that can convert a pdf file to a png file then downloaded that file. Opening the png file will show the 1st half of the flag.
- ![](assets/Pasted%20image%2020261003154635.png)

- Combine the 1st half of the flag in the png file with the 2nd half of the flag with the pdf file.

