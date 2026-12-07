# UECS6013 Group 2 — GA #1 (Task 1) Final Speaking Script (English)

**English (Read-Aloud Script)** | [中文演讲手册](01_Final_Presentation_Script_ZH.md) | [Presentation Deck HTML](slides/index.html)

- **Course & Assessment**: UECS6013 Information Technology Project Management — Group Assignment #1 (Project Proposal + Team Charter)
- **Group & Project**: **Group 2 — Team PerClip** (*PerClip Document Management Team*) · **PerClip RAG Document Management System** (*Document Management System*) · Checked by **Dr. Nabil Hasan Saleh**
- **Slide Deck & PDF**: `presentation/slides/index.html` (press `P` for Presenter Mode) · `Task1-Group2-Presentation-PerClip.pdf` (10 slides, 16:9)
- **Hard Rules**: All **5 members** must speak · Total time **strictly under 10 minutes** (target **8.6 minutes**, ~1,200 spoken words at ~140 wpm) · **Reading clearly from script/Presenter Notes is completely fine**

---

## Speaker Time & Slide Allocation

| Order | Speaker | Role in Team Charter | Slides | Target Time | Spoken Words |
|---:|---|---|---|---:|---:|
| 1 | **Xingjian Tian** | Team Leader | Slide 1 – Slide 2 | 1.5 min | ~210 |
| 2 | **Li Chunze** | Requirements & Scope Lead | Slide 3 – Slide 4 | 1.8 min | ~255 |
| 3 | **Lin Zhihua** | Schedule & WBS Lead | Slide 5 – Slide 6 | 1.7 min | ~245 |
| 4 | **Tan Shirong** | Cost & Risk Lead | Slide 7 – Slide 8 | 1.6 min | ~225 |
| 5 | **Zhang Shuai** | Quality & Closure Lead | Slide 9 | 1.2 min | ~165 |
| 6 | **Xingjian Tian** | Team Leader (Closing) | Slide 10 | 0.8 min | ~105 |
| **Total** | **5 Members** | — | **10 Slides** | **8.6 min** | **~1,205** |

---

## Full Read-Aloud Script (Mapped Slide by Slide)

### Part 1 — Opening, Problem & Solution (**Xingjian Tian · Team Leader**)

#### [SLIDE 1 · `cover` · 0.5 min]
> *[Action: Stand/unmute calmly on Slide 1. Wait 1 second before speaking.]*

"Good morning Dr. Nabil and fellow classmates. We are Group 2, Team PerClip, and I am Xingjian Tian, the Team Leader. Together with my teammates Li Chunze, Lin Zhihua, Tan Shirong, and Zhang Shuai, we are presenting Group Assignment 1 for our selected Document Management System topic: **PerClip RAG Document Management System**. Our presentation has two parts: first, our Project Proposal covering value, stakeholders, and scope; second, our signed Team Charter governing roles, schedule, communication, and quality."

#### [SLIDE 2 · `problem-product` · 1.0 min]
> *[Action: Advance to Slide 2. Briefly gesture to the three mobile prototype screens on the top right.]*

"Let us begin with the operational problem we want to solve. In everyday work, staff save PDFs, web links, and short notes on their phones across scattered apps and folders, which wastes valuable time whenever they need to retrieve a document later.

Our proposed solution, PerClip, consolidates those mobile captures into a single self-hosted archive, backed by quick title search and source-cited Retrieval-Augmented Generation, or RAG, question answering grounded in Lewis et al. (2020) and seven peer-reviewed references.

On the slide, you can see our early Android interface screens for note capture, personal library browsing, and original source inspection. For this system, our target usability benchmark is for **at least four of five users** to locate a specified document unaided within **60 seconds**. I will now hand over to Li Chunze to explain our stakeholders and project scope."

---

### Part 2 — Real-World Stakeholders, Value & Scope (**Li Chunze · Requirements & Scope Lead**)

#### [SLIDE 3 · `stakeholders-value` · 0.9 min]
> *[Action: Advance to Slide 3 as Li Chunze begins.]*

"Thank you, Xingjian. Good morning everyone, I am Li Chunze, Requirements and Scope Lead.

In our Project Proposal, we identified **four real-world product stakeholders** strictly from the operational environment, excluding course participants: first, **End Users**, namely department staff and knowledge workers who need fast unaided mobile capture and retrieval; second, the **Development Team** responsible for building the Android app, archive, RAG pipeline, and handover package; third, **IT Operations** system administrators who manage hosting, access control, backups, and fallback checks; and fourth, the **Project Sponsor** representing department management.

Following the seventh edition of the PMBOK Guide (PMI, 2021), we will evaluate real value by timing PerClip against standard folder lookups on representative daily tasks. The sponsor reviews retrieval speeds alongside user feedback, onboarding effort, and ongoing support costs before authorizing broader rollout."

#### [SLIDE 4 · `scope-boundaries` · 0.9 min]
> *[Action: Advance to Slide 4.]*

"To keep the initial release realistic and verifiable within our schedule, we set strict scope boundaries shown on Slide 4.

On the left, **In Scope** covers four core deliverables: first, mobile document capture for PDFs, web links, and text notes into a self-hosted archive; second, title search and RAG question answering with direct links to cited source passages; third, user onboarding materials, access control, backup procedures, and full IT operations handover; and fourth, pre-launch verification with the system administrator that saving and title search remain operational even when RAG is offline.

On the right, **Out of Scope** intentionally defers four items: iOS client development, multi-tenant cloud hosting, enterprise-wide single sign-on integration, and automated migration of existing third-party archives. I will now hand over to Lin Zhihua to cover workflow design and team roles."

---

### Part 3 — Core Workflow & Team Role Matrix (**Lin Zhihua · Schedule & WBS Lead**)

#### [SLIDE 5 · `core-workflow` · 0.8 min]
> *[Action: Advance to Slide 5 as Lin Zhihua begins.]*

"Thank you, Chunze. I am Lin Zhihua, Schedule and WBS Lead. Slide 5 shows the three-step Appendix A core workflow from our Proposal.

First, **Capture and Archive**: the user captures a PDF, web link, or text note through the Android client into one self-hosted archive and receives an identifiable saved record. Second, **Search and Verify**: staff locate documents through title search or RAG question answering and jump directly to cited source passages to verify accuracy rather than trusting unverified summaries. Third, highlighted in blue, **Graceful Degradation**: before release, developers and the system administrator test the workflow under simulated RAG downtime to guarantee basic saving and title lookup never break."

#### [SLIDE 6 · `team-skills-roles` · 0.9 min]
> *[Action: Advance to Slide 6.]*

"Moving to Part 2, our Team Charter establishes clear accountability across all five members, shown on Slide 6.

Xingjian Tian serves as Team Leader governing integration, stakeholder alignment, and peer-reviewing the overall quality plan. Li Chunze leads requirements, scope, and the 60-second MOV benchmark, and peer-reviews charter alignment. I lead WBS, critical-path scheduling, and Python/FastAPI RAG pipeline coordination, while peer-reviewing requirements and scope. Tan Shirong leads cost estimation, ongoing support cost analysis, and the risk register, while peer-reviewing WBS and schedule. Finally, Zhang Shuai leads QA test cases, retrieval audits, fallback tests, and IT handover, while peer-reviewing budget and risks.

Our planned effort totals **90 person-hours**, balanced at **18 hours per member** across four phases, and all five members signed the charter on November 18 and 19. I will now hand over to Tan Shirong."

---

### Part 4 — Meetings, Hybrid Channels & Cost Baseline (**Tan Shirong · Cost & Risk Lead**)

#### [SLIDE 7 · `meeting-schedule` · 0.8 min]
> *[Action: Advance to Slide 7 as Tan Shirong begins.]*

"Thank you, Zhihua. I am Tan Shirong, Cost and Risk Lead. Slide 7 summarizes our standard five-stage governance cadence, with all sessions set at 20:00 Malaysia Time.

Our team governance follows five sequential steps: a **Project Kickoff** to align scope, roles, and channels; **Thursday Weekly Syncs** as needed to track progress and resolve blockers; **Gate Review 1** to freeze the Task 1 Proposal and Team Charter baseline; **Gate Review 2** to confirm Task 2 Project Charter readiness; and a full five-member **Rehearsal** and Q&A check ahead of presentation delivery.

To keep meetings concise, members share status updates 12 hours in advance, and every decision is logged with a named action owner and due date."

#### [SLIDE 8 · `locations-comms` · 0.8 min]
> *[Action: Advance to Slide 8.]*

"Slide 8 details our working environment and planned cost baseline.

For venues, we meet primarily online via **Google Meet**, use the **UTM Faculty of Computing Level 5 Meeting Room** for physical sessions, and share one workspace across **Google Docs** and **GitHub**. Day-to-day coordination runs in our **WeChat group**, while **GitHub Issues** track deliverables and peer reviews under a **24-hour routine SLA** and **same-day response** for urgent blockers.

On the resource side, our planned phase-by-phase budget estimate is **MYR 2,585** across 90 person-hours, paired with our ongoing IT support cost analysis and centralized risk register. I will now hand over to Zhang Shuai for team rules, quality verification, and references."

---

### Part 5 — Governance, Quality Verification & References (**Zhang Shuai · Quality & Closure Lead**)

#### [SLIDE 9 · `rules-ethics-quality` · 1.2 min]
> *[Action: Advance to Slide 9 as Zhang Shuai begins.]*

"Thank you, Shirong. I am Zhang Shuai, Quality and Closure Lead. Slide 9 presents the Team Rules in Section 8 of our charter, our quality checks, and our reference base.

First, our **Goals** commit us to delivering Task 1, Task 2, and our group presentations on schedule with full participation, keeping initial scope focused on retrieval speed, outage resilience, and IT handover. Second, our **Values** emphasize individual accountability and constructive peer review within 24 hours grounded in actual metrics and costs. Third, under **Ethics and Privacy**, we commit to honest capability reporting, strict APA seventh attribution, and keeping API keys, credentials, and private user documents strictly out of shared repositories. Fourth, **Operational Rules** enforce consensus change control, immediate delay notification with recovery plans, and documented leader escalation for unresolved conflicts.

Fifth, highlighted in blue, **Verification and Handover** requires comparative PerClip versus folder timing tests, pre-launch sysadmin checks when RAG is offline, and complete IT handover documentation. Finally, cell 6 lists our **seven peer-reviewed and PMBOK foundations**, including Lewis et al. (2020), PMI (2021), Gao et al. (2023), and recent RAG verification studies. I now hand back to Xingjian for our closing summary."

---

### Part 6 — Closing Summary & Q&A (**Xingjian Tian · Team Leader**)

#### [SLIDE 10 · `closing` · 0.8 min]
> *[Action: Advance to Slide 10 as Xingjian Tian resumes.]*

"Thank you, Shuai. To conclude on Slide 10, Team PerClip is built around three clear pillars.

First, **Measured Organizational Value**: targeting four of five staff finding documents in 60 seconds, evaluated alongside user feedback, onboarding effort, and ongoing IT support costs. Second, **Resilient Self-Hosted Scope**: uniting Android capture, cited RAG retrieval, strict scope exclusions, and sysadmin-verified offline fallback. Third, **Accountable Governance**: five signed members sharing 90 planned person-hours, a MYR 2,585 baseline, and transparent 24-hour peer review.

Thank you very much for your attention, Dr. Nabil and classmates. We are now happy to take your questions."

> *[Action: Stop cleanly. Keep Slide 10 displayed during Q&A.]*
