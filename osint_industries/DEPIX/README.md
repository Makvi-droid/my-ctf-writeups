## Target Information

A passenger posted a photo of their flight ticket online.  
The ticket is heavily pixelated, but key details remain partially recoverable.

Your task is to identify:

- The passenger’s first and last name
- The seat number
- The arrival airport IATA code

All information can be deduced through lawful open-source intelligence techniques.

## Objective

Using only legal OSINT methods, extract the required information from the depixelated ticket.

Your final answer must follow **this exact format**, in this exact order: OSINT{NAME_SURNAME_SEATNUMBER_AIRPORTIATA}

Example format (not the solution):  
OSINT{JOHN_DOE_14A_JFK}

## Rules

- Use only legal, open-source methods
- No contact with any individuals
- No intrusion or unauthorized access

![](assets/20130609_141614_censored.jpg)


## **INVESTIGATION:**
- I 1st observed any of the available information we can see clearly in the picture which are the airline, pnr code, date and the barcode.
- The barcode was the 1st clue that I wanted to try so I tried to look it up using an online barcode viewer and this is the what the website showed me.
![](assets/Pasted%20image%2020261109010925.png)

- I tried a number of combinations for the flag but all of it showed an incorrect alert.
- I 1st searched up what is a pnr code on google and it turns our that it means **PERSONAL NAME RECORD**. so my 1st instinct was to search for a Michael who had a board pass on 09JUN13 and its airline called LAX. 

---
## **EXPLOITATION:**
- After some minutes of searching, I found a technique called reverse image search and you can use google lens or image.google.com to find an image similar to the one you uploaded into it.
- I then found an image similar to the one the challenge had.
![](assets/Pasted%20image%2020261109014714.png)

- I cross-referenced both images and we can see that the date, PNR code and airline are the same. And with that, I just followed the flag format the challenge wanted and solved it.

---
## **What I learned:**
- I learned that I should not rush too much and gather as much info as I can on the image 1st before exploiting it.
- A strong methodology is a must in order to know what to do.
- I learned a new technique called reverse image search and I will research it more later.

## **My mistakes:**
- 
