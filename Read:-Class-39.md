# Readings: SQLi with Burp Suite, WebGoat
[Understanding SQL Injection, Identification and Prevention](https://www.varonis.com/blog/sql-injection-identification-and-prevention-part-1/)

## What is SQL injection?
* SQL injection is a type of cyber attack where an attacker inserts malicious SQL code into input fields or URLs of a web application. This code is then executed by the application's database, allowing the attacker to manipulate the database, access sensitive information, or even take control of the application.

## Can you give an example of how a hacker could use SQL injection to gain unauthorized access?
* Sure, here's an example: Suppose there's a web application that retrieves user information from a database based on a user-provided ID. The SQL query to retrieve the user's data might look something like this:
`SELECT * FROM users WHERE id = <user_input>;`
* An attacker could exploit this vulnerability by manipulating the input parameter to inject malicious SQL code. For instance, if the attacker enters 1; DROP TABLE users-- as the input, the resulting SQL query would become:
`SELECT * FROM users WHERE id = 1; DROP TABLE users--;`
* This would execute two SQL commands: one to retrieve the user with ID 1 and another to drop the entire users table from the database, effectively destroying all user data

## What are some ways to prevent SQL injection attacks on a web server?
* Use parameterized queries or prepared statements: Instead of concatenating user input directly into SQL queries, use parameterized queries or prepared statements provided by your programming language or framework. This ensures that user input is treated as data rather than executable code.

* Input validation and sanitization: Validate and sanitize user input to ensure it conforms to expected formats and does not contain malicious code. This can involve techniques like whitelisting acceptable characters and encoding user input.

* Least privilege principle: Limit the privileges of the database user account used by the application. Ensure that the account only has permissions to perform the necessary operations and cannot execute administrative tasks.

* Implement strict access controls: Restrict access to sensitive parts of the application and database. Use authentication and authorization mechanisms to ensure that only authorized users can access privileged functionality and data.

* Regular security audits and testing: Conduct regular security audits and penetration testing to identify and address vulnerabilities in the application code and configuration. This can help discover and remediate SQL injection vulnerabilities before they can be exploited by attackers.

* Use web application firewalls (WAFs) and security plugins: Deploy WAFs or security plugins that can detect and block SQL injection attacks in real-time. These tools can help provide an additional layer of defense against SQL injection and other types of web-based attacks.