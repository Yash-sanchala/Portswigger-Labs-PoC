# Lab 11: Reflected XSS into a JavaScript String with Angle Brackets HTML-Encoded

**PortSwigger Web Security Academy | Tier: Apprentice | Reflected Cross-Site Scripting (JavaScript String Context)**

| Field | Details |
| :--- | :--- |
| **Vulnerability Class:** | Reflected Cross-Site Scripting (JavaScript String Context) [CWE-79: Improper Neutralization of Input During Web Page Generation] |
| **Assigned Severity:** | Medium (Tier: Apprentice) |
| **Lab Target URL:** | https://0a61008c032ba850808c03df0098005e.web-security-academy.net |
| **Target Parameter / Sink:** | search (HTTP GET Parameter) |

## 1. Vulnerability Overview & Root Cause Analysis

This lab features a reflected cross-site scripting vulnerability where user input is reflected directly inside a JavaScript string literal within a script block: <script>var searchTerms = 'USER_INPUT'; ...</script>. The server-side filter encodes angle brackets (< and >), preventing an attacker from escaping the script tag via </script>. However, single quotes (') and arithmetic/concatenation operators are not escaped or filtered.

## 2. Proof of Concept & Exploitation Mechanics

By supplying the string '-alert(1)-' as the search parameter, the server constructs the inline script: var searchTerms = ''-alert(1)-'';. The first single quote closes the string literal, the minus operator (-) evaluates alert(1), and the trailing minus and quote maintain syntactic validity with the closing quote. The browser executes alert(1) immediately upon script interpretation.

> **Observed Execution Result & Verification Status:**
> Submitting '-alert(1)-' in the search bar immediately triggered the alert(1) popup upon page load, confirming script evaluation in the JavaScript context and completing the lab.

## 3. Step-by-Step Proof of Concept Walkthrough & Evidence

### Step 1: Locating Reflected XSS in JavaScript String Lab

![Screenshot 1](./images/step-1.png)

> **Figure Analysis:** Finding 'Reflected XSS into a JavaScript string with angle brackets HTML encoded' (Apprentice level) in the academy dashboard.

### Step 2: Reviewing JavaScript Context Specifications

![Screenshot 2](./images/step-2.png)

> **Figure Analysis:** Analyzing the lab briefing regarding single quote reflection inside a script variable.

### Step 3: Accessing Target Search Application

![Screenshot 3](./images/step-3.png)

> **Figure Analysis:** Opening the blog search page at https://0a61008c032ba850808c03df0098005e.web-security-academy.net.

### Step 4: Submitting String Breakout Payload

![Screenshot 4](./images/step-4.png)

> **Figure Analysis:** Entering '-alert(1)-' into the search input and clicking 'Search'.

### Step 5: Observing Immediate Script Evaluation

![Screenshot 5](./images/step-5.png)

> **Figure Analysis:** The JavaScript engine evaluates the arithmetic expression, executing alert(1) immediately during script compilation.

### Step 6: Confirming Lab Resolution Status

![Screenshot 6](./images/step-6.png)

> **Figure Analysis:** The search results page loads with the solved banner confirming: 'Congratulations, you solved the lab!'.

## 4. Defensive Remediation & Secure Coding Guidelines

1. Avoid Inlining Dynamic Data in Script Blocks: Never concatenate server-side variables directly into inline <script> blocks.

2. Use Safe Data Attributes: Place server-side data into HTML data-* attributes using standard HTML encoding, then read them via JavaScript using element.dataset.

3. Unicode Escaping / JSON Serialization: If dynamic data must be passed to JavaScript, use secure JSON serializers or Unicode escaping (e.g., encoding ' as \u0027).

**Reference Remediation Code Implementation:**

```java
// Secure Data Transfer using Data Attributes
// Server-side (HTML template):
<div id="searchData" data-search="<?= htmlspecialchars($searchTerms, ENT_QUOTES, 'UTF-8') ?>"></div>
// Client-side (JavaScript):
const search = document.getElementById('searchData').dataset.search;
```

---

> Original Document: [Lab_11_Reflected_XSS_JS_String_Angle_Brackets_Encoded.docx](./Lab_11_Reflected_XSS_JS_String_Angle_Brackets_Encoded.docx)
