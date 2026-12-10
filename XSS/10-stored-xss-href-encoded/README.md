# Lab 10: Stored XSS into Anchor href Attribute with Double Quotes HTML-Encoded

**PortSwigger Web Security Academy | Tier: Apprentice | Stored Cross-Site Scripting (Attribute Pseudo-Protocol)**

| Field | Details |
| :--- | :--- |
| **Vulnerability Class:** | Stored Cross-Site Scripting (Attribute Pseudo-Protocol) [CWE-79: Improper Neutralization of Input During Web Page Generation] |
| **Assigned Severity:** | Medium (Tier: Apprentice) |
| **Lab Target URL:** | https://0ab200a1041f62ef854040d5004900ab.web-security-academy.net |
| **Target Parameter / Sink:** | website (HTTP POST Parameter via Comments) |

## 1. Vulnerability Overview & Root Cause Analysis

This lab demonstrates stored cross-site scripting inside an anchor href attribute. The blog comment system accepts a 'Website' URL from commenters and renders the author's name as a hyperlink: <a href="WEBSITE_INPUT">AuthorName</a>. The server encodes double quotes (") and angle brackets, preventing attribute breakout. However, the application fails to validate the URI scheme.

## 2. Proof of Concept & Exploitation Mechanics

Because the application allows any protocol string to be stored in the href attribute, an attacker can submit javascript:alert(1) in the Website field. The server renders: <a href="javascript:alert(1)">AuthorName</a>. When a user clicks on the commenter's name, the browser evaluates the javascript: pseudo-protocol, executing alert(1).

> **Observed Execution Result & Verification Status:**
> Submitting a comment with Website set to javascript:alert(1) rendered a clickable author link. Clicking the link executed the alert and marked the lab solved.

## 3. Step-by-Step Proof of Concept Walkthrough & Evidence

### Step 1: Selecting Stored XSS into Anchor href Lab

![Screenshot 1](./images/step-1.png)

> **Figure Analysis:** Finding 'Stored XSS into anchor href attribute with double quotes HTML-encoded' (Apprentice level) in the academy dashboard.

### Step 2: Reviewing Lab Specifications & Accessing Instance

![Screenshot 2](./images/step-2.png)

> **Figure Analysis:** Reviewing the objective to execute alert(1) via comment author link and accessing the target instance.

### Step 3: Opening Article Discussion Thread

![Screenshot 3](./images/step-3.png)

> **Figure Analysis:** Opening a blog post ('The history of swigging port') to locate the comment submission form.

### Step 4: Submitting Comment with Pseudo-Protocol URL

![Screenshot 4](./images/step-4.png)

> **Figure Analysis:** Entering comment text, Name ('yash'), Email ('yash@gmail.com'), and entering javascript:alert(1) into the Website field.

### Step 5: Verifying Persistent Link & Solved Status

![Screenshot 5](./images/step-5.png)

> **Figure Analysis:** Submitting the form and clicking the author's name hyperlink. The browser executes javascript:alert(1) and confirms lab completion.

## 4. Defensive Remediation & Secure Coding Guidelines

1. Strict Protocol Whitelisting: Validate that user-supplied URLs start exclusively with http:// or https://. Disallow javascript:, data:, and vbscript: pseudo-protocols.

2. URL Parsing & Normalization: Use standard URL parsing libraries to inspect the parsed protocol property rather than relying on regex or prefix matching.

3. Apply rel="noopener noreferrer": Ensure external links do not have access to window.opener.

**Reference Remediation Code Implementation:**

```java
// Secure URL Protocol Whitelist in Java
URI uri = new URI(inputWebsite);
if (!"http".equalsIgnoreCase(uri.getScheme()) && !"https".equalsIgnoreCase(uri.getScheme())) {
    throw new IllegalArgumentException("Invalid URL scheme");
}
```

---

> Original Document: [Lab_10_Stored_XSS_Anchor_href_Double_Quotes_Encoded.docx](./Lab_10_Stored_XSS_Anchor_href_Double_Quotes_Encoded.docx)
