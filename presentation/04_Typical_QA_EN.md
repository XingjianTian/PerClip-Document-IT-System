# UECS6013 Group 2 — GA #1 Anticipated Q&A Guide (English)

**English (Prepared Q&A)** | [中文问答备考](04_Typical_QA_ZH.md) | [Speaking Script](01_Final_Presentation_Script_EN.md)

Aligned strictly with the submitted `Task1-Group2-Proposal-PerClip.pdf` and `Task1-Group2-Team_Charter-PerClip.pdf`. Answer in 2–4 concise spoken sentences directly from the assigned owner role.

---

### Q1 (Product Category & Problem): Why choose a RAG Document Management System rather than standard cloud folders?
- **Primary Owner**: Xingjian Tian / Li Chunze
- **Answer**: Standard mobile folders scatter PDFs, web links, and notes across apps without semantic recall or source verification. PerClip brings those personal and work items into one self-hosted archive and combines fast title search with Retrieval-Augmented Generation so staff can ask natural-language questions and verify answers directly against cited source passages.

### Q2 (Stakeholders): Why are Dr. Nabil or your classmates not listed under Product Stakeholders on Slide 3?
- **Primary Owner**: Xingjian Tian / Li Chunze
- **Answer**: Under PMBOK project scoping, the course lecturer and student team belong to the academic delivery context rather than the target product operating environment. For the Document Management System itself, the four real-world stakeholders are End Users, the Development Team, IT Operations (system administrators), and the Project Sponsor representing department management.

### Q3 (MOV & Business Value): What determines whether PerClip creates real organizational value, and how will you measure your 60-second MOV?
- **Primary Owner**: Li Chunze / Zhang Shuai
- **Answer**: Our Measurable Organizational Value (MOV) target is for at least four of five representative users to locate a specified document unaided within 60 seconds. We will assess this by timing PerClip against standard folder lookups on representative daily tasks, while the sponsor evaluates retrieval timings alongside user feedback, onboarding effort, and ongoing IT support costs before deciding on broader rollout—aligned with PMBOK Guide 7th edition (PMI, 2021).

### Q4 (Reliability / Fallback): AI and RAG models can hallucinate or go down. What happens if the RAG service is offline?
- **Primary Owner**: Zhang Shuai / Lin Zhihua
- **Answer**: First, every RAG response provides direct links to retrieved source passages (Lewis et al., 2020) so users can verify the original document immediately instead of relying blindly on generated text. Second, our In-Scope baseline explicitly mandates a pre-launch check with the system administrator confirming that core mobile capture, archiving, and title search continue operating normally when the RAG service is unavailable.

### Q5 (Scope Boundaries): Why exclude iOS, enterprise SSO, multi-tenant cloud hosting, and archive migration from the initial release?
- **Primary Owner**: Li Chunze
- **Answer**: Those four items are excluded intentionally to prevent scope creep within our 90-person-hour academic and pilot delivery window. Focusing on a single self-hosted deployment and Android capture lets the team reliably deliver core archiving, cited RAG search, fallback verification, and clean IT handover first; deferred features can be evaluated later only after the sponsor confirms pilot value.

### Q6 (Resource & Budget Baseline): What does your MYR 2,585 budget estimate cover, and why is ongoing support cost highlighted?
- **Primary Owner**: Tan Shirong
- **Answer**: MYR 2,585 is our planned phase-by-phase Task 1 estimate across 90 person-hours (18 hours per member), covering project preparation and documentation baseline assumptions alongside risk contingencies—it is not claimed as actual spent funds. Highlighting ongoing support costs reflects PMBOK 7th edition value governance: a system only delivers net benefit if retrieval time savings outweigh hosting, backup, and admin support overhead.

### Q7 (Team Charter Governance): How does a five-person team handle delays, disagreements, or unbalanced work?
- **Primary Owner**: Xingjian Tian / Zhang Shuai
- **Answer**: Every member owns both a primary domain role and a paired peer-review duty with a 24-hour constructive review SLA, backed by fixed 20:00 MYT gate reviews and 12-hour pre-sync status updates. If a delay arises, the owner notifies the group immediately with a recovery plan; scope changes require team consensus, and any deadlock is documented and escalated through the Team Leader for timely resolution.

### Q8 (Data Privacy & Ethics): Since PerClip stores private user notes and PDFs, how do you protect privacy during development?
- **Primary Owner**: Zhang Shuai
- **Answer**: Charter Section 8.3 sets strict data-privacy and academic-integrity rules: team members may never commit API keys, server credentials, or private user documents into shared repositories or presentation materials, and all development and testing rely solely on synthetic or authorized sample items, while external literature follows strict APA 7th edition citation.

### Q9 (Skills & Workload Fairness): How did you ensure the 90 person-hours are realistic and matched to member capabilities?
- **Primary Owner**: Lin Zhihua / Tan Shirong
- **Answer**: Each member contributed explicitly documented domain skills in Section 2 of the signed Team Charter—spanning integration, requirements and MOV engineering, WBS and FastAPI RAG backend, cost and risk analysis, and QA/UAT handover. Distributing 18 hours evenly per member across four phases eliminates single-person bottlenecks while maintaining mandatory cross-review coverage.

### Q10 (Academic & Theoretical Grounding): Which standards or papers support your RAG design and PM framework?
- **Primary Owner**: Xingjian Tian / Lin Zhihua
- **Answer**: Our project management governance follows the Project Management Institute's *PMBOK Guide* (7th ed., 2021) for value delivery and stakeholder alignment. Technically, our source-grounded retrieval architecture builds on Lewis et al. (2020) for foundational RAG, Gao et al. (2023) on retrieval taxonomy, and 2024 verification frameworks including Self-RAG (Asai et al.), CRAG (Yan et al.), REPLUG (Shi et al.), and GraphRAG (Edge et al.).
