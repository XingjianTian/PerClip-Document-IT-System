# UECS6013 Group 2 — GA #1 Final Speaking Script (30s Demo Video Edition)

**English (Read-Aloud Script)** | [中文演讲手册](01_Final_Presentation_Script_ZH.md) | [Presentation Deck HTML](slides/index.html)

- **Course & Assessment**: UECS6013 Information Technology Project Management — Group Assignment #1 (Project Proposal + Team Charter)
- **Group & Project**: **Group 2 — Team PerClip** (*PerClip Document Management Team*) · **PerClip RAG Document Management System** (*Document Management System*) · Checked by **Dr. Nabil Hasan Saleh**
- **Deck & Video Slot**: `presentation/slides/index.html` (interactive `P` Presenter Mode + `C` Chapter Cards + Slide 2 auto-detects `media/perclip-demo.mp4` via `[V]`) · `Task1-Group2-Presentation-PerClip.pdf` (10 slides, 16:9)
- **Timing Budget (Strict ≤ 10 min)**: ~1,120 spoken words (~8.0 min @ ~140 wpm) + ~30s live Slide 2 UI demo = **~8.5 minutes total**

---

## Speaker Time & Slide Allocation

| Order | Speaker | Role in Team Charter | Slides | Timing Breakdown | Target Words |
|---:|---|---|---|---|---:|
| 1 | **Xingjian Tian** | Team Leader | Slide 1 – Slide 2 | ~1.3 min speech + **30s video** (~1.8m) | ~175 |
| 2 | **Li Chunze** | Requirements & Scope Lead | Slide 3 – Slide 4 | ~1.7 min | ~235 |
| 3 | **Lin Zhihua** | Schedule & WBS Lead | Slide 5 – Slide 6 | ~1.6 min | ~225 |
| 4 | **Tan Shirong** | Cost & Risk Lead | Slide 7 – Slide 8 | ~1.5 min | ~205 |
| 5 | **Zhang Shuai** | Quality & Closure Lead | Slide 9 | ~1.1 min | ~155 |
| 6 | **Xingjian Tian** | Team Leader (Closing) | Slide 10 | ~0.7 min | ~95 |
| **Total** | **5 Members** | — | **10 Slides** | **~8.5 min (incl. 30s demo)** | **~1,090** |

---

## Full Read-Aloud Script (Mapped Slide by Slide)

### Part 1 — Opening, Problem & 30s Product Demo (**Xingjian Tian · Team Leader**)

#### [SLIDE 1 · `cover` · ~0.4 min]
> *[Action: Open cleanly on Slide 1. Wait 1 second before speaking.]*

"Good morning Dr. Nabil and fellow classmates. We are Group 2, Team PerClip, and I am Xingjian Tian, the Team Leader. Together with Li Chunze, Lin Zhihua, Tan Shirong, and Zhang Shuai, we are presenting our Document Management System proposal and Team Charter: **PerClip RAG Document Management System**. Let us start directly with the workflow problem and a quick prototype walkthrough."

#### [SLIDE 2 · `problem-product` · ~0.9 min speech + ~30s live UI demo video]
> *[Action: Advance to Slide 2. `media/perclip-demo.mp4` auto-plays on the right side (press `V` if you want theater full screen, `V` again to return). Read smoothly alongside the ~30s demo without rushing!]*

"In daily work, staff save PDFs, web links, and field notes across scattered mobile apps and folders, wasting valuable time whenever they need to locate an item again.

As shown in this short interactive UI concept video, PerClip is proposed to solve that gap in one clear flow: users capture notes, links, or files cleanly from mobile into a single self-hosted archive; browse or filter them by title and topic in one personal library; and query documents using Retrieval-Augmented Generation grounded in Lewis et al. (2020), where every answer links directly back to the original cited source passage for verification.

To measure real organizational value rather than interface polish alone, our target benchmark is for **at least four of five users** to locate a specified document unaided within **60 seconds**, supported by seven academic and PMBOK references. I will now hand over to Li Chunze for stakeholders and project scope."

---

### Part 2 — Real-World Stakeholders, Value & Scope (**Li Chunze · Requirements & Scope Lead**)

#### [SLIDE 3 · `stakeholders-value` · ~0.85 min]
> *[Action: Advance to Slide 3 as Li Chunze begins.]*

"Thank you, Xingjian. I am Li Chunze, Requirements and Scope Lead. Building on the PerClip workflow Xingjian just demonstrated, our Proposal identifies **four real-world product stakeholders** strictly within the operational environment: first, **End Users**, department staff and knowledge workers needing fast unaided retrieval; second, the **Development Team** delivering the Android client, archive, RAG indexing, and handover materials; third, **IT Operations** system administrators managing hosting, access control, backups, and outage readiness; and fourth, the **Project Sponsor** representing department management.

Following the seventh edition of the PMBOK Guide (PMI, 2021), we plan to compare PerClip against standard folder lookups on representative tasks, while the sponsor weighs speed alongside feedback, onboarding effort, and ongoing support costs."

#### [SLIDE 4 · `scope-boundaries` · ~0.85 min]
> *[Action: Advance to Slide 4.]*

"Slide 4 shows the strict scope boundaries protecting our initial pilot release.

Under **In Scope**, we commit to four deliverables: mobile capture of PDFs, links, and notes into a self-hosted archive; title search and RAG QA linking directly to source passages; onboarding guides, access control, backup setup, and IT handover; and pre-launch sysadmin checks proving capture and title lookup keep working if RAG is unavailable.

Under **Out of Scope**, we explicitly defer four expansions: iOS client development, multi-tenant cloud hosting, enterprise single sign-on, and automated legacy migration—keeping focus tight within our 90-hour baseline. I now hand over to Lin Zhihua."

---

### Part 3 — Core Pipeline & Team Role Matrix (**Lin Zhihua · Schedule & WBS Lead**)

#### [SLIDE 5 · `core-workflow` · ~0.8 min]
> *[Action: Advance to Slide 5 as Lin Zhihua begins.]*

"Thank you, Chunze. I am Lin Zhihua, Schedule and WBS Lead. Translating the prototype walkthrough into engineering structure, Slide 5 shows our Appendix A three-stage pipeline alongside the corresponding Android screens.

Stage 1, **Capture and Archive**, sends mobile captures into the private repository with an identifiable saved record. Stage 2, **Search and Verify**, combines title filtering with RAG QA linked straight back to original content so answers can always be audited. Stage 3, highlighted in blue, **Graceful Degradation**, separates server storage from the optional RAGFlow service check so developers and sysadmins confirm basic capture and title search remain reliable offline."

#### [SLIDE 6 · `team-skills-roles` · ~0.8 min]
> *[Action: Advance to Slide 6.]*

"Moving to Part 2, Slide 6 maps role accountability, documented skills, and paired peer reviews across all five members in our Team Charter.

Xingjian Tian leads project integration and stakeholder alignment and peer-reviews quality plans. Li Chunze leads requirements, scope, and MOV metrics and peer-reviews charter alignment. I coordinate WBS, scheduling, and FastAPI/RAG workflows while peer-reviewing scope. Tan Shirong leads cost estimation, support cost analysis, and risk logging while peer-reviewing WBS. Zhang Shuai leads QA, comparative timing tests, and IT handover while peer-reviewing budget and risks. Effort is balanced at **90 person-hours**—**18 hours per member** across four phases—with all five signatures completed on November 18 and 19. Handing over to Tan Shirong."

---

### Part 4 — Governance Cadence, Channels & Cost Baseline (**Tan Shirong · Cost & Risk Lead**)

#### [SLIDE 7 · `meeting-schedule` · ~0.75 min]
> *[Action: Advance to Slide 7 as Tan Shirong begins.]*

"Thank you, Zhihua. I am Tan Shirong, Cost and Risk Lead. Slide 7 presents our five-stage standard governance cadence from Charter Section 5, with all meetings scheduled at 20:00 Malaysia Time.

Our sequence runs from **Project Kickoff** for role alignment, through **Thursday Weekly Syncs** as needed for blockers and updates, to **Gate Review 1** for Task 1 Proposal and Charter baseline freeze, **Gate Review 2** for Task 2 Project Charter readiness, and our five-member **Rehearsal** before delivery. Status updates are posted 12 hours ahead, and decisions are logged with explicit owners and due dates."

#### [SLIDE 8 · `locations-comms` · ~0.75 min]
> *[Action: Advance to Slide 8.]*

"Slide 8 covers venues, communication SLAs, and our resource baseline.

We meet primarily online via **Google Meet**, physically at the **UTM Faculty of Computing Level 5 Meeting Room**, and co-author inside **Google Docs and GitHub**. Daily coordination runs in our **WeChat group**, while **GitHub Issues** track peer reviews under a **24-hour routine SLA** and **same-day urgent response**. On the resource side, our planned phase-by-phase cost baseline totals **MYR 2,585** across 90 hours, paired with ongoing IT support cost analysis and risk monitoring. Handing over to Zhang Shuai."

---

### Part 5 — Rules, Quality Verification & References (**Zhang Shuai · Quality & Closure Lead**)

#### [SLIDE 9 · `rules-ethics-quality` · ~1.1 min]
> *[Action: Advance to Slide 9 as Zhang Shuai begins.]*

"Thank you, Shirong. I am Zhang Shuai, Quality and Closure Lead. Slide 9 details Charter Section 8 team discipline, quality testing, and academic foundations.

Under **Goals**, we commit to timely Task 1, Task 2, and presentation delivery focused on our 60-second speed target, offline fallback, and handover. Under **Values**, every member delivers 24-hour constructive peer reviews grounded in verified metrics and costs. Under **Ethics and Privacy**, we commit to honest reporting, strict APA seventh citation, and zero API keys or private documents in shared repositories. Operational rules enforce consensus change control and logged escalation. Highlighted in blue, **Verification and Handover** covers comparative timing tests, pre-launch sysadmin RAG outage checks, and IT handover, built upon seven peer-reviewed RAG and PMBOK references. Handing back to Xingjian to close."

---

### Part 6 — Closing Summary & Q&A (**Xingjian Tian · Team Leader**)

#### [SLIDE 10 · `closing` · ~0.7 min]
> *[Action: Advance to Slide 10 as Xingjian Tian resumes.]*

"Thank you, Shuai. To close on Slide 10, Team PerClip stands on three clear pillars: first, **Measured Organizational Value** targeting four of five users in 60 seconds alongside support cost review; second, **Resilient Self-Hosted Scope** combining Android capture, source-cited RAG, and verified offline fallback; and third, **Accountable 5-Member Governance** backed by signed roles, 90 planned person-hours, a MYR 2,585 baseline, and 24-hour peer review.

Thank you very much, Dr. Nabil and classmates. We are ready for your questions."

> *[Action: Keep Slide 10 open during Q&A.]*
