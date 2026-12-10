# Lab 8: DOM XSS in jQuery Selector Sink Using a hashchange Event

**PortSwigger Web Security Academy | Tier: Apprentice | DOM-Based Cross-Site Scripting**

| Field | Details |
| :--- | :--- |
| **Vulnerability Class:** | DOM-Based Cross-Site Scripting [CWE-79: Improper Neutralization of Input During Web Page Generation] |
| **Assigned Severity:** | High (Tier: Apprentice) |
| **Lab Target URL:** | https://0a8e00a40482f4ac807c03ca00d50089.web-security-academy.net |
| **Target Parameter / Sink:** | location.hash (via hashchange Event Listener) |

## 1. Vulnerability Overview & Root Cause Analysis

This lab features a DOM-based cross-site scripting vulnerability arising from an insecure jQuery selector sink combined with a window.onhashchange event listener. The application executes: jQuery(window).on('hashchange', function() { var post = jQuery(location.hash); if (post.length) { post[0].scrollIntoView(); } });. In older jQuery versions, if an HTML string is supplied to the jQuery selector, jQuery creates new DOM elements rather than querying existing elements.

## 2. Proof of Concept & Exploitation Mechanics

An attacker can host an exploit page on PortSwigger Exploit Server that delivers an inline <iframe> pointing to the vulnerable blog: <iframe src="https://TARGET/#" onload="this.src+='<img src=x onerror=print()>'"></iframe>. When the iframe loads, its onload event handler appends the malicious image tag to the iframe URL hash, triggering the hashchange event in the victim's browser. The vulnerable jQuery selector parses the HTML tag, creates the element, and invokes print() via the onerror callback with zero user interaction.

> **Observed Execution Result & Verification Status:**
> Deploying the exploit on the Exploit Server and testing 'View exploit' immediately launched the browser's native Print dialog. Delivering the exploit to the simulated victim successfully completed the lab.

## 3. Step-by-Step Proof of Concept Walkthrough & Evidence

### Step 1: Locating DOM XSS in jQuery Selector Sink Lab

![Screenshot 1](./images/step-1.png)

> **Figure Analysis:** Finding 'DOM XSS in jQuery selector sink using a hashchange event' (Apprentice level) in the academy dashboard.

### Step 2: Reviewing Lab Briefing & Accessing Lab

![Screenshot 2](./images/step-2.png)

> **Figure Analysis:** Reviewing the objective to deliver an exploit to the victim calling the print() function and launching the instance.

### Step 3: Inspecting the Hashchange Event Listener

![Screenshot 3](./images/step-3.png)

> **Figure Analysis:** Analyzing the client script on the home page observing the jQuery hash selector sink.

### Step 4: Testing Selector Behavior in DevTools

![Screenshot 4](./images/step-4.png)

> **Figure Analysis:** Inspecting how location.hash is parsed and processed by jQuery's selector logic.

### Step 5: Opening Exploit Server Configuration

![Screenshot 5](./images/step-5.png)

> **Figure Analysis:** Accessing the PortSwigger Exploit Server interface to craft the victim-targeted delivery page.

### Step 6: Formulating the Iframe Hash Change Payload

![Screenshot 6](./images/step-6.png)

> **Figure Analysis:** Constructing an iframe payload that initially loads the blog and mutates the hash on load to trigger the event.

### Step 7: Configuring Exploit Server Body

![Screenshot 7](./images/step-7.png)

> **Figure Analysis:** Entering <iframe src="https://0a8e00a40482f4ac807c03ca00d50089.web-security-academy.net/#" onload="this.src+='<img src=x onerror=print()>'"></iframe> into the Exploit Server Body field.

### Step 8: Testing Exploit Locally via 'View Exploit'

![Screenshot 8](./images/step-8.png)

> **Figure Analysis:** Clicking 'View exploit' loads the page, triggering the hashchange event and automatically opening the browser Print dialog.

### Step 9: Delivering the Exploit to the Victim

![Screenshot 9](./images/step-9.png)

> **Figure Analysis:** Clicking 'Deliver exploit to victim' to send the attack page to the automated headless victim bot.

### Step 10: Confirming Successful Victim Exploitation & Solved Status

![Screenshot 10](./images/step-10.png)

> **Figure Analysis:** The victim browser executes print(), confirming successful zero-click exploitation and marking the lab Solved.

## 4. Defensive Remediation & Secure Coding Guidelines

1. Upgrade jQuery Library: Upgrade to jQuery 3.0.0 or higher, which enforces strict separation between selector queries and HTML element creation.

2. Never Pass Untrusted Hash Values to jQuery Selectors: Use native DOM methods like document.getElementById(location.hash.slice(1)) instead of jQuery's generic selector.

3. Validate Hash Format: Enforce regex validation on location.hash (e.g. /^#[a-zA-Z0-9_-]+$/) before attempting DOM operations.

**Reference Remediation Code Implementation:**

```javascript
// Secure Hashchange Implementation
window.addEventListener('hashchange', function() {
    const targetId = location.hash.replace(/^#/, '');
    if (/^[a-zA-Z0-9_-]+$/.test(targetId)) {
        const el = document.getElementById(targetId);
        if (el) el.scrollIntoView();
    }
});
```

---

> Original Document: [Lab_08_DOM_XSS_jQuery_Selector_hashchange.docx](./Lab_08_DOM_XSS_jQuery_Selector_hashchange.docx)
