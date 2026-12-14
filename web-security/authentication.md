# Authentication

Authentication is the process of verifying that a user is who they say to be, usually by checking a username and password from a database or records. This is essentially asking, "are you really who you say you are?" While it seems simple enough to block invalid users, small oversighted things (how errors are handled, session cookies, etc) can bypass this.

## Lab 1: Username enumeration via different responses

The goal is to find a valid username by finding subtle differences in login error messages, and then brute forcing that user's password.

The attack vector we use is the login form (`POST /login`).

Some things to know: 

- Username Enumeration: When a website leaks whether a username exists in its database through clues. In our case, an invalid username reports itself while a valid one reports does not, it only reports the invalid password (if invalid).
- Burp Intruder (Sniper Attack): An attack mode that takes a list of payloads and tests each item one-by-one inside a single highlighted parameter (`§payload§`).
- HTTP `200` vs. `302` on Login Forms:
  - `200 OK`: Typically means the login failed. The server just re-did the login page with an error message.
  - `302 Found`: A redirect response. The login attempt caused something, most likely redirecting to the user's page.

To make this lab work, we use our attack vector at the login page to create an invalid HTTP request. Once this login fails, we use this HTTP request and tinker with the username and password.

Sending the request / parameter to the Burp Suite Intruder allows us to attack with it. Parameterizing the username lets us do a sniper attack: it takes a list (common credentials that you can find online) we give it and changes that username one by one for the login, seeing if it works. The goal is not to log in, but to see which username says "Incorrect password" as opposed to "Incorrect username". In this case, it was `accounting`. 

We can change the username parameter to `accounting` so we can solely test the password. We use a similar common passwords list and feed it to the intruder. The intruder tests these. Most give `200 OK`, but `superman` gives `302 Found`. This password allowed the user to log in. Entering these into the main website gives us access to the account of `accounting`.

Generic error messages are important for this reason (from a security perspective). Rate limiting / anti-bruteforce & account lockouts would also help prevent this from one IP address.

## Lab 2: 2FA simple bypass