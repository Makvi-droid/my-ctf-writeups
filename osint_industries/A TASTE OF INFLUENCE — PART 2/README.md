Following the identification of the gastronomic event, investigators expand their scope.

The individual is known to maintain an online presence across multiple platforms. Investigators believe that **a personal email address can be identified using publicly available information**, although it is not explicitly displayed on his main profile.

Your task is to analyze open sources and determine **which email address is associated with this individual**.

## Input

- Public professional profile:  
    [https://gronda.com/@konstantin-gladkix](https://gronda.com/@konstantin-gladkix)

## Mission

Identify the **email address** linked to this individual.

## Flag Format

```
OSINT{EMAIL_ADDRESS}
```

## Rules

- All uppercase
- Replace `@` with `_AT_`
- Replace `.` with `_DOT_`
- No spaces

---
## **INITIAL INVESTIGATION:**
- Starting from part 1 of this challenge, I continue to observe and search any clues on the individuals instagram profile
![](assets/Pasted%20image%2020261124022622.png)
- My initial plan was to use a simple search engine operator of just using `""` to see if there are any other account correlated to the individual since the description mentioned "The individual is known to maintain an online presence across multiple platforms".
- I used the individuals instagram username and just pasted it in google.
- The AI overview actually showed the email instantly and when I converted that email to the flag format, it accepted it and solved the ctf.
![](assets/Pasted%20image%2020261124023442.png)


 