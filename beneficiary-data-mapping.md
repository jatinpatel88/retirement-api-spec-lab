# Source-to-Target Data Mapping Matrix

**API:** Participant Beneficiary Management API (`v1.0.0`)  
**Endpoints Covered:** `GET` & `PUT /v1/participants/{participantId}/beneficiaries`  
**Backend Stack:** Java / Spring Boot (DTOs → JPA Entity → Relational DB)  
**Frontend Stack:** React SPA  

---

## 1. Request / Input & Core Record Mapping (`PUT` / `GET`)

| UI Field Label | API JSON Path | Data Type & Format | Validation / Business Rule | Java DTO / DB Column | Null Handling |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Participant ID** *(URL Context)* | `path.participantId` | `string` (`^PT-\d{6,10}$`) | Required. Must match authenticated JWT `sub`/claim (`403` if mismatch) and exist as active participant (`404` if not found). | `participantId` / `PARTICIPANTS.participant_id` (`VARCHAR(12)`) | **Not Null** (Reject `400`/`404`) |
| **Request Trace ID** *(System Header)* | `header.X-Correlation-Id` | `string` (`uuid`) | Optional. Passed from API Gateway or React SPA for end-to-end logging and audit traceability. | `correlationId` / `AUDIT_LOG.correlation_id` (`UUID`) | Auto-generate UUID if null/omitted |
| **Spousal Consent Checkbox** | `$.spousalConsentSigned` | `boolean` | Required to be `true` if participant is married **and** `SPOUSE` primary allocation total `< 100%` (`400: SPOUSAL_CONSENT_REQUIRED`). | `spousalConsentSigned` / `BENEFICIARY_CHANGE_AUDIT.spousal_consent_flag` (`BOOLEAN`) | Default to `false` if omitted |
| **Beneficiary List** *(Repeater)* | `$.beneficiaries[]` | `array<object>` | Required. `minItems: 1`, `maxItems: 20`. Must contain at least one `PRIMARY` tier beneficiary totaling `100%`. | `List<BeneficiaryInputDto>` / *1-to-Many Join* | **Not Null** (Reject `400`) |
| **Beneficiary ID** *(Read-only / `GET`)* | `$.beneficiaries[].beneficiaryId` | `string` (`uuid`) | System-generated on insert. Returned in `GET` and `PUT` `200 OK` responses; excluded from `PUT` request payload. | `beneficiaryId` / `BENEFICIARIES.beneficiary_id` (`UUID`, PK) | **Not Null** in DB/Response |
| **Beneficiary Tier** *(Radio/Dropdown)* | `$.beneficiaries[].type` | `string` (Enum: `PRIMARY`, `CONTINGENT`) | Required. Sum of `allocationPercentage` for all `PRIMARY` rows must equal `100`. If any `CONTINGENT` rows exist, their sum must also equal `100`. | `BeneficiaryType type` / `BENEFICIARIES.tier_type` (`VARCHAR(12)`) | **Not Null** (Reject `400`) |
| **First Name** | `$.beneficiaries[].firstName` | `string` (`min: 1`, `max: 50`) | Required. Trim leading/trailing whitespace before persistence; reject blank strings. | `firstName` / `BENEFICIARIES.first_name` (`VARCHAR(50)`) | **Not Null** (Reject `400`) |
| **Last Name** | `$.beneficiaries[].lastName` | `string` (`min: 1`, `max: 50`) | Required. Trim leading/trailing whitespace before persistence; reject blank strings. | `lastName` / `BENEFICIARIES.last_name` (`VARCHAR(50)`) | **Not Null** (Reject `400`) |
| **Relationship** *(Dropdown)* | `$.beneficiaries[].relationship` | `string` (Enum: `SPOUSE`, `CHILD`, `PARENT`, `SIBLING`, `TRUST`, `ESTATE`, `OTHER`) | Required. Triggers spousal consent validation check when participant marital status = `MARRIED`. | `RelationshipType relationship` / `BENEFICIARIES.relationship_code` (`VARCHAR(15)`) | **Not Null** (Reject `400`) |
| **Date of Birth** *(Date Picker)* | `$.beneficiaries[].dateOfBirth` | `string` (`YYYY-MM-DD`, ISO-8601) | Required. Must be a valid past calendar date (no future dates allowed). | `LocalDate dateOfBirth` / `BENEFICIARIES.date_of_birth` (`DATE`) | **Not Null** (Reject `400`) |
| **Allocation Percentage** *(Numeric Input)* | `$.beneficiaries[].allocationPercentage` | `integer` (`1` to `100`) | Required. Whole integers only (`1–100`). Tier totals (`PRIMARY` and `CONTINGENT` separately) must equal exactly `100` (`400: INVALID_ALLOCATION_SUM`). | `Integer allocationPercentage` / `BENEFICIARIES.allocation_pct` (`SMALLINT`) | **Not Null** (Reject `400`) |
| **SSN (Last 4 Digits)** *(Optional Input)* | `$.beneficiaries[].ssnLast4` | `string` (`^\d{4}$`) | Optional. Numeric digits only. Masked in UI logs and compliance audit views (`***-**-XXXX`). | `ssnLast4` / `BENEFICIARIES.ssn_last_4` (`CHAR(4)`) | **Nullable** (Store as `NULL`; do not store `""`) |

---

## 2. Response / System Metadata Mapping (`GET` / `PUT` `200 OK`)

| UI Field Label | API JSON Path | Data Type & Format | Validation / Business Rule | Java DTO / DB Column | Null Handling |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Last Updated Timestamp** | `$.lastUpdatedAt` | `string` (`date-time`, UTC ISO-8601) | Read-only system timestamp updated on every committed `PUT`. Formatted to user's local timezone in React UI. | `Instant lastUpdatedAt` / `BENEFICIARIES.updated_at_utc` (`TIMESTAMPTZ`) | **Not Null** (Set via `@UpdateTimestamp`) |

---

## 3. Standardized Error Response Mapping (`400` / `401` / `403` / `404` / `500`)

| UI Field Label | API JSON Path | Data Type & Format | Validation / Business Rule | Java DTO / DB Column | Null Handling |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Error Code** | `$.errorCode` | `string` (UPPER_SNAKE_CASE) | Machine-readable code mapped to React inline/banner messages (e.g., `INVALID_ALLOCATION_SUM`). | `errorCode` / `API_ERROR_LOG.error_code` (`VARCHAR(40)`) | **Not Null** |
| **User-Facing Error Message** | `$.message` | `string` | Human-readable summary displayed in the React alert banner. Never expose stack traces or internal SQL details. | `message` / `API_ERROR_LOG.error_message` (`VARCHAR(255)`) | **Not Null** |
| **Correlation ID** | `$.correlationId` | `string` (`uuid`) | Echoes `X-Correlation-Id` header so support/ops can locate the exact failure in server logs. | `correlationId` / `API_ERROR_LOG.correlation_id` (`UUID`) | **Not Null** |
| **Error Timestamp** | `$.timestamp` | `string` (`date-time`, UTC) | Server UTC time when error was generated. | `Instant timestamp` / `API_ERROR_LOG.created_at_utc` (`TIMESTAMPTZ`) | **Not Null** |
| **Field-Level Error Details** | `$.details[].field` / `issue` | `array<object>` | Populated on `400 Bad Request` validation failures to highlight specific React form fields. | `List<ErrorDetailDto>` / *Not persisted individually* | Optional / Empty array `[]` on `401`/`403`/`500` |
