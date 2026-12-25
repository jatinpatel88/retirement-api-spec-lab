# retirement-api-spec-lab
Goal: Write unambiguous REST API contracts for Java/Spring Boot developers and validate responses in Postman.

Business Scope:\
👤 Who It’s For: Logged-in retirement plan participants (401(k) and 403(b) holders) can view, add, and update their primary and contingent beneficiaries online—no call to customer support needed.

✅ Validation Rules: Total allocations must add up to exactly 100% for primary beneficiaries (and 100% separately for contingent ones). The system also checks required fields and blocks updates if spousal consent is required under plan rules.

📋 Audit & Compliance: Every update attempt (successful or failed) is saved in a permanent audit log with the participantId, timestamp, before/after data, and request metadata to support ERISA/SOX compliance and recordkeeping.

🛠️ What’s Included: This project covers the REST API contract, field-level data mappings, standardized error handling, and automated Postman tests for a React front end and Java/Spring Boot backend.

<img width="2442" height="1459" alt="image" src="https://github.com/user-attachments/assets/1dc80857-7733-455d-b626-d840f3698beb" />
