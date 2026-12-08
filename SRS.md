# Software Requirements Specification (SRS)
**Project:** Library Management System (LIB)  
**Version:** 1.0 (Baseline)  
**Status:** Approved Baseline  

---

## 1. Introduction
### 1.1 Purpose
This document specifies the functional and non-functional requirements for the Library Management System to streamline member registration, catalogue search, book circulation, and overdue fine management.

### 1.2 Scope
The system covers member account management, online catalogue browsing, borrowing/returning workflows, reservation queues, automated reminders, and administrative catalogue controls.

---

## 2. Functional Requirements

| ID | Epic | Requirement Statement | Priority | MoSCoW | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **REQ-001** | Account Management | The system shall allow a visitor to register as a member using name, member ID, and email. | Highest | Must | Approved |
| **REQ-002** | Account Management | The system shall authenticate registered members using member ID and password. | Highest | Must | Approved |
| **REQ-003** | Catalogue | The system shall allow users to search books by title, author, ISBN, or category. | Highest | Must | Approved |
| **REQ-004** | Circulation | The system shall allow an authenticated member to borrow up to 5 available books for 14 days. | Highest | Must | Approved |
| **REQ-005** | Circulation | The system shall allow a librarian to record the return of a borrowed book and update availability immediately. | Highest | Must | Approved |
| **REQ-006** | Circulation | The system shall allow a member to renew a borrowed book once for an additional 7 days if no reservation exists. | High | Should | Approved |
| **REQ-007** | Circulation | The system shall calculate and record an overdue fine of PKR 20 per day for books returned after the due date. | High | Should | Approved |
| **REQ-008** | Notifications | The system shall send an email reminder to the member 2 days before a borrowed book's due date. | Medium | Should | Approved |
| **REQ-009** | Circulation | The system shall allow a member to place a reservation on a currently borrowed book. | Medium | Should | Approved |
| **REQ-010** | Catalogue | The system shall allow an administrator to add, update, or remove book records in the catalogue. | Highest | Must | Approved |
| **REQ-012** | Future Releases | The system shall allow members to submit book purchase suggestions to the librarian. | Low | Could | Approved |
| **REQ-013** | Future Releases | The system shall provide a native iOS/Android mobile application for members. | Lowest | Won't | Deferred |

---

## 3. Non-Functional Requirements

| ID | Epic | Requirement Statement | Priority | MoSCoW | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **REQ-011** | Quality | The system shall return catalogue search results within 2 seconds under normal load (up to 200 concurrent users). | High | Should | Approved |

---

## 4. Revision History
| Version | Date | Description | Author |
| :--- | :--- | :--- | :--- |
| 1.0 | Initial Baseline | Initial approved requirements baseline (REQ-001 to REQ-012 approved; REQ-013 deferred). | Student |
