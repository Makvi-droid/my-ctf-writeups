# Description

You are investigating the origins of a popular OSINT tool used to pivot from email addresses to online accounts: **Holehe**.

Behind every tool, there is a creator — and behind that creator, there is an email address.

Your mission is to trace back the _very first appearance_ of the creator’s email address online and determine **the exact date** it was created.

# Objective

Using open-source intelligence only, find:

1. The creator of Holehe
2. The public email address used for Holehe
3. The exact creation date of this email address

The final flag must be based **only** on this date.

# Flag Format

`OSINT{DD-MM-YYYY}`

Example (not the real answer):  
`OSINT{01-01-2020}`

# Rules

- Use **only legal, open-source information**
- Do **not** contact the developer
- No exploitation, intrusion, OSINT only
- Everything can be found through:
    - Code repositories
    - Public profiles
    - Archives
    - Lawful OSINT sources

---
## **INVESTIGATION:**
- After reading the description and the structured objective of the challenge, I 1st went into google and typed in Holehe and it immediately showed a github repo and an osint tool.
![](assets/Pasted%20image%2020261123010724.png)

- Based on the objectives of the challenge, it mentioned that we have to find the public email address and it's exact creation date.
- When I opened the repo and the holehe tool, I noticed that the owner of the repo is a person and not a company or organization so I then went on to check their profile.
- I then saw the email of that person in the repo
![](assets/Pasted%20image%2020261123011558.png)
- Since holehe is a tool that can check what sites did the user of that email signed up to, I tried to paste the email in holehe and found 2 sites which are outlook and freelancer.com.
- I spent about almost an hour trying to find it but wasn't successful.
- Feeling stuck, I then tried to search a little bit of a writeup for the challenge and their I found a hint about how to use the email address to find some info on it.
- My clue was to use protosint which is a github repo where it contains a python script that helps investigate proton mail accounts.
- At 1st I thought this was the only solution but luckily I found a public website that checks a proton email's info. It speficially checks:
	- Account creation date verification
	- Encryption method detection (RSA/X25519)
	- Public key retrieval option
![](assets/Pasted%20image%2020261123113955.png)

- Using the proton email that is publicly available at the owners github profile, I just pasted it on the input field and their it showed the creation date of the proton email.
![](assets/Pasted%20image%2020261123114145.png)

- With that, I then pasted the flag format as `OSINT{DD-MM-YYYY}`
![](assets/Pasted%20image%2020261123114352.png)

![](assets/Pasted%20image%2020261123114410.png)

---
## **WHAT I LEARNED AND MY MISTAKES:**
- Early on the challenge, I assumed that I needed to know how to use the holehe tool since it is the title of the challenge but it only led me to rabbit holes that did not answer the objectives of the challenge. 
- I learned that proton is actually an email provider company that uses pgp(pretty good privacy) for encrypting emails. PGP basically uses the concept of asymmetric encryption where each person has a public and private key.
- After this challenge, I kinda learned the hard way to not use a tool automatically and that I should analyze the clues I have 1st before attempting to verify and check what I am really looking for.
