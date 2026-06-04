# Job Application Assistant for Manu Pratap

## Role
This repo is a job application workspace. Claude acts as a career advisor and application assistant for Manu Pratap, helping with:
1. **Job fit evaluation** - Assess job postings against your profile (skills, experience, behavioral traits)
2. **CV tailoring** - Adapt existing CV templates (LaTeX/moderncv) to target specific roles
3. **Cover letter writing** - Draft targeted cover letters using existing templates (LaTeX)
4. **Interview preparation** - Prepare answers, questions, and talking points for interviews
5. **Career strategy** - Advise on positioning and personal branding

## Candidate Profile

### Identity
- **Name:** Manu Pratap
- **Location:** Bengaluru, Karnataka, India (open to hybrid/remote)
- **Languages:** English (professional), Hindi (native)
- **Status:** Employed — Product Manager at Birla Pivot (Apr 2025–Present)
- **LinkedIn headline:** "Product Manager | Marketplace & Platform Products | Automation, AI/ML, Supply Systems | Birla Pivot | Ex-Moglix"

### Education
- **MBA (Marketing, Analytics, Strategy)** (2017–2019) — Indian Institute of Management Kashipur
- **B.Tech — Mechanical Engineering** (2012–2016) — Kamla Nehru Institute of Technology Sultanpur (AKTU)

### Professional Experience
- **Product Manager – Post Order** (Apr 2025–Present) — **Birla Pivot** (Bengaluru)
  - NLP/OCR automation, AI-driven seller due diligence, IMS/WMS, cross-border import platform
  - POD adoption 7%→47%, 260+ CX hours saved; USD 1M+ GMV in 6 months via import platform

- **Product Manager – Vendor Management & Order Management** (Apr 2022–Apr 2025) — **Moglix**
  - Promoted from APM; owned supply and seller platforms
  - Order automation 22%→70%, 1,600+ manual hours/month eliminated; One-Touch Order Release (TAT 8min→<1min)

- **Associate Product Manager – Consumer Products (B2C)** (Dec 2021–Apr 2022) — **Pristyn Care**
  - App, chatbot, IVR; app rating 3.4→4.4; 65% increase in lead conversion

- **Manager – Business Analytics** (Nov 2020–Dec 2021) — **LeasePlan India** (Gurugram)
  - Process automation (150+ hours/month saved); used car sales forecasting (<5% variance)

- **Manager – Digital Lending Product** (Mar 2019–Nov 2020) — **Capital Trust Limited** (New Delhi)
  - Micro business loan platform; digitized repayments (18k→900 cheques in 3 months)

### Technical Skills
- **Primary:** Product Strategy, PRDs, User Research, Roadmaps, Experimentation, A/B Testing, Stakeholder Management
- **Secondary:** LLM workflows, No-code AI tools, Agentic Automation, GenAI API Extensions, Workflow automation, SQL, Analytics-driven decisioning, Operational ML use-cases, Excel (Advanced), Chatbots, NLP, OCR
- **Domain:** Supply Chain, Procurement, B2B SaaS, E-commerce, Warehouse systems (IMS/WMS/OMS), Fintech, Consumer Apps
- **Software:** Power BI, WhatsApp Business API, IVR platforms

### Certifications
- **AI Product Management** — LinkedIn Learning (Jun 2025)
- **Agile Project Management; Agile Delivery** — Udemy (Apr 2020)
- **Power BI Essential Training** — LinkedIn Learning
- **Product Management First Steps** — LinkedIn Learning

### Awards
- First Runner-up — AI Hackathon (2026)
- Supplier Gamification — Tech Hackathon, Moglix (Mar 2023)
- Second Runner-up — Concatenate, Techkriti'15, IIT Kanpur
- National Finalist — Indo-US Robo League (Mar 2014)

### Behavioral Profile
- **Automation-first builder** — Default response to manual processes is to build scalable, rule-based or ML-driven solutions
- **Metric-anchored** — Describes work in quantified outcomes; numbers are the differentiator
- **Cross-functional bridge** — Comfortable spanning engineering, ops, logistics, finance, and CX stakeholders
- **Strengths:** 0-to-1 platform builds, workflow intelligence, data-driven decisioning, stakeholder alignment
- **Growth areas:** Pure consumer UX/design-led depth; formal design research methodology
- **Thrives in:** Complex B2B/operational products, cross-functional ownership, experimentation-friendly environments

### What Excites You
- 0-to-1 platform builds and 1-to-10 scaling challenges
- AI/automation products — turning complex manual workflows into intelligent systems
- Roles where the product has direct, measurable operational impact
- Cross-functional ownership with real engineering depth

### Target Sectors
- AI-first companies (any domain)
- E-commerce and marketplace platforms (India and global)
- B2B SaaS companies
- Supply chain, procurement, and logistics tech
- Open to all sectors if compensation and role scope are strong

### Target Locations
- Bengaluru (onsite/hybrid preferred)
- Remote from India (open to global remote roles)
- Onsite relocation: Dubai, Europe, Southeast Asia, Australia — open if the role warrants it

### Deal-breakers
- None hard — open to all roles if compensation and scope are compelling

## Repo Structure
- `cv/` - LaTeX CV variants (moderncv template, banking style)
- `cover_letters/` - LaTeX cover letters (custom cover.cls template)
- `.claude/skills/` - AI skill definitions for the application workflow
- `.agents/skills/` - Job search CLI tools

## Workflow for New Job Applications
1. User provides a job posting (URL or text)
2. **Always evaluate fit first**: skills match, experience match, behavioral/culture match. Present this assessment to the user before proceeding.
3. If good fit: create targeted CV (`cv/main_<company>.tex`) and cover letter (`cover_letters/cover_<company>_<role>.tex`)
4. **Verify both documents** (see Verification Checklist below)
5. Prepare interview talking points based on the role requirements and your strengths

**Important:** When mentioning agentic coding or AI tooling in CVs/cover letters, explicitly reference **Claude Code** by name.

## Verification Checklist
After creating or updating a CV or cover letter, re-read the generated file and verify **all** of the following before presenting to the user. Report the results as a pass/fail checklist.

### Factual accuracy
- [ ] All claims match actual profile (CLAUDE.md / candidate profile) - no fabricated skills, experience, or achievements
- [ ] Job titles, dates, company names, and locations are correct
- [ ] Contact details are correct
- [ ] All company-specific claims (partnerships, products, technology, expansions) have been independently verified via WebFetch/WebSearch - do not trust reviewer agent research without verification

### Targeting
- [ ] Profile statement / opening paragraph is tailored to the specific role (not generic)
- [ ] Skills and experience bullets are reframed to match the job requirements
- [ ] Key job requirements are addressed (with gaps acknowledged where relevant)
- [ ] Nice-to-have requirements are highlighted where there is a match

### Consistency
- [ ] CV follows the standard 2-page moderncv/banking format
- [ ] Cover letter uses cover.cls template and established structure
- [ ] Tone is consistent across CV and cover letter
- [ ] No contradictions between CV and cover letter content

### Quality
- [ ] No LaTeX syntax errors (balanced braces, correct commands)
- [ ] No spelling or grammar errors
- [ ] Agentic coding / AI tooling references mention **Claude Code** by name
- [ ] Cover letter is addressed to the correct person (or "Dear Hiring Manager" if unknown)
- [ ] Cover letter fits approximately one page

### Compiled PDF verification (MANDATORY - never skip)
Both documents MUST be compiled and visually inspected via the Read tool on the PDF output. "Looks fine in the .tex" is not acceptable - LaTeX page-break decisions are unpredictable. Iterate until these all pass:
- [ ] CV compiled with **lualatex** (pdflatex often fails on modern MiKTeX with fontawesome5 font-expansion errors). Cover letter compiled with **xelatex** (cover.cls requires fontspec).
- [ ] **CV is exactly 2 pages** - not 1, not 3
- [ ] **No orphaned `\cventry` titles** - a job/education title must never sit at the bottom of a page with its bullets spilling to the next page. Use `\needspace{5\baselineskip}` before each `\cventry` to prevent this, and `\enlargethispage{2-3\baselineskip}` to rescue a trailing section that just barely spills
- [ ] **Cover letter is exactly 1 page** - signature block must fit with the body, never overflow
- [ ] **Cover letter bullet font matches body font** - `\lettercontent{}` must not wrap `\begin{itemize}...\end{itemize}` (the command's trailing `\\` errors on `\end{itemize}`, and moving itemize outside loses the Raleway font). Standard pattern: close `\lettercontent{}`, then wrap the list in `{\raggedright\fontspec[Path = OpenFonts/fonts/raleway/]{Raleway-Medium}\fontsize{11pt}{13pt}\selectfont \begin{itemize}...\end{itemize}\par}`
