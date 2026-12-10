# Lab 2: SQL Injection Vulnerability Allowing Login Bypass

**PortSwigger Web Security Academy | Tier: Apprentice | SQL Injection (Authentication Bypass)**

| Field | Details |
| :--- | :--- |
| **Vulnerability Class:** | SQL Injection (Authentication Bypass) [CWE-89: SQL Injection / CWE-287: Improper Authentication] |
| **Assigned Severity:** | Critical (Tier: Apprentice) |
| **Lab Target URL:** | https://0a9b007d0382ee7286f0ee7b005000fa.web-security-academy.net |
| **Target Parameter / Sink:** | username (HTTP POST Parameter) |

## 1. Vulnerability Overview & Root Cause Analysis

This lab contains an authentication flaw driven by SQL injection within the login mechanism. The application verifies administrative credentials via a query such as: SELECT * FROM users WHERE username = 'USER_INPUT' AND password = 'PASSWORD_INPUT'. Because user-supplied input is directly concatenated into the SQL statement, an attacker can manipulate the query logic to authenticate as an arbitrary user without supplying a valid password.

## 2. Proof of Concept & Exploitation Mechanics

By supplying the value administrator'-- into the username field, the SQL query is constructed as: SELECT * FROM users WHERE username = 'administrator'--' AND password = '...'. The single quote terminates the username string literal, and the comment delimiter (--) instructs the SQL engine to disregard the remainder of the query, effectively removing the 'AND password = ...' requirement. The query evaluates to: SELECT * FROM users WHERE username = 'administrator', successfully returning the administrator account record and granting an authenticated session.

> **Observed Execution Result & Verification Status:**
> Submitting administrator'-- with an arbitrary password resulted in immediate authentication as the administrator user. The browser was redirected to /my-account?id=administrator with the banner 'Your username is: administrator' and 'Congratulations, you solved the lab!'.

## 3. Step-by-Step Proof of Concept Walkthrough & Evidence

### Step 1: Locating Login Bypass Lab in Academy Catalog

![Screenshot 1](./images/step-1.png)

> **Figure Analysis:** Identifying the lab 'SQL injection vulnerability allowing login bypass' under the Apprentice tier in the PortSwigger Web Security Academy catalog.

### Step 2: Reviewing Lab Briefing & Accessing Instance

![Screenshot 2](./images/step-2.png)

> **Figure Analysis:** Reading the briefing at /web-security/sql-injection/lab-login-bypass. The objective is to perform a SQL injection attack that logs into the application as the administrator user. Clicking 'ACCESS THE LAB' opens the environment.

### Step 3: Navigating to User Account Login Section

![Screenshot 3](./images/step-3.png)

> **Figure Analysis:** Landing on the store homepage at https://0a9b007d0382ee7286f0ee7b005000fa.web-security-academy.net and clicking the 'My account' navigation link in the top right header.

### Step 4: Inspecting the Login Interface

![Screenshot 4](./images/step-4.png)

> **Figure Analysis:** Accessing the login interface at /login containing 'Username' and 'Password' input fields and the 'Log in' submission button.

### Step 5: Submitting SQL Comment-Out PoC in Username Field

![Screenshot 5](./images/step-5.png)

> **Figure Analysis:** Entering administrator'-- in the Username field with a dummy password. The payload terminates the string and comments out the password verification clause in the backend query.

### Step 6: Confirming Admin Session Access & Solved Status

![Screenshot 6](./images/step-6.png)

> **Figure Analysis:** The application authenticates the session as the administrator user at /my-account?id=administrator. The page displays 'Your username is: administrator' alongside the 'Congratulations, you solved the lab!' notification.

## 4. Defensive Remediation & Secure Coding Guidelines

1. Use Prepared Statements for Authentication: Parameterize both username and password query parameters to ensure input values are treated solely as literals.

2. Secure Password Verification: Decouple user lookup from password verification. Query the user record by parameterized username first, then verify the supplied password against the stored cryptographic hash using a robust function like Argon2id, bcrypt, or PBKDF2.

3. Account Lockout and Rate Limiting: Implement account lockout policies, rate limiting, and multi-factor authentication (MFA) to prevent automated credential testing.

**Reference Remediation Code Implementation:**

```java
// Secure Authentication Workflow in Java
String sql = "SELECT password_hash FROM users WHERE username = ?";
PreparedStatement stmt = conn.prepareStatement(sql);
stmt.setString(1, username);
ResultSet rs = stmt.executeQuery();
if (rs.next()) {
    String storedHash = rs.getString("password_hash");
    if (BCrypt.checkpw(password, storedHash)) {
        // Grant authenticated session
    }
}
```

---

> Original Document: [Lab_02_SQLi_Login_Bypass.docx](./Lab_02_SQLi_Login_Bypass.docx)
