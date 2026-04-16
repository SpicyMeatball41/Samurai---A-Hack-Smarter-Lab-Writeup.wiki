IP Address:10.1.188.41

Oh boy! Another CTF Challenge. I love doing these.

A good Boot To Root challenge always starts with a few Reconnaissance tools. These are the ones I've used:

_**- Nmap (results below)**_

<img width="670" height="555" alt="image" src="https://github.com/user-attachments/assets/6e55703e-eb2b-4c40-9bd3-3feb629f357c" />

 =================================================================

_**Ports Discovered: 22 (ssh), 80 (http)**_

A website? You know what THAT means...

_**- Dirb (results below)**_

<img width="434" height="468" alt="image" src="https://github.com/user-attachments/assets/69b72bd0-4b67-49d5-8b38-db00dd664c1e" />

Looks like we've found ourselves an /administrator directory. Lets check out the site first:

<img width="1366" height="689" alt="image" src="https://github.com/user-attachments/assets/4fba34c8-93c8-4920-ae93-07bc4e93957f" />

This looks beautiful. AND they actually got the weapons right! Bravo to them. 
Alright, now lets see what the admin page looks like:
<img width="1147" height="688" alt="image" src="https://github.com/user-attachments/assets/43940cdb-f57e-49b6-92e7-e4da556c2537" />

A login page. And it uses Joomla!

How interesting