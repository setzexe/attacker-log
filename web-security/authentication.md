# Authentication

Authentication is the process of verifying that a user is who they say to be, usually by checking a username and password from a database or records. This is essentially asking, "are you really who you say you are?" While it seems simple enough to block invalid users, small oversighted things (how errors are handled, session cookies, etc) can bypass this.

## Lab 1: Username enumeration via different responses

**Goal**: Find a valid username by finding subtle differences in login error messages, and then brute forcing that user's password.

**Attack vector**: login form (`POST /login`).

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

**Goal**: bypass two-factor authentication (2FA) and access the victim's (`carlos`) account page without having their 2FA verification code.

**Attack Vector**: Post-authentication routing (`/my-account`).

Things to know:

- Two-Factor Authentication (2FA): Requires two separate verification steps (like a password plus a one-time email code) before allowing full account access.
- Forced Browsing (Direct URL Access): Manually going to a restricted URL (`/my-account`) to bypass an intermediate step (like `/login2`). The server fails to check that all authentication steps were done.

A system sends a code to a user whenever they enter their credentials. This code is used for two factor authentication. However, the method of authentication (making sure the code is right) is not fully secure.

We could take a valid logged in URL form a valid user (`wiener:peter`). This URL has `/my-account`, which appends our ID to it. This is how one sees their main page. 

This URL is then added to the URL of the victim user (`carlos:montoya`) after logging in and getting to the MFA step. At this point, the attacker can append `/my-account` to the URL. The website gives `Carlos` account information and bypasses the 2FA.

**Fix**: Users should never have a fully authenticated session after only Step 1 (password) if using 2FA. The user should stay in a restricted state until the 2FA token is verified on the server-side.

## Lab 3: Password reset broken logic

**Goal**: Exploit broken validation with resetting passwords to change Carlos's password without accessing his email.

**Attack Vector**: Password reset form submission (`POST /forgot-password`)

Things to know:

- Password Reset Token: A unique and unpredictable string sent to a user's email to prove they own the account before allowing a password change.
- Broken Access Control / Parameter Tampering: The server blindly trusts hidden input controlled by the user (the username field in this case) instead of stuff like the token.

We use our main account (`wiener`) to make a forgotten password. With this request, we can access it in Burp Suite and see that it does not rely on a token. It just relies an a insecure `username` parameter.

To verify this, we can reset our password again, but before sending the request, the token ID is deleted from both the URL and the request body. As long as `username` matches any username, it will work. This means we can change another user's password and log in as them.

In our case, we change the `username` parameter to `carlos` and the password to `Memes`. We receive `HTTP/2 302 FOUND`. We then log in to Carlo's account with this changed password.

**Fix**: Validation should be server-side and strict. It should actually utilize this randomized key and not on a `username` field. If this token were to be missing, the password change is not valid for that user.

## Lab 4: Username enumeration via subtly different responses

**Goal**: Identify a valid username from a typo, and then brute-force that password.
**Attack vector**: Login form (`POST /login`)

This is very similar to the 1st lab. In fact, we use the same `username` and `password` list attacking method with Burp Intruder. In many cases, some failed attempts might lead in the same or similar method. Attackers could instead look for any inconsistencies, whitespace, or HTML tags. 

In this case, we use Burp's `Grep - Extract` tool. We can highlight a certain message in the text and have it shown in a seperate column as Burp goes through usernames. The other username's give the same error message, but username `ae` trails; there is no period. We assume this is a proper username.

We can then simply brute force this password. Once we learn `123456789` is the accepted password (`HTTP/2 302 FOUND`), we can log in to `ae`.

Again, generalized constent errors are important, perhaps from one centralized function. Additionally, brute forcing should not even be allowed in the first place (rate limiting).

## Lab 5: 2FA Broken Logic

**Goal:** Exploit the flawed 2FA verification logic; generate a temporary 2FA code for `carlos`, brute-force the 4-digit code, and access his account. We never know his password.
**Attack Vector:** 2FA verification endpoints (`GET /login2` and `POST /login2` via the `verify` parameter/cookie)

Concepts to know: 

- Client-Controlled Identity Parameter (`verify`): When an application relies on a user-modifiable cookie or parameter (`verify=wiener`) to determine which account is undergoing 2FA verification instead of binding the 2FA state to a server-side session.
- Missing Brute-Force Protection on 2FA: Allowing unlimited guesses against a small keyspace (a 4-digit PIN has only $10^4 = 10,000$ combinations: `0000`–`9999`).
- Burp Intruder (`Numbers` Payload): A payload generator that automatically counts through a numeric range with fixed formatting (e.g., `0000` to `9999`, step `1`, min/max integer digits `4`).

For the lab process, we observe the flow of data when we login. There are two login endpoints: `/login` and `/login2`. Login2 is for 2FA, and it only authenticates the user itself with a `verify` parameter. If we get access to the 2FA page with a normal login, we can simply change this parameter to `carlos` (our victim) and brute force the 2FA. There is no limiting, so we can push our payload with 10000 choices, from 0000 -> 9999.

This lab is mainly a concept, the community version of Burp Suite would take too long to run 10000 times. But getting a `302` HTTP response from one of the payloads would mean that that is the correct 2FA code. Entering this 2FA code would allow `wiener` to log in as `carlos`.

2FA state should be server-side and never trusted from client-side. There should also be attempt limiting and expiration.

## Lab 6: Username Enumeration via Response Timing

- **Goal:** Use `X-Forwarded-For` to bypass IP brute-force protection. Find a valid username by measuring password-hashing delays, brute-force their password, and access their account.
- **Attack Vector:** Login form (`POST /login`) with the `X-Forwarded-For` HTTP header

Concepts to know:

- **Username Enumeration Based on Timing:** Servers skip password hashing math if they don't have a proper username to work with. If a username was valid, the response would take longer to deal with the hashed password.
- **`X-Forwarded-For` Header Spoofing:** An HTTP header normally used by proxies to pass the client's original IP address. If trusted without validation, attackers can just put a unique value per request (`X-Forwarded-For: 1`, `2`, `3`...) to bypass IP rate limits.
- **Burp Intruder (`Pitchfork` Attack):** An attack mode that iterates through multiple payload lists simultaneously in parallel (1st item from List A with 1st item from List B, 2nd with 2nd, etc.).

To start, we capture a failed `POST /login` request and send that to the repeater. We can also observe that by having our legit username `wiener` with a 100-character string, the response back take almost a second as opposed to 1/5 a second. Once we send too many of these, we are IP rate-limited for 30 minutes.

We bypass this rate-limiting by adding the `X-Forwarded-For` header. The server thinks we have a new IP address, so it allows us 3 attempts. Once these run out, you increment the header by one and continue. With this, we can now utilize three payloads: the `X-Forwarded-For` header being incremented every time, the `username` parameter being repeated through a username list and a long password, and the `password` parameter once we know the username. The password relies on HTTP responses. In our case, `access` was the username and `iloveyou` was the password. 

In this case, the fact that the hash calculation only worked on valid usernames acts as a tripwire for attackers. All requests should get this calculation, even if invalid. The IP headers themselves are also user-controlled; this should not be allowed or accepted.