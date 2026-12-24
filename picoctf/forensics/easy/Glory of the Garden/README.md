**CTF NAME:** PICOCTF / CYLAB
**CHALLENGE NAME:** GLORY OF THE GARDEN
**CHALLENGE CATEGORY**: FORENSICS

![](assets/Pasted%20image%2020261003125701.png)
## **TL;DR**

---


### **Initial Observations:**
- The challenge had a link that downloaded an image called garden.jpg
![](assets/garden.jpg)

- At 1st glance it doesn't look like there's anything worth searching since it's an image and my 1st initial thought is to look at its metadata.
- The metadata mostly showed binary bytes
![](assets/Pasted%20image%2020261003130009.png)


---
## **Exploitation:**
The hint displayed "What is a hex editor" so my 1st thought was to search for a online hex editor and upload the image file in that web app. I used a web app called hexed.it and this is the result of the image uploaded

![](assets/Pasted%20image%2020261003130248.png)

At 1st I thought there was no clue but as I scrolled down, the flag already showed itself:
![](assets/Pasted%20image%2020261003130534.png)

#### Alternative:





