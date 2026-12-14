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

**Fix**: Generic error messages are important for this reason (from a security perspective). Rate limiting / anti-bruteforce & account lockouts would also help prevent this from one IP address.

## Lab 2: 2FA simple bypass

The goal is to bypass two-factor authentication (2FA) and access the victim's (`carlos`) account page without having their 2FA verification code.

The target vector is the post-authentication routing (`/my-account`).

Things to know:

- Two-Factor Authentication (2FA): Requires two separate verification steps (like a password plus a one-time email code) before allowing full account access.
- Forced Browsing (Direct URL Access): Manually going to a restricted URL (`/my-account`) to bypass an intermediate step (like `/login2`). The server fails to check that all authentication steps were done.

A system sends a code to a user whenever they enter their credentials. This code is used for two factor authentication. However, the method of authentication (making sure the code is right) is not fully secure.

We could take a valid logged in URL form a valid user (`wiener:peter`). This URL has `/my-account`, which appends our ID to it. This is how one sees their main page. 

This URL is then added to the URL of the victim user (`carlos:montoya`) after logging in and getting to the MFA step. At this point, the attacker can append `/my-account` to the URL. The website gives `Carlos` account information and bypasses the 2FA.

**Fix**: Users should never have a fully authenticated session after only Step 1 (password) if using 2FA. The user should stay in a restricted state until the 2FA token is verified on the server-side.

## Lab 3: Password reset broken logic

Goal: Exploit broken validation with resetting passwords to change Carlos's password without accessing his email.

Attack Vector: Password reset form submission (`POST /forgot-password`)

Things to know:

- Password Reset Token: A unique and unpredictable string sent to a user's email to prove they own the account before allowing a password change.
- Broken Access Control / Parameter Tampering: The server blindly trusts hidden input controlled by the user (the username field in this case) instead of stuff like the token.

We use our main account (`wiener`) to make a forgotten password. With this request, we can access it in Burp Suite and see that it does not rely on a token. It just relies an a insecure `username` parameter.

To verify this, we can reset our password again, but before sending the request, the token ID is deleted from both the URL and the request body. As long as `username` matches any username, it will work. This means we can change another user's password and log in as them.

In our case, we change the `username` parameter to `carlos` and the password to `Memes`. We receive `HTTP/2 302 FOUND`. We then log in to Carlo's account with this changed password.

**Fix**: Validation should be server-side and strict. It should actually utilize this randomized key and not on a `username` field. If this token were to be missing, the password change is not valid for that user.
