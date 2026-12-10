# Lab 9: Reflected XSS into Attribute with Angle Brackets HTML-Encoded

**PortSwigger Web Security Academy | Tier: Apprentice | Reflected Cross-Site Scripting (Attribute Injection)**

| Field | Details |
| :--- | :--- |
| **Vulnerability Class:** | Reflected Cross-Site Scripting (Attribute Injection) [CWE-79: Improper Neutralization of Input During Web Page Generation] |
| **Assigned Severity:** | Medium (Tier: Apprentice) |
| **Lab Target URL:** | https://0aaf00ac035749068153987d00810058.web-security-academy.net |
| **Target Parameter / Sink:** | search (HTTP GET Parameter) |

## 1. Vulnerability Overview & Root Cause Analysis

This lab contains a reflected cross-site scripting vulnerability where user input is reflected within an HTML input element's attribute: <input type="text" name="search" value="USER_INPUT">. The server-side filter HTML-encodes angle brackets (< and >), preventing the creation of new HTML tags. However, double quote characters (") are not encoded, allowing an attacker to escape the value attribute and inject inline HTML event handlers.

## 2. Proof of Concept & Exploitation Mechanics

By entering yash" onmouseover="alert(1) into the search field, the server constructs: <input type="text" name="search" value="yash" onmouseover="alert(1)">. Because the double quote is not escaped, it terminates the value attribute value. The browser interprets onmouseover="alert(1)" as an active event handler on the input element. Hovering the mouse over the input box immediately executes alert(1).

> **Observed Execution Result & Verification Status:**
> Submitting the payload resulted in the modified input tag. Mousing over the search field triggered the alert dialog, solving the lab.

## 3. Step-by-Step Proof of Concept Walkthrough & Evidence

### Step 1: Locating Reflected XSS Attribute Context Lab

![Screenshot 1](./images/step-1.png)

> **Figure Analysis:** Finding 'Reflected XSS into attribute with angle brackets HTML-encoded' (Apprentice level) in the academy index.

### Step 2: Reviewing Attribute Reflection Specifications

![Screenshot 2](./images/step-2.png)

> **Figure Analysis:** Reviewing the briefing explaining that angle brackets are encoded while double quotes remain unescaped.

### Step 3: Accessing Lab Instance & Locating Search Field

![Screenshot 3](./images/step-3.png)

> **Figure Analysis:** Opening the blog at https://0aaf00ac035749068153987d00810058.web-security-academy.net and focusing on the search input.

### Step 4: Probing Filter Behavior with Test Input

![Screenshot 4](./images/step-4.png)

> **Figure Analysis:** Submitting 'yash' and inspecting the HTML source in DevTools to confirm reflection inside the <input value="..."> attribute.

### Step 5: Injecting Attribute Breakout & Event Handler

![Screenshot 5](./images/step-5.png)

> **Figure Analysis:** Entering yash" onmouseover="alert(1) into the search field to break out of the value attribute.

### Step 6: Inspecting Rendered Element in DevTools

![Screenshot 6](./images/step-6.png)

> **Figure Analysis:** Verifying that the browser constructed <input type="text" name="search" value="yash" onmouseover="alert(1)">.

### Step 7: Triggering onmouseover Event & Confirming Resolution

![Screenshot 7](./images/step-7.png)

> **Figure Analysis:** Hovering the mouse over the search input triggers alert(1), solving the lab with the confirmation banner.

## 4. Defensive Remediation & Secure Coding Guidelines

1. Context-Aware Attribute Output Encoding: When reflecting data inside HTML attributes, ensure quotes (" and ') are encoded into HTML entities (&quot; and &#39;), alongside ampersands (&amp;).

2. Always Quote HTML Attributes: Enclose all HTML attribute values in double quotes to prevent whitespace-based delimiter breakouts.

3. Modern Templating Systems: Utilize frameworks that differentiate between HTML body context and HTML attribute context when encoding.

**Reference Remediation Code Implementation:**

```java
// Secure Contextual Attribute Encoding in Java
String safeAttr = Encode.forHtmlAttribute(request.getParameter("search"));
out.println("<input type='text' name='search' value='" + safeAttr + "'>");
```

---

> Original Document: [Lab_09_Reflected_XSS_Attribute_Angle_Brackets_Encoded.docx](./Lab_09_Reflected_XSS_Attribute_Angle_Brackets_Encoded.docx)
