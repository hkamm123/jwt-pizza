Names: Tyler Chartrand and Hyrum Kammerman

# Self Attacks (Hyrum)

## Default Credentials

**Date:** 1 December 2026

**Target Website:** https://pizza-service.echowebprogramming.click

**Classification:** OWASP 2

**Severity:** 2

**Description:** The /api/docs endpoint and notes.md in the jwt-pizza repo expose default credentials. I was able to sign in as a diner and a franchisee, but not as an admin because the password for a@jwt.com had been changed. With the diner login, I could order pizza on behalf of the diner. With the franchisee login, I could view and manage all that user's franchises, including deleting them.

**Images:**

![Pasted image 20261201221931](images/pasted-20261201221931.png)

curl request for the docs endpoint, which lists default passwords for admin and diner

![Pasted image 20261201222752](images/pasted-20261201222752.png)

notes.md in the public repo, which exposes default password for franchisee

**Corrections:** changed default passwords in the production database to secure ones and killed all the existing tokens in the database for those users

## Negative Pizza Price

**Date:** 1 December 2026

**Target Website:** https://pizza-service.echowebprogramming.click

**Classification:** OWASP 1

**Severity:** 4

**Description:** The API does not check the pizza price against the database, so I was able to order a pizza for -5 bitcoin. Consequently, anyone with a diner account could cause a franchise to lose any amount of bitcoin.

**Images:**

![Pasted image 20261201230013](images/pasted-20261201230013.png)

curl request "buying" a pizza for -5 bitcoin

![Pasted image 20261202144014](images/pasted-20261202144014.png)

after the fix

**Corrections:** Used a database query to check the client's order items' prices and descriptions against the real menu, throwing an error and responding with 400 if they don't match. Pushed to production and verified that the fix rejects bad orders.

## Registration with Non-String Password

**Date:** 2 December 2026

**Target Website:** https://pizza-service.echowebprogramming.click

**Classification:** OWASP 10

**Severity:** 1

**Description:** Raw error messages are printed back to the client, which can cause some configuration details to be leaked. For example, here I was able to call the register endpoint with a non-string password, and the error message I got back leaks information about the data requirements and the fact that a salt is used.

**Images:**

![Pasted image 20261202150107](images/pasted-20261202150107.png)

Raw error message coming back from API (running locally) after registering with a non-string password

![Pasted image 20261202174350](images/pasted-20261202174350.png)

after the fix

**Corrections:** Harden the default error handler in the service by returning a generic error message for errors not specifically created by the app.

## Brute-Force password

**Date:** 4 December 2026

**Target Website:** https://pizza-service.echowebprogramming.click (running locally to avoid AWS charges)

**Classification:** 7

**Severity:** 1

**Description:** The system allows for unlimited authentication attempts, so it's very susceptible to brute-force attacks. I ran this in Burp Suite to avoid AWS charges, but using the same code that's deployed on the public pizza service. If this was done on the real thing, the Grafana logs would be filled with failed authentication attempts.

**Images:**

![Pasted image 20261204222934](images/pasted-20261204222934.png)

Burp Suite turbo intruder trying over 12000 passwords on the auth endpoint, which took a couple minutes and was not rate-limited.

![Pasted image 20261204224350](images/pasted-20261204224350.png)

After the fix: 429s coming back instead of 401s, with a "too many failed login attemps" response

**Corrections:** Implement exponential backoff on the service to stop brute force attacks.

## Token Theft

**Date:** 4 December 2026

**Target Website:** https://pizza-service.echowebprogramming.click

**Classification:** 7

**Severity:** 2

**Description:** Tokens are not properly cleaned up; they don't expire and they're not deleted on a password change. This means that a stolen token could give an intruder access to a victim's account indefinitely.

**Images:**

![Pasted image 20261204230624](images/pasted-20261204230624.png)

registering a new and saving their token

![Pasted image 20261204230909](images/pasted-20261204230909.png)

changing the password

![Pasted image 20261204231123](images/pasted-20261204231123.png)

still getting 200 with the old token even after the password change

![Pasted image 20261204233142](images/pasted-20261204233142.png)

after the fix: the token does not work after changing the password

**Corrections:** Implement a session timeout and delete all old tokens on password change.

# Self Attacks (Tyler)

## JWT Spoofing

**Date:** 5 December 2026

**Target Website:** https://pizza.tychart.com

**Classification:** 7 - Identification and Authentication Failures

**Severity:** 0 - Unsuccessful

**Description:** I tried to use the JWT editor in burp suite to change the contents of the token that I the user sends to the server that says who they are and their level of authorization from a normal user to an admin user. This would not have been possible if the program actually properly checks to make sure the token is signed with the proper key, and it appears that it did check, so the attack failed. The reason I checked this was that during my research, one of the biggest mistakes that people make when using JWT authentication is using `decode()` instead of `verify()`, where `decode()` will work even when the JWT secret don't match while `verify()` will not.

**Corrections:** None

## Order Payload Modification

**Date:** 5 December 2026

**Target Website:** https://pizza.tychart.com

**Classification:** 1 - Broken Access Control

**Severity:** 3 - User is able to actually directly steal money from the payment system

**Description:** I used the Proxy Intercept feature of Burp Suite to edit the payload sent from the frontend to the backend when a user is placing a pizza order. The backend appears to fully trust the payload sent by the frontend when it comes to the price, so the user can send an order with a smaller price than what the price is listed for, and the order will be fulfilled correctly according to the user's custom price. The price is also able to be set to negative numbers, so the JWT Pizza Service will actually fulfill the order and also pay the user as much as they request.

**Images:**

![Pasted image 20261206000603](images/Pasted%20image%2020261206000603.png)

**Corrections:** This logic for the backend was re-done so that it did not trust the frontend for price or name and just made the query for the order by ID, then the backend looked up the price and name for itself internally rather than trusting the frontend.

## Default Admin Credentials

**Date:** 5 December 2026

**Target Website:** https://pizza.tychart.com

**Classification:** 2 - Security Misconfiguration

**Severity:** 0 - Unsuccessful

**Description:** I attempted to use the default credentials to log into the admin account, and it was sucessful (username: `a@jwt.com` and password: `admin`). Anyone who knew the default admin username and password would be able to get into my service.

**Corrections:** I went and changed the passwords to much longer ones for all 3 default accounts, including the default admin, default franchisee, and default diner.

## Brute Force Login

**Date:** 5 December 2026

**Target Website:** https://pizza.tychart.com

**Classification:** 7 - Identification and Authentication Failures

**Severity:** 3 - Admin access was granted

**Description:** There is no restriction against a brute force attack that hits my site, so I ran an attack with Burp Suite trying many different passwords for the admin user, and it allowed me to use an empty string to fully authenticate as the admin user, returning a jwt token for the admin user without actually knowing the password.

**Images:**

![Pasted image 20261206000033](images/Pasted%20image%2020261206000033.png)

**Corrections:** This vulnerability was due to a JavaScript compare shortcut because empty string was "falsy". This was fixed by outright rejecting any password string given by the frontend that did not actually pass validate with Bcrypt.

## Stack Trace Leak

**Date:** 6 December 2026

**Target Website:** https://pizza.tychart.com

**Classification:** 10 - Mishandled Exceptions

**Severity:** 1 - Internal stack trace leaked

**Description:** When an error happens at login, such as the syntax being incorrect, the backend will respond with an entire stack trace instead of something clean like "Invalid Request" or something like that. This stack trace, while much more useful for developers trying to debug problems, they are also much more useful for attackers trying to understand and manipulate the system.

**Images:**

![Pasted image 20261206001009](images/Pasted%20image%2020261206001009.png)

**Corrections:** This was corrected by building a whole new error handler sanitizer that would be at the top level of the express error handling stack and sanitize all of the stack traces out to either specific pre-generated error messages that fit the error, or a generic fallback error message if no specific ones apply.

# Peer Attacks (Hyrum targeting Tyler)
## Default Credentials
**Date:** 9 December 2026

**Target Website:** https://pizza-service.tychart.com

**Classification:** 2

**Severity:** 0

**Description:** Hitting the docs endpoint reveals default credentials. I tried using them to log in. The login attempts were unsuccessful, and I didn't get any exploitable information from the error messages either.

**Images:**

![img](images/Screenshot_20261209_131758.png)

Unsuccessful login with default diner creds

![img](images/Screenshot_20261209_132125.png)

Unsuccessful login with default admin creds

**Corrections:** None

## Negative Pizza Price
**Date:** 9 December 2026

**Target Website:** https://pizza-service.tychart.com

**Classification:** 1

**Severity:** 0

**Description:** Tried the same negative pizza price exploit that I found in my own service. It was unsuccessful.

**Images:**

![img](images/Screenshot_20261209_133317.png)

Unsuccessful call to order a pizza with a negative price

**Corrections:** None

## Token Theft
**Date:** 9 December 2026

**Target Website:** https://pizza-service.tychart.com

**Classification:** 7

**Severity:** 2

**Description:** I registered a throwaway user, obtained a token, and saved it as an environment variable. I then used that token to change the user's password, which gave me a new token. Using the old token from before the password change, I was then able to successfully make an authenticated API call. This shows a vulnerability in token validation; if an attacker were to obtain a user's token, the user would want to change their password to resolve the issue, but a password change would actually fix nothing. This is definitely weaponizable if an attacker can obtain a valid token, which could be done if a careless user left the app open in a browser on an accessible machine.

**Images:**

![img](images/Screenshot_20261209_140326.png)

Receiving a successful response with an old token after changing the password.

![img](images/Screenshot_20261209_140711.png)

A more detailed look at the response I got from the old token that should've been invalid.

![img](images/Screenshot_20261209_140943.png)

An extra finding: a partial request (one that doesn't include the email or username) returned a 500 instead of a 4xx response, indicating that there may be some bugs in how the server handles malformed requests.

![img](images/Screenshot_20261209_141853.png)

A decode of the token, which shows an expiration timestamp. If this expiration is enforced, that helps reduce the severity of this vulnerability.

**Corrections:** Remove a user's existing tokens from the database when their password is changed.

## Brute-force Password
**Date:** 9 December 2026

**Target Website:** https://pizza-service.tychart.com

**Classification:** 7

**Severity:** 0

**Description:** Used burp suite's turbo intruder to try to brute-force a password. Unsuccessful due to rate-limiting and unknown server errors.

**Images:**

![img](images/Screenshot_20261209_144152.png)

A mix of 404, 429, and 500 responses in turbo intruder.

**Corrections:** None, unless those server errors are of any concern to the maintainer. They could flood the logs or trigger observability warnings that might not need to be triggered.

## Weird Passwords
**Date:** 9 December 2026

**Target Website:** https://pizza-service.tychart.com

**Classification:** 10

**Severity:** 0

**Description:** Tried to sign in with various passwords, including omitting the password, using the empty string, and using a number. Unsuccessful. Error messages did not leak stack traces or internal server information, though some of the codes I received were unexpected.

**Images:**

![img](images/Screenshot_20261209_150420.png)

Unsuccessful login attempt with no password.

![img](images/Screenshot_20261209_150640.png)

An empty string password got me a 401 instead of the expected 400.

![img](images/Screenshot_20261209_150753.png)

A non-string password gave me a 500 instead of the expected 400.

**Corrections:** None

# Peer Attacks (Tyler targeting Hyrum)

## Forged JWT Token

**Date:** 8 December 2026

**Target Website:** https://pizza.echowebprogramming.click/

**Classification:** 6 - Insecure Design

**Severity:** 0 - Unsuccessful

**Description:** Looking at the GitHub actions workflows for the public repo for the source code, I found the entire artifact able to download, including the injected `config.js` file. This lead me to try to encrypt my own JWT with the admin information, but even with the JWT secret, this was an unsuccessful attack due to the backend storing tokens in the database and not just relying on the encrypted JWT that the user sends.

**Corrections:** None

## Default Admin Credentials

**Date:** 9 December 2026

**Target Website:** https://pizza.echowebprogramming.click/

**Classification:** 2 - Security Misconfiguration

**Severity:** 0 - Unsuccessful

**Description:** I attempted to use the default credentials to log into the admin account, but it was unsuccessful, which means that the credentials were changed from their defaults.

**Corrections:** None

## Leaked Grafana Credentials

**Date:** 9 December 2026

**Target Website:** https://pizza.echowebprogramming.click/

**Classification:** 6 - Insecure Design

**Severity:** 2 - Unsuccessful

**Description:** Using the stolen `config.js` file obtained from the GitHub Actions workflow, I was able to build a little script to send logs to the Grafana logging endpoint. In a real attack scenario, I could use this power to inundate the logging backend with garbage spam logs that would potentially cover up other, more impactful break ins.

**Images:**

![Pasted image 20261209175613](images/Pasted%20image%2020261209175613.png)

**Corrections:** Rearchitect the GitHub Actions workflow to make it not have the secrets file in the public artifact, and instead inject it in somehow right before sending it up.

## Order Payload Modification

**Date:** 9 December 2026

**Target Website:** https://pizza.echowebprogramming.click/

**Classification:** 1 - Broken Access Control

**Severity:** 0 - Unsuccessful

**Description:** I attempted to change the price in the pizza ordering request payload, but the response I got back was a specific check saying that the server detected that the order was modified, and blocked the request outright.

**Corrections:** None

## Unpatched Dependencies

**Date:** 9 December 2026

**Target Website:** https://pizza.echowebprogramming.click/

**Classification:** 3 - Software Supply Chain

**Severity:** 0 - Unsuccessful

**Description:** I was going through the vulnerabilities for packages installed at `packages.json` file, and I was looking at the `jsonwebtoken@9.0.2` vulnerability that is fixed here: https://github.com/twilio/twilio-node/issues/1165. I tried to replicate the exploit, but I was unsuccessful. I think that even though the `package.json` listed version number 9.0.2, it was actually using a newer version than 9.0.2, and thus was already using the patched version.

**Corrections:** None

# Combined Summary of Learnings
1. Layers actually work: the more layers a system has, the harder it is to break in, even if one of the layers becomes vulnerable.
2. GitHub actions publish artifacts that may include secrets like config files. These should be locked down instead of left open to the public.
3. Real-world experience with smaller systems was helpful to get a feel for how penetration testing works in real life. This was one of the more involved (and more fun) penetration testing assignments either of us have done.
4. Obliterated models, run locally, can help with self-testing and general cybersecurity related tasks and research.
5. Self-testing as much as possible can really increase your confidence in the security of your application.
