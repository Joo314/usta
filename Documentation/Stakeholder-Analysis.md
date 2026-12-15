# Usta (أسطى) — Stakeholder Analysis

Version 1.0 · 15 December 2026

This document lists everyone who uses, builds, supports or evaluates Usta, what each one needs, and how the platform answers that need. It is based on the [SRS](../SRS/Usta-SRS-MVP.md). The influence and interest levels are the team's own assessment, not the result of interviews or a survey.

## 1. Stakeholder register

| ID | Stakeholder | Type | Role in the project | Influence | Interest |
| --- | --- | --- | --- | --- | --- |
| SH-01 | Customer | Primary, external | Searches for a technician, sends requests, pays and rates | High | High |
| SH-02 | Technician | Primary, external | Offers the service and pays a 10% commission on each payment | High | High |
| SH-03 | Admin | Primary, internal | Reviews technicians, answers complaints and supervises the platform | High | High |
| SH-04 | Project team | Internal | Analyses, designs, builds, tests and presents Usta | High | High |
| SH-05 | DEPI instructors and reviewers | External | Set the requirements and deadlines, and evaluate the project | High | Medium |
| SH-06 | Service providers (Stripe, Google, Gmail, MonsterASP.NET) | External | Payment, sign-in, email and hosting | Medium | Low |

## 2. Needs and how Usta answers them

| Stakeholder | Needs | Concerns | How Usta answers |
| --- | --- | --- | --- |
| Customer | A trusted technician nearby who is available now; a clear price and appointment | Letting a stranger into his home; no record when something goes wrong | Admin review with a national ID before a technician appears; nearest first with live availability; appointment and estimated price confirmed in the chat; ratings and complaints |
| Technician | Requests from nearby customers; a place to show his services, prices and work | Cancelled requests; getting paid; privacy of his documents | Profile with services, prices, photos and working hours; bell and email notifications; wallet with every movement; documents open only to him and the Admins; no fee to join, only 10% on a payment |
| Admin | Control over who appears and what happens on the platform | Fake accounts; commission lost on cash jobs; decisions nobody can trace | Approve, reject, suspend and reactivate; cash amount review; negative wallet blocks new requests; mandatory two-factor sign-in; read-only decisions log |
| Project team | A clear scope that fits 3 weeks | Changing requirements; parts that do not fit together | SRS with numbered requirements and an out-of-scope list; N-Tier layers; backlog on Jira and Trello; tests run on every push |
| DEPI instructors and reviewers | A complete project delivered on time, easy to review and run | Missing files; a demo that does not work | Public repository with source code, database, documentation and presentation; live site; demo of the three roles end to end |
| Service providers | Correct and secure use of their service | Leaked keys; misuse | Keys kept outside the repository; card data is entered only on Stripe's page; payments saved only from Stripe's signed webhook |

## 3. Influence / interest matrix

| | Lower interest | High interest |
| --- | --- | --- |
| **High influence** | **Keep satisfied:** DEPI instructors and reviewers | **Manage closely:** Customer, Technician, Admin, Project team |
| **Lower influence** | **Monitor:** Service providers | **Keep informed:** none in the MVP |

## 4. Communication

| Stakeholder | Channel | When |
| --- | --- | --- |
| Customer and Technician | In-app chat, bell notifications, email | On every important step of a request |
| Customer and Technician with the Admin | Complaints, account status page | When a problem or a review decision happens |
| Admin | Dashboard, notifications, decisions log | When a review, a complaint or a low cash amount is waiting |
| Project team | Jira, Trello, GitHub | During the project |
| DEPI instructors and reviewers | GitHub repository, presentation, demo | At submission and discussion |

## 5. Conflicting interests and the decision taken

| Conflict | Decision in Usta |
| --- | --- |
| The customer wants the technician's phone number; the platform needs the job to stay inside it | No phone number is shown; contact details are refused in the chat and reported to the Admins (BR-17) |
| The technician wants to appear at once; the customer wants safety | A new technician stays Pending until an Admin approves him (BR-03, BR-04) |
| The technician prefers cash; the platform needs its commission | Cash is allowed; the 10% is recorded on his wallet and a negative balance blocks new requests (BR-18, BR-19) |
| Either side may need to cancel; the other side needs commitment | Both can cancel an open request; a technician's cancellations after Pending and his missed appointments show on his profile (BR-12, BR-13) |
