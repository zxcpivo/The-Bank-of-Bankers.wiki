![alt](url)# Team Design Document

**Course:** CSSD1161 — Communication & Teamwork in Software Development  
**Team:** Bank of Bankers  
**Repo:** [The Bank of Bankers](https://github.com/zxcpivo/The-Bank-of-Bankers)  
**Term:** Fall 2025  
**Version:** 0.4  
**Last Updated:** 2025-10-22  

---

## 0) Revision History

| Version | Date | Author | Summary of Changes |
|----------|------|---------|--------------------|
| 0.1 | 2025-08-31 | _Name_ | Initial draft |
| 0.2 | 2025-09-28 | Arshia A, Arshia F, Daniel, Gleb | Completed the project overview, requirements, and acceptance criteria |
| 0.3 | 2025-10-12 | Arshia A, Arshia F, Daniel, Gleb | Added accessibility & inclusion features, risks & mitigations, and milestone due dates |
| 0.4 | 2025-10-22 | Arshia A, Arshia F, Daniel, Gleb | Added user interface–related features |

---

## 1) Project Overview

### 1.1 Problem Statement
Busy professionals often struggle to complete money transfers quickly due to cluttered banking interfaces, lengthy security steps, and slow payee setup.  
**Bank of Bankers** addresses this by offering a simplified transfer experience focused on speed and clarity.  
The prototype allows users to log in, view their top three payees immediately, confirm transfers with a four-digit PIN, and receive instant confirmation feedback.

### 1.2 Users & Context
**Primary users:** Busy adults who frequently transfer funds (e.g., 40-year-old businessman “David”)  

**User needs:**
1. Send money in < 1 minute  
2. See top 3 frequent payees instantly  
3. Receive clear confirmation of transactions  

**Context & constraints:**
- Desktop/laptop (Windows)  
- Limited break times  
- Low battery and data saver modes  
- Minimal storage environment  

### 1.3 Value Proposition
Our project improves e-transfer efficiency by removing non-essential steps.  
Unlike traditional banking apps, **Bank of Bankers** provides a focused, text-based menu with immediate access to top payees and a simple PIN security check.  
This reduces cognitive load, enhances speed, and builds trust through clear feedback.

### 1.4 Goals & Non-Goals
**Goals (in-scope):**
- Display top 3 payees on dashboard  
- Alphabetical payee list  
- 4-digit PIN security  
- Transfer confirmation message  

**Non-Goals (out-of-scope):**
- Full mobile app  
- Admin panel  
- Transaction analytics  
- Real financial integration  

---

## 2) Requirements

### 2.1 User Stories (MoSCoW)

| ID | As a… | I want… | So that… | Priority |
|----|--------|----------|-----------|-----------|
| US1 | Busy user | To see my top 3 frequent payees | I can transfer money quickly | M |
| US2 | User | To view all payees alphabetically | I can find anyone easily | M |
| US3 | Frequent sender | To see a confirmation message | I know the transfer succeeded | M |
| US4 | User | To use a 4-digit PIN for security | I can transfer safely and fast | S |
| US5 | User | To see my account balance while transferring | I avoid sending over my limit | C |
| US6 | User | To have saved payees auto-listed | I don’t waste time re-adding them | C |

### 2.2 Acceptance Criteria (Given/When/Then)
**US1**:  
_Given_ I log in, _when_ I open the transfer page, _then_ my top three payees appear at the top.  

**US2**:  
_Given_ I select “View All Payees,” _when_ the list loads, _then_ names appear alphabetically.  

**US3**:  
_Given_ I confirm a transfer, _when_ it completes, _then_ I see a message with amount, recipient, and time.  

**US4**:  
_Given_ I start a transfer, _when_ I reach the security step, _then_ I enter a 4-digit PIN to proceed.  

**US5**:  
_Given_ I am in the transfer screen, _when_ I select an account, _then_ its balance displays clearly.

### 2.3 Assumptions & Constraints
- Team skills: Python and Figma  
- Prototype runs locally (no real bank API)  
- Desktop focus  
- No real encryption or data storage  

---

## 3) Figma Design

### 3.1 Figma Link
[View Figma Prototype](https://www.figma.com/design/XzcYusCTFrGfKlpV0BgeC1/Bankers----?node-id=108-133&t=Ck4VZKli1RkBZWvm-1)

<img width="822" height="613" alt="Screenshot 2025-10-22 205301" src="https://github.com/user-attachments/assets/9f47e254-f650-4e85-9563-a23e47c18e47" />

<img width="851" height="641" alt="Screenshot 2025-10-22 205328" src="https://github.com/user-attachments/assets/8e138d48-e120-43c9-9e98-a072a0dcf95e" />

<img width="634" height="571" alt="Screenshot 2025-10-22 205422" src="https://github.com/user-attachments/assets/11ec230f-61d2-4bd6-af0b-ff2a5a9fe83b" />

<img width="629" height="580" alt="Screenshot 2025-10-22 205449" src="https://github.com/user-attachments/assets/90d85d1a-b293-4aa1-af14-20221246e774" />


### 3.2 Screen Inventory

| Screen ID | Name | Purpose | Status |
|------------|-------|----------|--------|
| S1 | Login Screen | User enters credentials and PIN | Draft |
| S2 | Transfer Dashboard | Shows top 3 frequent payees | Draft |
| S3 | Payee List Screen | Displays all payees alphabetically | Draft |
| S4 | Transfer Confirmation | Displays success/error message | Draft |

### 3.3 User Flows
**Flow 1:** Login → Dashboard → Select Payee → Enter PIN → Confirm Transfer  
Success: Transfer completed under 60 seconds with clear confirmation.  

**Flow 2:** View All Payees → Select Recipient → Confirm  
Success: User locates payee without excessive scrolling.

### 3.4 Accessibility in Design
- High color contrast for all text and elements  
- Logical focus order  
- Clear labels and error messages  

---

## 4) Information Architecture & Data

### 4.1 Sitemap / Navigation

<img width="667" height="556" alt="image" src="https://github.com/user-attachments/assets/ec105fdf-b4f7-44a6-8ba5-bb477e9cc86a" />

### 4.2 Content / Data Model

| Entity | Key Fields | Notes |
|---------|-------------|--------|
| User | UserID, Name, PIN, Password | Stores credentials and frequent payees |
| Account | AccountNumber, AccountType, Balance | Displays balance and transfer source |
| Payee | PayeeID, Name, AccountNumber, IsFrequent | Appears in dashboard and list |
| Transaction | TransactionID, Sender, Recipient, Amount, Timestamp, Status | Used for confirmation and mock data |

---

## 5) UI Specifications

### 5.1 Layouts per Screen
- **Login:** Centered form (400 px), 2 fields + PIN pad, button bottom-aligned  
- **Dashboard:** Banner with user + balance, horizontal top 3 payee cards, transfer CTA below  
- **Payee List:** Alphabetical list (15 visible rows)  
- **Confirmation:** Modal (300×200 px) with success/error icons  
- **Breakpoint:** >768 px desktop  

### 5.2 Style Guide
- **Colors:**  
  - Primary: `#1E88E5`  
  - Success: `#43A047`  
  - Error: `#E53935`  
  - Text: `#212121`  
- **Typography:**  
  - Heading: Montserrat Bold 20px  
  - Body: Roboto Regular 14px  
- **Icons:** Material Design Icons  
- **Components:** Buttons, text inputs, modals, tooltips (with hover/focus states)

---

## 6) Interaction Design
- **Empty state:** “Add your first payee to get started” + Add button  
- **Success:** Modal with amount + recipient + timestamp  
- **Error:** Inline message with retry button  
- **Keyboard:** Enter = Submit, Esc = Cancel  
- **Microcopy:** Short phrases (“Transfer sent”, “Invalid PIN”)

---

## 7) System Overview (Lightweight)

**Architecture:** Simulated client–server model in Python.  

**Frontend:** CLI interface (future UI in Figma).  
**Backend:** Python modules for authentication, payees, transactions.  
**Storage:** Local JSON files (no real DB).  
**External Services:** None.  

| Service | Purpose |
|----------|----------|
| JSON mock data | Store users, payees, transactions |
| GitHub repo | Version control |

---

## 8) GitHub Workflow

**Repository:** [https://github.com/zxcpivo/The-Bank-of-Bankers](https://github.com/zxcpivo/The-Bank-of-Bankers)  
**Branching:** `feature/*` branches merged via PR  
**Issues:** Each “Must” story = one issue  
**PR Checklist:**  
- Descriptive title  
- Linked issue  
- Reviewed by teammate  
- Passes tests  
**Wiki:** Stores weekly updates & design document  

---

## 9) Testing Plan

### Usability Tests
| Task | Goal |
|------|------|
| Log in & view top 3 payees | Complete under 1 minute |
| Add & find payee alphabetically | Verify saved |
| Send transfer & confirm success | Observe clarity |

### Functional Tests
- US1: Top 3 payees display correctly  
- US2: Alphabetical sorting works  
- US3: Confirmation shows correct details  
- US4: PIN verification required  

Each test must pass without errors.

---

## 10) Accessibility & Inclusion
- High-contrast text  
- Clear, simple language for errors  
- Neutral phrasing (no bias or gendered text)

---

## 11) Risks & Mitigations

| Risk | Impact | Likelihood | Mitigation |
|------|---------|-------------|-------------|
| Limited UI time | High | High | Use Figma wireframes with placeholders |
| Team coordination delays | Medium | Medium | Weekly meetings on Teams |
| GitHub version conflicts | Medium | Medium | Review before push |
| Unclear responsibilities | Medium | Low | Follow Lab 1 role assignments |

---

## 12) Milestones & Schedule

| Milestone | Date | Deliverable |
|------------|------|-------------|
| MVP Build | Oct 30 | Top 3 payees, alphabetical list, PIN |
| Usability Testing | Nov 7 | Peer feedback |
| Demo & Submission | Nov 27 | Final report |

---