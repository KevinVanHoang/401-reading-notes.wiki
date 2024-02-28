# Readings: Automated AppSec with ZAP
[Getting Started with Zed Attack Proxy](https://www.zaproxy.org/getting-started/)

## What are the three common stages of the Penetration Testing process, and what tasks are performed at each one?
* Explore: Understand the system being tested, such as software used and potential vulnerabilities.
* Attack: Attempt to exploit known or suspected vulnerabilities to prove they exist.
* Report: Document and communicate the findings of the testing, including vulnerabilities and their severity.

## Explain a “main-in-the-middle proxy” in non-technical terms.
* A "man-in-the-middle proxy" is like a security guard positioned between you (your browser) and the website you're visiting. It checks all the messages passing between you and the website, making sure they're safe. If anything looks suspicious, it can alert you or even stop the message from going through.

## What are the two spiders available for use in ZAP?
* Traditional ZAP spider: It quickly explores web applications by checking the links in web pages. It's good for regular websites.
* AJAX ZAP spider: This one explores web applications that use advanced technologies like AJAX. It's slower but better for modern, interactive websites.
## What situations are they best suited for?
* Traditional ZAP spider: Great for basic websites with simple pages and links.
* AJAX ZAP spider: Better for modern websites with dynamic content that changes without reloading the page.