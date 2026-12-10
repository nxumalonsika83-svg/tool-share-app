## ToolShare Business Case

### 1. Problem Statement

Neighbours frequently own tools—such as drills, ladders, and garden or lawn equipment—that they use only a few times a year, while other neighbours buy duplicate tools for occasional or one-off projects.

### 2. Target Audience ("Who Has This Problem")

Residents on a residential street who need a specific tool for a weekend or occasional project and want to borrow from a neighbour rather than buy a tool for infrequent use.

### 3. Why Now ("Motivation")

Informal neighbourhood sharing over community chat groups (such as WhatsApp) leads to lost messages and unclear availability; a dedicated shared catalogue with clear request and availability statuses solves this cleanly.

### 4. Value Proposition & Solution Overview

ToolShare is a web application (built with Django and deployed on PythonAnywhere) that lets neighbours create accounts, list tools with descriptions, categories, and photos, search or filter available tools, request to borrow items, and let tool owners approve, decline, and mark returned tools while coordinating pick-up using existing contact details (such as email).

### 5. Scope & Boundaries

* **Core v1 scope:** User registration, login, and logout; browsing and searching tools by name or category; listing tools with photos; requesting available tools; owner approval, decline, and return workflows; and automated tests.
* **Deliberately out of scope (v1):** In-app messaging, payments or deposits, ratings or reviews, and native mobile apps.
* **Stretch goal:** Email notification to the borrower when a request is approved.

### 6. Success Metrics ("What Success Looks Like")

* **Primary speed metric:** A neighbour can list a tool and another neighbour can find and request it in under two minutes.
* **Operational & quality metrics:** All core user stories and permission/availability rules (such as preventing self-requests, duplicate pending requests, requests on borrowed tools, or unauthorized approvals) work end-to-end and pass automated tests, with the live site running reliably on PythonAnywhere.
