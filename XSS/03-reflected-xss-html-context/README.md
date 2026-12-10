# Lab 3: Reflected XSS into HTML Context with Nothing Encoded

**PortSwigger Web Security Academy | Tier: Apprentice | Reflected Cross-Site Scripting (XSS)**

| Field | Details |
| :--- | :--- |
| **Vulnerability Class:** | Reflected Cross-Site Scripting (XSS) [CWE-79: Improper Neutralization of Input During Web Page Generation] |
| **Assigned Severity:** | High (Tier: Apprentice) |
| **Lab Target URL:** | https://0aec00ce03a8f646809ad5f300150049.web-security-academy.net |
| **Target Parameter / Sink:** | search (HTTP GET Parameter) |

## 1. Vulnerability Overview & Root Cause Analysis

This lab demonstrates a classic reflected cross-site scripting vulnerability in the blog's search query functionality. The web application receives a search string via the HTTP GET 'search' parameter and reflects it verbatim within the HTML response (e.g., <h1>0 search results for 'USER_INPUT'</h1>). No HTML sanitization, character escaping, or output encoding is performed by the server before returning the response.

## 2. Proof of Concept & Exploitation Mechanics

Submitting an HTML script tag payload (<script>alert('YASH')</script>) causes the browser's HTML parser to interpret the injected characters not as literal string text, but as a new executable script element. As the browser parses the response DOM tree, it executes the enclosed JavaScript code immediately within the security context of the current session.

> **Observed Execution Result & Verification Status:**
> When the payload was submitted through the search form, the browser executed the script and triggered a native alert modal displaying 'YASH'. The presence of the alert confirmed arbitrary client-side code execution.

## 3. Step-by-Step Proof of Concept Walkthrough & Evidence

### Step 1: Navigating to Web Security Academy Dashboard

![Screenshot 1](./images/step-1.png)

> **Figure Analysis:** Opening the PortSwigger dashboard and clicking on the 'Academy' section to browse available learning topics.

### Step 2: Accessing Learning Materials Directory

![Screenshot 2](./images/step-2.png)

> **Figure Analysis:** Clicking 'View all learning materials' to access the topic-based catalog of web vulnerabilities.

### Step 3: Selecting Cross-Site Scripting (Reflected XSS)

![Screenshot 3](./images/step-3.png)

> **Figure Analysis:** Under the Cross-site scripting topic in the materials list, selecting the 'Reflected XSS' subcategory.

### Step 4: Opening the Target Lab Briefing

![Screenshot 4](./images/step-4.png)

> **Figure Analysis:** Reviewing the briefing for 'Reflected XSS into HTML context with nothing encoded' explaining unsafe reflection mechanisms.

### Step 5: Launching the Target Lab Sandbox

![Screenshot 5](./images/step-5.png)

> **Figure Analysis:** Clicking the 'ACCESS THE LAB' button to spin up the dedicated application instance.

### Step 6: Locating the Search Input Field

![Screenshot 6](./images/step-6.png)

> **Figure Analysis:** The lab application opens as a blog at https://0aec00ce03a8f646809ad5f300150049.web-security-academy.net. Locating the 'Search the blog' input form.

### Step 7: Researching Standard XSS Payloads

![Screenshot 7](./images/step-7.png)

> **Figure Analysis:** Consulting industry-standard vulnerability testing resources (such as PayloadsAllTheThings) for baseline cross-site scripting test vectors.

### Step 8: Selecting Script Tag Verification Vector

![Screenshot 8](./images/step-8.png)

> **Figure Analysis:** Selecting the standard script tag payload <script>alert('XSS')</script> and customizing the message to 'YASH' to verify execution origin.

### Step 9: Submitting the Payload into the Search Field

![Screenshot 9](./images/step-9.png)

> **Figure Analysis:** Entering <script>alert('YASH')</script> into the search field and clicking the 'Search' button.

### Step 10: Confirming JavaScript Execution via Native Alert

![Screenshot 10](./images/step-10.png)

> **Figure Analysis:** The browser executes the reflected script and displays an alert dialog showing 'YASH', confirming client-side script execution.

## 4. Defensive Remediation & Secure Coding Guidelines

1. Context-Aware HTML Entity Encoding: Apply contextual HTML encoding to all user inputs reflected within the HTML body. Specifically, convert characters with syntactic meaning (<, >, ", ', &) into their respective HTML entities (&lt;, &gt;, &quot;, &#39;, &amp;).

2. Modern Web Templating Frameworks: Utilize templating engines (such as React, Angular, Thymeleaf, or Jinja2) that automatically perform contextual output encoding by default.

3. Content Security Policy (CSP): Deploy a strict CSP header (e.g., Content-Security-Policy: default-src 'self'; script-src 'self') that disables inline script execution and restricts unauthorized script evaluation.

**Reference Remediation Code Implementation:**

```java
// Secure Implementation in Java using OWASP Java Encoder
String safeSearch = Encode.forHtml(request.getParameter("search"));
out.println("<h1>Search results for: " + safeSearch + "</h1>");
```

---

> Original Document: [Lab_03_Reflected_XSS_HTML_Context.docx](./Lab_03_Reflected_XSS_HTML_Context.docx)
