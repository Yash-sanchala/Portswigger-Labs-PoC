# Lab 6: DOM XSS in innerHTML Sink Using Source location.search

**PortSwigger Web Security Academy | Tier: Apprentice | DOM-Based Cross-Site Scripting**

| Field | Details |
| :--- | :--- |
| **Vulnerability Class:** | DOM-Based Cross-Site Scripting [CWE-79: Improper Neutralization of Input During Web Page Generation] |
| **Assigned Severity:** | Medium (Tier: Apprentice) |
| **Lab Target URL:** | https://0ac400cf03c71eb583976c6d00270000.web-security-academy.net |
| **Target Parameter / Sink:** | search (URL Query Parameter via location.search) |

## 1. Vulnerability Overview & Root Cause Analysis

This lab contains a DOM-based cross-site scripting vulnerability where client-side JavaScript reads search terms from location.search and assigns the value directly to an element's innerHTML property: document.getElementById('searchMessage').innerHTML = query;. Under modern HTML5 specifications, inline <script> tags injected via innerHTML do not execute. Therefore, alternative vectors using elements with inline event handlers must be evaluated.

## 2. Proof of Concept & Exploitation Mechanics

Because <script> elements are blocked by HTML5 innerHTML parsing rules, an attacker can supply an HTML tag with an inline error event handler: <img src=1 onerror=alert(1)>. When the innerHTML assignment occurs, the browser immediately attempts to load the image from the invalid source '1', triggering the onerror event handler and executing alert(1).

> **Observed Execution Result & Verification Status:**
> Submitting <img src=1 onerror=alert(1)> into the search field caused the browser to render the broken image element, triggering the onerror event and executing the alert(1) popup, successfully solving the lab.

## 3. Step-by-Step Proof of Concept Walkthrough & Evidence

### Step 1: Locating DOM XSS innerHTML Sink Lab

![Screenshot 1](./images/step-1.png)

> **Figure Analysis:** Selecting 'DOM XSS in innerHTML sink using source location.search' (Apprentice level) in the academy dashboard.

### Step 2: Accessing Lab Details & Environment

![Screenshot 2](./images/step-2.png)

> **Figure Analysis:** Reviewing the lab description detailing the innerHTML sink and launching the lab instance.

### Step 3: Inspecting Client-Side Script Architecture

![Screenshot 3](./images/step-3.png)

> **Figure Analysis:** Examining the JavaScript function responsible for updating the search header via innerHTML.

### Step 4: Submitting Image Event Handler Vector

![Screenshot 4](./images/step-4.png)

> **Figure Analysis:** Entering <img src=1 onerror=alert(1)> into the search input and submitting the search request.

### Step 5: Verifying Asynchronous Execution & Solved Status

![Screenshot 5](./images/step-5.png)

> **Figure Analysis:** The invalid image URL triggers the onerror callback, executing alert(1) and confirming lab completion.

## 4. Defensive Remediation & Secure Coding Guidelines

1. Use textContent Instead of innerHTML: For rendering plain text strings, always use element.textContent or element.innerText instead of innerHTML.

2. Sanitize Inputs with DOMPurify: If HTML markup must be rendered, sanitize the user input using DOMPurify.sanitize(userInput) before assignment.

3. Enforce Content Security Policy: Deploy CSP policies that forbid unsafe inline handlers (e.g. script-src 'self' without 'unsafe-inline').

**Reference Remediation Code Implementation:**

```java
// Safe Text Rendering in JavaScript
const params = new URLSearchParams(window.location.search);
document.getElementById('searchMessage').textContent = params.get('search') || '';
```

---

> Original Document: [Lab_06_DOM_XSS_innerHTML_Sink.docx](./Lab_06_DOM_XSS_innerHTML_Sink.docx)
