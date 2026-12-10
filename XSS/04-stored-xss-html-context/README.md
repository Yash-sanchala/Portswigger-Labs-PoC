# Lab 4: Stored XSS into HTML Context with Nothing Encoded

**PortSwigger Web Security Academy | Tier: Apprentice | Stored Cross-Site Scripting (Persistent XSS)**

| Field | Details |
| :--- | :--- |
| **Vulnerability Class:** | Stored Cross-Site Scripting (Persistent XSS) [CWE-79: Improper Neutralization of Input During Web Page Generation] |
| **Assigned Severity:** | High (Tier: Apprentice) |
| **Lab Target URL:** | https://0af600e5045c35c680a1c6aa00d900dd.web-security-academy.net |
| **Target Parameter / Sink:** | comment (HTTP POST Parameter) |

## 1. Vulnerability Overview & Root Cause Analysis

This lab demonstrates a stored cross-site scripting vulnerability within the blog post comment feature. When a reader submits a comment on a blog post, the comment text is persisted into the database. Whenever any visitor browses that blog post, the stored comment is retrieved from the database and embedded directly into the response HTML without sanitization or HTML encoding.

## 2. Proof of Concept & Exploitation Mechanics

By entering <script>alert('YASH')</script> into the comment body alongside dummy author details, the script string is permanently stored in the backend database. Every subsequent request to that blog post causes the web server to render the raw script tags inside the comment list, resulting in automatic execution in the browser of any user who loads the article.

> **Observed Execution Result & Verification Status:**
> Submitting the comment resulted in the confirmation message 'Thank you for your comment!'. Upon viewing the post, the stored script executed immediately, triggering the alert and successfully solving the lab.

## 3. Step-by-Step Proof of Concept Walkthrough & Evidence

### Step 1: Navigating to Stored XSS Topic

![Screenshot 1](./images/step-1.png)

> **Figure Analysis:** Browsing all learning materials and selecting 'Stored XSS' from the Cross-site scripting topic list.

### Step 2: Locating the Stored XSS Lab

![Screenshot 2](./images/step-2.png)

> **Figure Analysis:** Identifying 'Stored XSS into HTML context with nothing encoded' (Apprentice level) in the learning path.

### Step 3: Launching Lab Instance

![Screenshot 3](./images/step-3.png)

> **Figure Analysis:** Reviewing the objective to call the alert function via the comment feature and clicking 'ACCESS THE LAB'.

### Step 4: Browsing a Blog Article

![Screenshot 4](./images/step-4.png)

> **Figure Analysis:** Opening an article on the blog application to access the post-level discussion thread.

### Step 5: Locating the 'Leave a comment' Section

![Screenshot 5](./images/step-5.png)

> **Figure Analysis:** Scrolling to the bottom of the blog article to access the comment submission form.

### Step 6: Reviewing Payload Documentation

![Screenshot 6](./images/step-6.png)

> **Figure Analysis:** Reviewing categorized payload references to select an effective vector for an unencoded HTML body context.

### Step 7: Preparing the Script Tag Payload

![Screenshot 7](./images/step-7.png)

> **Figure Analysis:** Formulating the verification script <script>alert('YASH')</script> to confirm execution.

### Step 8: Submitting the Stored XSS Payload

![Screenshot 8](./images/step-8.png)

> **Figure Analysis:** Populating the Comment field with <script>alert('YASH')</script>, entering Name ('xys'), Email ('uiiub@gmail.com'), and Website, then clicking 'Post Comment'.

### Step 9: Confirming Persistent Execution & Solved Status

![Screenshot 9](./images/step-9.png)

> **Figure Analysis:** The comment is stored. The application renders the comment and executes the script, marking the lab as Solved.

## 4. Defensive Remediation & Secure Coding Guidelines

1. Server-Side Input Sanitization: Validate and sanitize all incoming text before writing it to persistent storage using an established HTML sanitizer (such as OWASP Java HTML Sanitizer or DOMPurify on Node.js).

2. Context-Aware Output Encoding: Ensure that all persisted data retrieved from the database is HTML-entity encoded before being rendered in the web page.

3. Implement Cookie Protection: Set the HttpOnly flag on session cookies to prevent stored scripts from stealing authentication tokens.

**Reference Remediation Code Implementation:**

```php
// Secure Output Encoding in PHP
echo htmlspecialchars($comment['text'], ENT_QUOTES | ENT_HTML5, 'UTF-8');
```

---

> Original Document: [Lab_04_Stored_XSS_HTML_Context.docx](./Lab_04_Stored_XSS_HTML_Context.docx)
