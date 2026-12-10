# Lab 1: SQL Injection Vulnerability in WHERE Clause Allowing Retrieval of Hidden Data

**PortSwigger Web Security Academy | Tier: Apprentice | SQL Injection (In-band SQLi)**

| Field | Details |
| :--- | :--- |
| **Vulnerability Class:** | SQL Injection (In-band SQLi) [CWE-89: Improper Neutralization of Special Elements used in an SQL Command] |
| **Assigned Severity:** | High (Tier: Apprentice) |
| **Lab Target URL:** | https://0a1b00ea0374989803bd5cf00ee00f7.web-security-academy.net |
| **Target Parameter / Sink:** | category (HTTP GET Parameter) |

## 1. Vulnerability Overview & Root Cause Analysis

This lab contains a SQL injection vulnerability in the product category filter. When the user selects a category, the web application executes a dynamic SQL query against the database without parameterization or sanitization. Specifically, the backend query is formulated as: SELECT * FROM products WHERE category = 'Gifts' AND released = 1. Because the category parameter is directly interpolated into the query string, arbitrary SQL commands can be injected to alter the logic of the WHERE clause and bypass the 'released = 1' constraint, thereby displaying unreleased inventory.

## 2. Proof of Concept & Exploitation Mechanics

By injecting the input sequence ' OR 1=1--, the application's SQL query becomes: SELECT * FROM products WHERE category = 'Accessories' OR 1=1-- AND released = 1. In standard SQL syntax, the single quote closes the string literal, the logical operator OR evaluates the condition 1=1 (which is unconditionally true for every row in the products table), and the double dash (--) designates the remainder of the query as a comment. As a result, the database engine ignores the subsequent 'AND released = 1' condition, returning every product in the database regardless of its release state or category.

> **Observed Execution Result & Verification Status:**
> Upon submitting the crafted payload in the category parameter (/filter?category=Accessories'+OR+1=1--), the web application returned all hidden and unreleased catalog items. The Web Security Academy platform immediately confirmed successful lab completion with the banner: 'Congratulations, you solved the lab!'.

## 3. Step-by-Step Proof of Concept Walkthrough & Evidence

### Step 1: Locating the Lab in Web Security Academy Catalog

![Screenshot 1](./images/step-1.png)

> **Figure Analysis:** Navigating to the PortSwigger Web Security Academy dashboard under the 'All labs' section. The target lab, 'SQL injection vulnerability in WHERE clause allowing retrieval of hidden data' (Apprentice level), is identified under the SQL Injection topic.

### Step 2: Reviewing Lab Briefing and Query Architecture

![Screenshot 2](./images/step-2.png)

> **Figure Analysis:** Accessing the lab briefing page at /web-security/sql-injection/lab-retrieve-hidden-data. The briefing details the vulnerable query format: SELECT * FROM products WHERE category = 'Gifts' AND released = 1. The objective is to retrieve unreleased products. Clicking the 'ACCESS THE LAB' button launches the dedicated sandbox instance.

### Step 3: Launching the Application & Selecting Category Filter

![Screenshot 3](./images/step-3.png)

> **Figure Analysis:** The application loads the 'WE LIKE TO SHOP' store interface at https://0a1b00ea0374989803bd5cf00ee00f7.web-security-academy.net. Selecting the 'Accessories' category filter triggers an HTTP GET request to filter catalog items.

### Step 4: Inspecting the Target GET Request Parameter

![Screenshot 4](./images/step-4.png)

> **Figure Analysis:** Observing the URL structure in the browser address bar: /filter?category=Accessories. The parameter 'category' is identified as the entry point directly concatenated into the server-side SQL query.

### Step 5: Injecting SQL PoC String and Verifying Solution

![Screenshot 5](./images/step-5.png)

> **Figure Analysis:** Injecting the payload into the category parameter. The query returns all hidden and unreleased products from the catalog. The Web Security Academy notification banner confirms: 'Congratulations, you solved the lab!'.

## 4. Defensive Remediation & Secure Coding Guidelines

1. Parameterized Queries (Prepared Statements): Ensure that all database interactions utilize prepared statements with parameterized inputs. Parameterization guarantees that user-supplied input is always handled strictly as data, never as executable SQL instructions.

2. Object-Relational Mapping (ORM): Employ secure ORM frameworks (such as Hibernate, Entity Framework, or SQLAlchemy) that inherently use parameterized queries by default.

3. Principle of Least Privilege: Restrict the permissions of the database user account used by the web application so that it only possesses access to required tables and actions, preventing broad table exfiltration.

**Reference Remediation Code Implementation:**

```java
// Secure Implementation using Java JDBC Prepared Statement
String query = "SELECT * FROM products WHERE category = ? AND released = 1";
PreparedStatement pstmt = connection.prepareStatement(query);
pstmt.setString(1, userCategory);
ResultSet results = pstmt.executeQuery();
```

---

> Original Document: [Lab_01_SQLi_WHERE_Clause_Hidden_Data.docx](./Lab_01_SQLi_WHERE_Clause_Hidden_Data.docx)
