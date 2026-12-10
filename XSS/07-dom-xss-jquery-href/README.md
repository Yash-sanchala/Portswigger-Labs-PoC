# Lab 7: DOM XSS in jQuery Anchor href Attribute Sink Using location.search Source

**PortSwigger Web Security Academy | Tier: Apprentice | DOM-Based Cross-Site Scripting**

| Field | Details |
| :--- | :--- |
| **Vulnerability Class:** | DOM-Based Cross-Site Scripting [CWE-79: Improper Neutralization of Input During Web Page Generation] |
| **Assigned Severity:** | Medium (Tier: Apprentice) |
| **Lab Target URL:** | https://0ae900920486515f80a717e600a30088.web-security-academy.net |
| **Target Parameter / Sink:** | returnPath (URL Query Parameter via location.search) |

## 1. Vulnerability Overview & Root Cause Analysis

This lab contains a DOM-based cross-site scripting flaw in the feedback submission flow. The page utilizes jQuery to dynamically update the destination URL of a 'Back' or 'Submit feedback' anchor element using a URL parameter: jQuery('#backLink').attr('href', new URLSearchParams(window.location.search).get('returnPath')). The application does not validate the protocol scheme of the URL.

## 2. Proof of Concept & Exploitation Mechanics

Modern browsers support pseudo-protocol URIs such as javascript:. When an anchor tag's href attribute contains a javascript: URL, clicking the link executes the JavaScript code within the context of the current origin. By passing returnPath=javascript:alert(document.cookie), the application assigns this string to the anchor's href attribute. Clicking the link triggers the alert containing the session cookie.

> **Observed Execution Result & Verification Status:**
> Inspecting the anchor element confirmed href="/feedback?returnPath=javascript:alert(document.cookie)". Clicking the feedback link executed the payload, revealing the cookie and marking the lab solved.

## 3. Step-by-Step Proof of Concept Walkthrough & Evidence

### Step 1: Locating jQuery Anchor href Sink Lab

![Screenshot 1](./images/step-1.png)

> **Figure Analysis:** Finding 'DOM XSS in jQuery anchor href attribute sink using location.search source' (Apprentice level) in the academy catalog.

### Step 2: Reviewing Lab Briefing & Accessing Instance

![Screenshot 2](./images/step-2.png)

> **Figure Analysis:** Reviewing the briefing detailing the vulnerable jQuery attr('href', ...) assignment and accessing the lab.

### Step 3: Navigating to the 'Submit feedback' Page

![Screenshot 3](./images/step-3.png)

> **Figure Analysis:** Landing on the blog homepage and clicking the 'Submit feedback' link in the top navigation header.

### Step 4: Inspecting Client-Side jQuery Script

![Screenshot 4](./images/step-4.png)

> **Figure Analysis:** Using DevTools to inspect the client script responsible for modifying the back link href from the returnPath parameter.

### Step 5: Formulating and Passing returnPath Parameter

![Screenshot 5](./images/step-5.png)

> **Figure Analysis:** Testing input by navigating to /feedback?returnPath=/feedback and preparing the pseudo-protocol vector.

### Step 6: Inspecting Rendered Anchor Element in DevTools

![Screenshot 6](./images/step-6.png)

> **Figure Analysis:** Verifying that the anchor element renders <a href="/feedback?returnPath=javascript:alert(document.cookie)">Submit feedback</a>.

### Step 7: Executing Payload & Verifying Lab Resolution

![Screenshot 7](./images/step-7.png)

> **Figure Analysis:** Clicking the anchor link executes javascript:alert(document.cookie), displaying the cookie alert and solving the lab.

## 4. Defensive Remediation & Secure Coding Guidelines

1. Protocol Scheme Whitelisting: Strictly validate all dynamic URL values against a whitelist of approved protocols (e.g., http:, https:) or enforce that the path begins with a forward slash (/) followed exclusively by alphanumeric characters, rejecting any colon (:) characters.

2. Avoid Dynamic href Assignment from Untrusted Sources: Do not directly bind location.search values to navigation attributes without strict parsing.

3. Set Cookie Security Flags: Always set HttpOnly and SameSite=Lax/Strict on cookies.

**Reference Remediation Code Implementation:**

```java
// Secure URL Protocol Validation in JavaScript
function setSafeReturnPath(url) {
    const cleanUrl = new URL(url, window.location.origin);
    if (cleanUrl.protocol === 'http:' || cleanUrl.protocol === 'https:') {
        document.getElementById('backLink').setAttribute('href', cleanUrl.pathname);
    }
}
```

---

> Original Document: [Lab_07_DOM_XSS_jQuery_href_Sink.docx](./Lab_07_DOM_XSS_jQuery_href_Sink.docx)
