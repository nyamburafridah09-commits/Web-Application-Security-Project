# Web-Application-Security-Project
Project Overview

This project demonstrates practical testing of common web application vulnerabilities using OWASP Juice Shop, an intentionally vulnerable web application.

The objective of the project was to learn how attackers exploit weaknesses in web applications and how these vulnerabilities relate to the OWASP Top 10 Web Security Risks.

Objectives

Understand common web application vulnerabilities

Practice manual penetration testing techniques

Identify insecure web application behavior

Document security findings professionally

Tools Used

Linux (WSL)

Web Browser

Browser Developer Tools

OWASP Juice Shop

GitHub

Environment Setup

The vulnerable web application was deployed locally using Docker.

Pull the Juice Shop image
docker pull bkimminich/juice-shop
Run the application
docker run -d -p 3000:3000 bkimminich/juice-shop
Access the application
http://localhost:3000
Vulnerability Testing
1. SQL Injection (Authentication Bypass)
Description

SQL Injection occurs when an attacker manipulates database queries by inserting malicious SQL code into input fields.

Test Procedure

Navigate to the login page.

Enter the following payload in the email field:

' OR 1=1 --

Enter any password.

Result

The login authentication can be bypassed, allowing unauthorized access.

Impact

Attackers could gain unauthorized access to user accounts or sensitive data.

Screenshot

<img width="2689" height="1641" alt="Screenshot 2026-03-10 111850" src="https://github.com/user-attachments/assets/65acc00b-1ce7-46b9-a8ee-2c2f27c11cad" />


2. Cross-Site Scripting (XSS)
Description

Cross-Site Scripting allows attackers to inject malicious scripts into web pages viewed by other users.

Test Procedure

Locate a search input field.

Enter the following payload:

<script>alert("XSS")</script>
Result

A JavaScript alert box appears in the browser.

Impact

Attackers could execute malicious scripts in users' browsers.

Screenshot

<img width="2733" height="1576" alt="Screenshot 2026-03-10 185240" src="https://github.com/user-attachments/assets/1955938b-0c95-4a32-9c60-10963c603eda" />

3. Broken Access Control
Description

Broken access control occurs when users can access restricted resources without proper authorization.

Test Procedure

Access the following page directly:

http://localhost:3000/#/administration
Result

The administration page becomes accessible without proper permissions.

Impact

Unauthorized users could access sensitive administrative functionality.

Screenshot
<img width="2735" height="1744" alt="Screenshot 2026-03-10 182633" src="https://github.com/user-attachments/assets/f0645dd8-4c4f-4c8f-b04a-ec3d6cded749" />

4. Insecure Direct Object Reference (IDOR)
Description

IDOR occurs when an application exposes internal object references without proper authorization checks.

Test Procedure

Access a user profile page.

Modify the user ID in the URL.

Example:

/profile/1
/profile/2
Result

The application displays other users' profiles.

Impact

Attackers can view or manipulate other users' information.

Screenshot
<img width="2735" height="1743" alt="Screenshot 2026-03-10 182800" src="https://github.com/user-attachments/assets/e9a286a7-f991-4042-8ba7-a01bef707bf0" />
<img width="2702" height="1749" alt="Screenshot 2026-03-10 112311" src="https://github.com/user-attachments/assets/1ac94adf-ec71-4e5a-bfc3-efb0d4a0a2b7" />

Skills Learned

Web application vulnerability testing

Manual penetration testing techniques

Understanding the OWASP Top 10 vulnerabilities

Analyzing web requests and responses

Security documentation for reporting vulnerabilities

Project Structure
web-application-security-project
│
├── README.md
├── vulnerabilities
│   ├── sql-injection.md
│   ├── xss.md
│   ├── idor.md
│   └── broken-access-control.md
└── screenshots
Key Takeaways

Web application vulnerabilities can allow attackers to gain unauthorized access, execute malicious scripts, or expose sensitive data.

Understanding these vulnerabilities is essential for building secure applications and defending against cyber attacks.
