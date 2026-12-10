# PortSwigger Web Security Academy — Labs & PoCs

**Author:** Yash Sanchala | **Portfolio:** [yashsanchala.netlify.app](https://yashsanchala.netlify.app/)

A collection of Proof-of-Concept (PoC) writeups and workflows for PortSwigger Web Security Academy labs.

> **Disclaimer:** All writeups and PoCs in this repository are strictly for educational purposes and authorized practice on PortSwigger Web Security Academy labs.

## Labs & Writeups

| Lab # | Lab Title & Topic | Vulnerability Type | Status | Writeup / PoC |
| :---: | :--- | :--- | :---: | :--- |
| Lab 1 | SQL Injection Vulnerability in WHERE Clause Allowing Retrieval of Hidden Data | SQL Injection (In-band SQLi) | Solved | [View Writeup](./SQL-Injection/01-sqli-where-clause) |
| Lab 2 | SQL Injection Vulnerability Allowing Login Bypass | SQL Injection (Authentication Bypass) | Solved | [View Writeup](./SQL-Injection/02-sqli-login-bypass) |
| Lab 3 | Reflected XSS into HTML Context with Nothing Encoded | Reflected Cross-Site Scripting (XSS) | Solved | [View Writeup](./XSS/03-reflected-xss-html-context) |
| Lab 4 | Stored XSS into HTML Context with Nothing Encoded | Stored Cross-Site Scripting (Persistent XSS) | Solved | [View Writeup](./XSS/04-stored-xss-html-context) |
| Lab 5 | DOM XSS in `document.write` Sink Using Source `location.search` | DOM-Based Cross-Site Scripting | Solved | [View Writeup](./XSS/05-dom-xss-document-write) |
| Lab 6 | DOM XSS in `innerHTML` Sink Using Source `location.search` | DOM-Based Cross-Site Scripting | Solved | [View Writeup](./XSS/06-dom-xss-innerhtml) |
| Lab 7 | DOM XSS in jQuery Anchor `href` Attribute Sink Using `location.search` Source | DOM-Based Cross-Site Scripting | Solved | [View Writeup](./XSS/07-dom-xss-jquery-href) |
| Lab 8 | DOM XSS in jQuery Selector Sink Using a `hashchange` Event | DOM-Based Cross-Site Scripting | Solved | [View Writeup](./XSS/08-dom-xss-jquery-hashchange) |
| Lab 9 | Reflected XSS into Attribute with Angle Brackets HTML-Encoded | Reflected Cross-Site Scripting (Attribute Injection) | Solved | [View Writeup](./XSS/09-reflected-xss-attribute-encoded) |
| Lab 10 | Stored XSS into Anchor `href` Attribute with Double Quotes HTML-Encoded | Stored Cross-Site Scripting (Attribute Pseudo-Protocol) | Solved | [View Writeup](./XSS/10-stored-xss-href-encoded) |
| Lab 11 | Reflected XSS into a JavaScript String with Angle Brackets HTML-Encoded | Reflected Cross-Site Scripting (JavaScript String Context) | Solved | [View Writeup](./XSS/11-reflected-xss-js-string-encoded) |
