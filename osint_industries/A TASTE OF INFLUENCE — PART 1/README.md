An individual active in the international gastronomy and hospitality industry has a public professional profile.

Investigators know that **he attended a major gastronomic event a few years ago**, but the name of the event is not directly stated.

Your task is to analyze the profile using **open-source intelligence techniques** and determine **which gastronomic festival he attended**.

### Input

- Public professional profile:  
    [https://gronda.com/@konstantin-gladkix](https://gronda.com/@konstantin-gladkix)

### Mission

Identify the **name of the gastronomic event** associated with this individual.

### Flag Format

```
OSINT{FESTIVAL_NAME}
```

### Rules

- All uppercase
- No accents
- No spaces
- Use underscores if needed

---
## **INITIAL INVESTIGATION:**
- After reading the description of the challenge carefully, I started to jot down a list of keywords I may be able to use for a google dork.
	- @konstantin-gladkix
	- festival
	- event
- Clicking the link provided by the challenge, it led me to a site where it shows nothing of the user. So I checked the source code 1st to check if I can find any clues in but did not seem to find any.
![](assets/Pasted%20image%2020261123134753.png)

- Finding nothing on the site, my clue was the username or provided in the link which is `@konstantin-gladkix` 
- I then went to duckduckgo and pasted this simple prompt on the search input field `@konstantin-gladkix`. Based on the search results, it showed a number of profile links and the one that stood out the most was Konstantin Gladych.
![](assets/Pasted%20image%2020261123135303.png)
![](assets/Pasted%20image%2020261123135312.png)

- My 1st initial thought was this is the person we are looking since this is what the search engine is showing the most but thankfully I read the description again and it specifically said "**he attended a major gastronomic event a few years ago**".
- Based on the search results, there is 1 account that shows a chef's instagram account. So what's the correlation of a gastronomic event to a chef? There is a certain field in culinary called molecular gastronomy.
- I opened the profile and saw some pictures in it.
![](assets/Pasted%20image%2020261123141151.png)

![](assets/Pasted%20image%2020261123141207.png)

- After scrolling down a bit, I saw a video of an event and clicked it.
- At 1st I thought this is it, this is the event since it's called gastreet.
![](assets/Pasted%20image%2020261123141319.png)

- But the challenge did not accept the format I entered which is `OSINT{GASTREET}`
- After that, my thoughts were maybe he attended a different major gastronomical event so I scrolled his profile more.
- In the repost section of his instagram account, I found a rather peculiar name of the same event.
![](assets/Pasted%20image%2020261123142025.png)

- So the flag format I tried to submit is `OSINT{GA5TREET}` and it finally worked.

---
## **WHAT I LEARNED AND MY MISTAKES:**
- Probably my patience because when I did not submit the correct flag once, I was beginning to doubt myself and overthink a lot if there is a technique that I have to know in order to solve it.
