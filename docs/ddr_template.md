# Design & Decision Record (DDR)
**GreenField Technologies | IoT Systems Design**

**Team Members:**
1. ____________________
2. ____________________

---

## 1. System Overview

*   **System Type:** [ ] Component (Lab 1-2) | [ ] System (Lab 3-6) | [ ] Environment (Lab 7-8)
*   **Description:**

---

## 2. Lab Log & Stakeholder Summaries

### Lab 1: RF Characterization
*   **To Samuel (Architect):**
*   **To Edwin (Ops):**

### Lab 2: 6LoWPAN
*   **To Samuel:**

### Lab 3: Thread & CoAP
*   **To Daniela (Customer):**

### Lab 4: Real Sensors
*   **To Edwin:**

### Lab 5: Border Router
*   **To Daniela:**

### Lab 6: Security
*   **To Edward (Security):**

### Lab 7: Dashboard
*   **To Gustavo (Product):**

### Lab 8: Final Integration
*   **To All:**

---

## 3. Architecture Decision Records (ADRs)

**ADR-___: [Title]**
*   **Context:**
*   **Decision:**
*   **Rationale:**
*   **Status:** [ ] Proposed | [ ] Accepted | [ ] Deprecated

---

## 4. ISO/IEC 30141 Mapping

### Domain Mapping

| Component | ISO Domain | Justification |
|-----------|------------|---------------|
|           |            |               |

### Component Capabilities

| Capability Category | Subcategory | Component/Feature | Active/Latent | Lab Introduced |
|---------------------|-------------|-------------------|---------------|----------------|
|                     |             |                   |               |                |

---

## 5. First Principles Reflections

**Lab 1:**
1.
2.

**Lab 2:**
1.

...

---

## 6. Performance Baselines

| Metric | Target | Measured | Status |
|--------|--------|----------|--------|
| Lab 1: Node spacing your data supports (reference: range > 20 m) | PER < 1 % at that spacing | ___ m | [ ] Pass |
| Lab 2: Healing Time | < 120s | ___ s | [ ] Pass |
| Lab 3: CoAP Latency | < 200ms| ___ ms | [ ] Pass |
| Lab 3: Poll Latency (5 s period) | < 5s | ___ s | [ ] Pass |
| Lab 4: Time to see a lost sensor | ≤ 60s | ___ s | [ ] Pass |
| Lab 4: Read failures, radio busy | < 5% | ___ % | [ ] Pass |
| Lab 5: OTBR added latency | < 100ms | ___ ms | [ ] Pass |
| Lab 5: NAT64 RTT | < 200ms | ___ ms | [ ] Pass |
| Lab 6: DTLS Time | < 3s | ___ s | [ ] Pass |

---

## 7. Ethics & Sustainability Checklist

*   [ ] **Lab 1:** Verified interference doesn't disrupt neighbors.
*   [ ] **Lab 4:** Safe default when sensor data is missing (Safety).
*   [ ] **Lab 5:** System works locally without cloud (Sustainability).
*   [ ] **Lab 6:** Encryption enabled (Privacy).
*   [ ] **Lab 8:** End-of-Life plan considered.

---

## 8. Viewpoint Analysis

| Viewpoint | Labs Addressed | Key Concerns Documented |
|-----------|----------------|-------------------------|
| Foundational |            |                         |
| Business |               |                         |
| Usage |                  |                         |
| Functional |             |                         |
| Trustworthiness |        |                         |
| Construction |           |                         |

---

## 9. Trustworthiness Audit (Lab 4+)

| Characteristic | Addressed? | How | Gaps |
|----------------|------------|-----|------|
| Availability |            |     |      |
| Confidentiality |         |     |      |
| Integrity |               |     |      |
| Reliability |             |     |      |
| Resilience |              |     |      |
| Safety |                  |     |      |
| Compliance |              |     |      |

---

## 10. Construction Viewpoint - IoT System Pattern (Lab 8)

The same six rows as Table 12 in [Lab 8](../labs/lab8.md#isoiec-30141-mapping).
This is the only copy: the final project cites it.

| IoT system pattern (Table 12) | Your system |
|---|---|
| IoT components and devices | |
| Digital network | |
| Primary capabilities: observation, control | |
| Secondary capabilities: processing, transfer, storage | |
| Interfaces: network, human, application | |
| Supplemental: security, orchestration, management | |

## 11. Product record (project)

- **Product:** `<track and one-line description>` ([projects.md](projects.md))
- **AI use:** `<per lab and per gate: tool, and what it did>` — required; a DDR without it is returned

| ID | Requirement | Priority | Verified by | Status |
|---|---|---|---|---|
| REQ-001 | | | | Open |

| Part | Shop | Second source | Price (COP) |
|---|---|---|---|
| | | | |

Unit cost for 1 unit and for 100 units: ____ / ____ . Battery budget, measured
with the INA219 (average current, capacity, days): ____ .

**Agent-built part:** what the spec asked, how it was measured, where it met the
spec and where it did not.

**What it would take to ship:** one paragraph. What is missing between this
prototype and a product a client could sell (enclosure, certification, production
test, updates in the field).
