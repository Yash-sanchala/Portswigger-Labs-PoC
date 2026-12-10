# Lab 5: DOM XSS in document.write Sink Using Source location.search

**PortSwigger Web Security Academy | Tier: Apprentice | DOM-Based Cross-Site Scripting**

| Field | Details |
| :--- | :--- |
| **Vulnerability Class:** | DOM-Based Cross-Site Scripting [CWE-79: Improper Neutralization of Input During Web Page Generation] |
| **Assigned Severity:** | Medium (Tier: Apprentice) |
| **Lab Target URL:** | https://0a0600ac048a5a5f80ef1220003000e2.web-security-academy.net |
| **Target Parameter / Sink:** | search (URL Query Parameter via location.search) |

## 1. Vulnerability Overview & Root Cause Analysis

This lab features a client-side DOM-based cross-site scripting vulnerability. The client-side JavaScript reads user input from window.location.search (Source) and writes it directly into the document using document.write() (Sink). Specifically, the script executes: document.write('<img src="/resources/images/tracker.gif?searchTerms=' + query + '">'); without sanitizing the search parameter.

## 2. Proof of Concept & Exploitation Mechanics

The query parameter is reflected inside the src attribute of an <img> tag created via document.write(). By injecting a double quote to close the src attribute and an onload or onerror handler (e.g. yash" onload="alert(1)" or "><svg onload=alert(1)>), the client script writes the malicious attributes/tags directly into the page DOM, triggering JavaScript execution as soon as the element is rendered.

> **Observed Execution Result & Verification Status:**
> Passing the payload in the search field generated a modified DOM element containing the event handler, triggering the alert(1) dialog and successfully completing the lab.

## 3. Step-by-Step Proof of Concept Walkthrough & Evidence

### Step 1: Selecting DOM-Based XSS Category

![Screenshot 1](./images/step-1.png)

> **Figure Analysis:** Navigating to the 'DOM-based XSS' module in the PortSwigger learning materials.

### Step 2: Locating document.write Sink Lab

![Screenshot 2](./images/step-2.png)

> **Figure Analysis:** Opening 'DOM XSS in document.write sink using source location.search' (Apprentice level).

### Step 3: Launching the Target Application

![Screenshot 3](./images/step-3.png)

> **Figure Analysis:** Accessing the lab instance at https://0a0600ac048a5a5f80ef1220003000e2.web-security-academy.net.

### Step 4: Examining the Homepage Search Feature

![Screenshot 4](./images/step-4.png)

> **Figure Analysis:** Locating the search bar on the blog homepage to analyze its client-side processing.

### Step 5: Inspecting Client-Side Source in DevTools

![Screenshot 5](./images/step-5.png)

> **Figure Analysis:** Opening browser Developer Tools to trace the JavaScript functions that process search input.

### Step 6: Tracing the Data Flow from Source to Sink

![Screenshot 6](./images/step-6.png)

> **Figure Analysis:** Identifying the vulnerable snippet where location.search is extracted and written directly to document.write().

### Step 7: Testing Breakout Payload in DevTools Elements Tab

![Screenshot 7](./images/step-7.png)

> **Figure Analysis:** Submitting yash" onload="alert(1)" and inspecting the Elements panel, observing how the injected attributes break out of the <img> src attribute.

### Step 8: Verifying Code Execution & Lab Resolution

![Screenshot 8](./images/step-8.png)

> **Figure Analysis:** The onload event triggers, executing alert(1) and marking the lab solved.

## 4. Defensive Remediation & Secure Coding Guidelines

1. Avoid Dangerous Execution Sinks: Discontinue the use of document.write() for dynamic DOM manipulation.

2. Safe DOM APIs: Use modern, safe APIs such as document.createElement() and element.setAttribute(), or element.textContent to manipulate the DOM safely.

3. Client-Side Sanitization: If raw HTML strings must be processed, sanitize them using DOMPurify before writing to the document.

**Reference Remediation Code Implementation:**

```java
// Safe DOM Element Creation in JavaScript
const img = document.createElement('img');
const params = new URLSearchParams(window.location.search);
img.src = '/resources/images/tracker.gif?searchTerms=' + encodeURIComponent(params.get('search') || '');
document.body.appendChild(img);
```

---

> Original Document: [Lab_05_DOM_XSS_document_write_Sink.docx](./Lab_05_DOM_XSS_document_write_Sink.docx)
