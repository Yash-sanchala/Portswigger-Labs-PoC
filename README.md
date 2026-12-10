# PortSwigger Web Security Academy — Labs & PoCs

**Author:** Yash Sanchala | **Portfolio:** [yashsanchala.netlify.app](https://yashsanchala.netlify.app/)

A collection of custom Proof-of-Concept (PoC) exploit scripts, Burp Suite workflows, and remediation notes for PortSwigger Web Security Academy labs.

![Labs Solved](https://img.shields.io/badge/Labs%20Solved-11%2F11-brightgreen)
![Topics](https://img.shields.io/badge/Topics-SQLi%20%7C%20XSS-blue)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-orange)

> **Disclaimer:** All scripts and write-ups in this repository are strictly for educational purposes and authorized practice on PortSwigger Web Security Academy labs.

---

## 📊 Progress Overview

| Category | Labs Solved | Topics Covered |
| :--- | :---: | :--- |
| **SQL Injection (SQLi)** | 2 | In-band SQLi (`WHERE` clause), Authentication Bypass |
| **Reflected XSS** | 3 | HTML Context, Attribute Injection, JavaScript String Context |
| **Stored XSS** | 2 | HTML Context, Anchor `href` Pseudo-Protocol |
| **DOM-Based XSS** | 4 | `document.write`, `innerHTML`, jQuery `href` Sink, jQuery Selector (`hashchange`) |
| **Total** | **11** | **11 / 11 Solved** |

---

## Repository Index

| Lab # | Category | Lab Title & Topic | Vulnerability Type | Status | PoC / Write-up |
| :---: | :--- | :--- | :--- | :---: | :--- |
| **Lab 1** | SQL Injection | SQL Injection Vulnerability in WHERE Clause Allowing Retrieval of Hidden Data | SQL Injection (In-band SQLi) | ✅ Solved | [View Folder](./SQL-Injection/01-sqli-where-clause) |
| **Lab 2** | SQL Injection | SQL Injection Vulnerability Allowing Login Bypass | SQL Injection (Authentication Bypass) | ✅ Solved | — |
| **Lab 3** | Cross-Site Scripting | Reflected XSS into HTML Context with Nothing Encoded | Reflected Cross-Site Scripting (XSS) | ✅ Solved | — |
| **Lab 4** | Cross-Site Scripting | Stored XSS into HTML Context with Nothing Encoded | Stored Cross-Site Scripting (Persistent XSS) | ✅ Solved | — |
| **Lab 5** | Cross-Site Scripting | DOM XSS in `document.write` Sink Using Source `location.search` | DOM-Based Cross-Site Scripting | ✅ Solved | — |
| **Lab 6** | Cross-Site Scripting | DOM XSS in `innerHTML` Sink Using Source `location.search` | DOM-Based Cross-Site Scripting | ✅ Solved | — |
| **Lab 7** | Cross-Site Scripting | DOM XSS in jQuery Anchor `href` Attribute Sink Using `location.search` Source | DOM-Based Cross-Site Scripting | ✅ Solved | — |
| **Lab 8** | Cross-Site Scripting | DOM XSS in jQuery Selector Sink Using a `hashchange` Event | DOM-Based Cross-Site Scripting | ✅ Solved | — |
| **Lab 9** | Cross-Site Scripting | Reflected XSS into Attribute with Angle Brackets HTML-Encoded | Reflected Cross-Site Scripting (Attribute Injection) | ✅ Solved | — |
| **Lab 10** | Cross-Site Scripting | Stored XSS into Anchor `href` Attribute with Double Quotes HTML-Encoded | Stored Cross-Site Scripting (Attribute Pseudo-Protocol) | ✅ Solved | — |
| **Lab 11** | Cross-Site Scripting | Reflected XSS into a JavaScript String with Angle Brackets HTML-Encoded | Reflected Cross-Site Scripting (JavaScript String Context) | ✅ Solved | — |

---

## 🔍 Key Concepts Covered

### 1. SQL Injection (Labs 1–2)
- **In-band SQLi in `WHERE` clauses:** Modifying query conditions to bypass category filters and expose hidden/unreleased records.
- **Authentication bypass:** Manipulating login query logic to authenticate without valid credentials.

### 2. Reflected & Stored XSS (Labs 3–4, 9–11)
- **Unencoded HTML context:** Direct script injection in reflected responses and persistent stored fields.
- **Context-aware XSS bypasses (angle brackets / double quotes encoded):**
  - Breaking out of HTML attributes via event handlers.
  - Exploiting anchor `href` attributes with `javascript:` pseudo-protocols.
  - Breaking out of JavaScript string literals when `<` and `>` are HTML-encoded.

### 3. DOM-Based XSS (Labs 5–8)
- **Sources & Sinks analysis:** Tracing user-controlled sources (`location.search`, `location.hash`) to unsafe DOM sinks:
  - `document.write()`
  - `element.innerHTML`
  - jQuery `attr('href', ...)`
  - jQuery selector `$()` triggered via `hashchange`

---

## 📚 References

- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [SQL Injection Learning Materials](https://portswigger.net/web-security/sql-injection)
- [Cross-Site Scripting (XSS) Learning Materials](https://portswigger.net/web-security/cross-site-scripting)
