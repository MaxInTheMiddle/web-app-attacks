# 🌐 Web Application Attacks and Sample Uses

This repository documents common web application vulnerabilities with practical examples, payloads, and mitigation strategies.

---

## XSS (Cross-Site Scripting)

**Summary:**  
XSS allows attackers to inject malicious scripts into trusted websites, affecting users who view the page. Types include Reflected, Stored, and DOM-based XSS.

**Example Payload:**  
```html
<script>alert('XSS')</script>
```

**Sample Use Case:**  
Inject into a vulnerable comment field to trigger a browser alert or steal cookies via `document.cookie`.

**Mitigation:**  
- Output encoding (e.g., HTML entities)  
- Content Security Policy (CSP)  
- Input validation and sanitization  

---

## SQL Injection (SQLi)

**Summary:**  
SQLi exploits improper input handling to manipulate backend SQL queries.

**Example Payload:**  
```sql
' OR 1=1 --
```

**Sample Use Case:**  
Bypass login forms or extract data from the database using UNION-based or blind injection.

**Mitigation:**  
- Use parameterized queries (prepared statements), e.g., `SELECT * FROM users WHERE username = ?`  
- Input validation  
- Apply least privilege on database accounts  

---

## SSRF (Server-Side Request Forgery)

**Summary:**  
SSRF tricks the server into making unintended requests, often to internal services.

**Example Payload:**  
```
http://127.0.0.1:8080/admin
```

**Sample Use Case:**  
Access metadata services on cloud instances, e.g., AWS `http://169.254.169.254/latest/meta-data/`.

**Mitigation:**  
- Block internal IP ranges  
- Enforce allowlists  
- Disable unnecessary outbound requests  

---

## Authentication Bypass

**Summary:**  
Exploits flaws in login logic, session handling, or token validation.

**Example Payload:**  
```
admin' --
```

**Sample Use Case:**  
Login without credentials or hijack sessions via predictable tokens.

**Mitigation:**  
- Strong session management  
- Secure token generation  
- Multi-factor authentication  

---

## File Inclusion (LFI/RFI)

**Summary:**  
Allows attackers to include files from the server (LFI) or remote sources (RFI).

**Example Payload:**  
```
?page=../../../../etc/passwd
```

**Sample Use Case:**  
Read sensitive files or execute remote code via RFI.

**Mitigation:**  
- Whitelist allowed files  
- Disable remote file inclusion  
- Validate and sanitize input paths  

---

## Remote Code Execution (RCE)

**Summary:**  
RCE enables attackers to execute arbitrary commands on the server.

**Example Payload:**  
```php
<?php system($_GET['cmd']); ?>
```

**Sample Use Case:**  
Upload a web shell and execute commands like `whoami`, `id`, or `nmap`.

**Mitigation:**  
- Disable dangerous functions  
- Validate file uploads  
- Use sandboxing and WAFs  

---

## Command Injection

**Summary:**  
Injects OS commands into vulnerable input fields processed by shell functions.

**Example Payload:**  
```
; cat /etc/passwd
```

**Sample Use Case:**  
Exploit a ping form that calls `system("ping $input")`.

**Mitigation:**  
- Avoid shell execution of user input  
- Use safe APIs  
- Input validation and escaping  

---

## Insecure Direct Object Reference (IDOR)

**Summary:**  
IDOR occurs when access to objects (like user IDs or files) isn’t properly restricted.

**Example Payload:**  
```
GET /profile?user_id=2
```

**Sample Use Case:**  
Access another user’s data by changing the ID in the URL.

**Mitigation:**  
- Enforce access control on server side  
- Use indirect references  
- Validate user permissions  

---

## CSRF (Cross-Site Request Forgery)

**Summary:**  
CSRF tricks users into performing actions they didn’t intend, using their authenticated session.

**Example Payload:**  
```html
<img src="http://target.com/delete?id=1">
```

**Sample Use Case:**  
Force a logged-in user to delete their account or change settings.

**Mitigation:**  
- Use anti-CSRF tokens  
- SameSite cookie attribute  
- Require re-authentication for sensitive actions  

---

## References / Learning Resources
- [OWASP XSS](https://owasp.org/www-community/attacks/xss/)  
- [OWASP SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection)  
- [OWASP SSRF](https://owasp.org/www-community/attacks/Server_Side_Request_Forgery)  
- [OWASP IDOR](https://owasp.org/Top10/A01_2021-Broken_Access_Control)  
- [OWASP CSRF](https://owasp.org/www-community/attacks/csrf)
