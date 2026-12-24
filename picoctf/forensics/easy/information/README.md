**CTF NAME:** PICOCTF / CYLAB
**CHALLENGE NAME:** INFORMATION
**CHALLENGE CATEGORY**: FORENSICS
![](assets/Pasted%20image%2020261003133749.png)

## **TL;DR**

---
### Initial Observations:
- The challenge had a link where it downloaded an image. The image had a cat that sitting on a laptop.
![](assets/cat.jpg)

- My initial thoughts and observation was the code in the laptop and it may be a clue to finding the flag so I kept that in mind.
- Other than that, since it is an image. I tried to check the properties of the image and there I found more clues on where the flag might be.

### **Exploitation:**
- Go to the web app called exif tools or any online metadata viewer.
- Open the file the in the online tool then scroll down to others and copy the value of License/resource.
![](assets/Pasted%20image%2020261003134611.png)

- Paste the value in cyberchef then use the magic wand to reveal its flag.
![](assets/Pasted%20image%2020261003134732.png)

