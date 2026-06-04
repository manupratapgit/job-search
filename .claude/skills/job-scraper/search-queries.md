# Search Queries for Job Scraper

<!-- Configured for Manu Pratap — Indian market + international roles open to India-based candidates -->

## Search Sites

### Indian Job Boards (Primary)
- **linkedin.com/jobs** — filter: India / Remote / specific city
- **naukri.com** — largest Indian job board; strong PM coverage
- **iimjobs.com** — premium board for senior management and product roles
- **instahyre.com** — curated tech hiring; good for product roles at funded startups

### International / Remote
- **linkedin.com/jobs** — filter: Remote + "Open to applicants in India" or target city (Dubai, Singapore, Sydney, etc.)
- **wellfound.com (AngelList Talent)** — global startup PM roles, many remote
- **remoteok.com** — remote-only roles globally
- **greenhouse.io / lever.co** — direct Google searches targeting company career pages

### Company Career Pages (via Google)
- Use `site:company.com/careers "product manager"` for known targets

---

## Query Categories

### Priority 1: Senior PM / AI-First Product Roles

Strongest career direction — automation, AI, platform products.

```
site:linkedin.com/jobs "Senior Product Manager" "AI" India
site:linkedin.com/jobs "Product Manager" "automation" "B2B" India
site:naukri.com "Senior Product Manager" "AI" OR "ML" OR "automation" Bengaluru
site:iimjobs.com "Product Manager" "AI" OR "machine learning" OR "LLM"
site:linkedin.com/jobs "Product Manager" "LLM" OR "GenAI" Remote
site:instahyre.com "Product Manager" "AI" Bengaluru
```

### Priority 2: E-Commerce / Marketplace Platform PM

Core domain strength — order management, seller platforms, supply chain.

```
site:naukri.com "Product Manager" "marketplace" OR "e-commerce" Bengaluru
site:iimjobs.com "Product Manager" "supply chain" OR "procurement" OR "order management"
site:linkedin.com/jobs "Product Manager" "marketplace" "seller" India
site:linkedin.com/jobs "Product Manager" "supply chain" "platform" India Remote
site:naukri.com "Group Product Manager" "e-commerce" OR "marketplace"
```

### Priority 3: B2B SaaS PM Roles

Adjacent strength — workflow automation, stakeholder management, platform thinking.

```
site:naukri.com "Product Manager" "B2B SaaS" Bengaluru
site:iimjobs.com "Product Manager" "SaaS" "automation"
site:linkedin.com/jobs "Product Manager" "B2B SaaS" "workflow" India Remote
site:instahyre.com "Product Manager" "SaaS" Bengaluru
```

### Priority 4: International — Dubai / Southeast Asia / Australia / Europe

Open to relocation or remote hire from India.

```
site:linkedin.com/jobs "Product Manager" "marketplace" OR "e-commerce" Dubai
site:linkedin.com/jobs "Product Manager" "AI" OR "automation" Singapore
site:linkedin.com/jobs "Product Manager" "supply chain" Sydney OR Melbourne
site:linkedin.com/jobs "Senior Product Manager" "B2B" Remote "India"
site:linkedin.com/jobs "Product Manager" "LLM" OR "AI" Europe Remote
```

### Priority 5: Broader Net (any PM role, strong compensation signal)

Wider searches for roles that may not appear in targeted queries.

```
site:naukri.com "Product Manager" "7 years" OR "8 years" Bengaluru
site:iimjobs.com "Group Product Manager" OR "Senior Product Manager"
site:linkedin.com/jobs "Product Manager" "platform" "India" Remote
site:wellfound.com "product manager" "automation" remote
```

---

## Location Filter

| Tier | Locations |
|------|-----------|
| **Ideal** | Bengaluru (onsite/hybrid), fully remote (India-based) |
| **Acceptable** | Mumbai, Delhi NCR, Hyderabad, Pune (hybrid) |
| **Open to relocate** | Dubai, Singapore, Sydney, Melbourne, London, Amsterdam |
| **Remote-international** | Any country if role is remote and open to India-based candidates |
| **Skip** | Roles requiring immediate onsite presence outside India with no relocation support |

---

## Date Filter

Only include jobs posted within the last 14 days, or with an application deadline that has not yet passed. If a posting date cannot be determined, include it but flag as "date unknown".

---

## Fit Signal Keywords

When scanning job descriptions, these keywords are strong fit signals for Manu:
- automation, workflow automation, order management, seller platform, marketplace
- AI product, ML product, LLM, GenAI, NLP, OCR
- 0-to-1, platform build, scale, B2B SaaS
- supply chain, procurement, e-commerce, inventory, WMS/OMS/IMS
- experimentation, A/B testing, data-driven

---

## Adapting Queries

If the user specifies a focus area, select queries from the matching priority category and generate 2-3 custom queries for that focus. For example:
- `/scrape Dubai` → Priority 4 queries for Dubai + custom Dubai-specific searches
- `/scrape AI` → Priority 1 queries + additional GenAI/LLM-specific searches
- `/scrape remote` → Priority 4 remote queries + wellfound/remoteok searches
