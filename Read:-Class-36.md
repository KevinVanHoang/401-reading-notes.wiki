# Readings: XSS with w3af, DVWA
[Cross-site scripting](https://portswigger.net/web-security/cross-site-scripting)

## Explain how a cross-site scripting attack works in non-technical terms.
* In a cross-site scripting attack, a malicious actor tricks a website into unknowingly sending malicious code (usually JavaScript) to users. When users visit the compromised site, this code runs in their browsers, allowing the attacker to steal information, impersonate users, or perform other harmful actions without their knowledge.
## What are the three types of XSS attacks?
* Reflected XSS: Malicious script is included in the website's response to a request from the user.
* Stored XSS: Malicious script is stored on the website's server and displayed to users later.
* DOM-Based XSS: Malicious script exploits vulnerabilities in client-side JavaScript code rather than server-side code.
## If an attacker successfully exploits a XSS vulnerability, what malicious actions would they be able to perform?
* Impersonating or masquerading as a victim user.
* Performing actions on behalf of the victim user.
* Accessing and stealing the victim user's data.
* Capturing login credentials.
* Defacing the website virtually.
* Injecting trojan functionality into the website.
## What are some security controls that can be implemented to prevent XSS attacks?
* Input Filtering: Strictly filter user input to remove any potentially harmful characters.
* Output Encoding: Encode user-controllable data before displaying it in HTTP responses to prevent it from being interpreted as active content.
* Use of Response Headers: Implement appropriate response headers such as Content-Type and X-Content-Type-Options to guide browsers in interpreting responses correctly.
* Content Security Policy (CSP): Implement CSP to further mitigate the impact of XSS vulnerabilities by specifying approved sources of content and executable scripts.