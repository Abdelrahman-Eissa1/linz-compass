# Linz Compass: keeping a student guide accurate with AI

**[linz-compass.at](https://www.linz-compass.at)** is a free English-language guide for international students in Linz, Austria, built by a volunteer team. It covers residence permits, tuition fees, scholarships, transport and more.

I have led the AI work on the project since November 2026. This repository describes the automation I designed and built so the guide stays correct without anyone checking official websites by hand.

> **Source code is private.** It belongs to a volunteer project. I'm happy to walk through it in a call or share access on request.

---

## The problem

A guide like this is only useful if it is right. Fees, required documents and deadlines change on official sites (city of Linz, Johannes Kepler University, Austrian Railways and others) without notice, and a volunteer team cannot re-read 150 official pages every few weeks.

In our first check we found that four facts on the live site were already out of date, for example:

- A scholarship the guide still listed had officially ended.
- The student union fee had gone up from €25.20 to €26.20.
- The youth railcard price had changed from €20 to €21 a year.

## What I built

A watcher that runs on its own every two weeks and tells the team exactly what to fix.

1. **Reads the whole site** and collects every official link it points to.
2. **Downloads each official page**, strips menus, cookie banners and footers, and keeps only the main text.
3. **Compares it with the copy from the last visit.** If nothing changed, it stops there, so no AI cost is spent.
4. **When the text really changed, an AI model reads the difference** next to our page that cites it, decides whether students are affected, and writes the replacement text.
5. **Sends one digest** to the team as a GitHub issue (and so an email): which page to edit, the exact text to replace, and the new text. Urgent items (fees, documents, deadlines) come first.
6. **Suggests new official pages** worth adding, and four times a year runs a full check of every fact against its sources.

The team's only job is to read one email every two weeks and paste the new text into the website.

```mermaid
flowchart LR
    A[linz-compass.at<br/>62 pages] --> B[Find official links<br/>150 sources]
    B --> C[Download and clean<br/>page text]
    C --> D{Changed since<br/>last visit?}
    D -- no --> E[Stop, no cost]
    D -- yes --> F[AI explains the change<br/>and drafts new text]
    F --> G[One digest issue<br/>every two weeks]
    G --> H[Team updates<br/>the website]
    C --> I[Free check without AI:<br/>wrong amounts, ended programmes]
    I --> G
```

### Design choices

- **Two-layer change detection.** A cheap text comparison filters out unchanged pages, and the AI model is only called for real differences. This keeps running costs close to zero.
- **A free mode with no AI at all.** A rule-based check catches mismatched euro amounts and "this programme has ended" notices. It found the four facts above.
- **Everything in Git.** Every saved copy of an official page is committed, so each change has a full history.
- **Built for a non-technical team.** No servers to maintain, one email per fortnight, and a demo mode that shows a sample alert anyone can verify by opening two links.
- **Runs on free tiers.** GitHub Actions for the watcher; a Cloudflare Worker for a prototype chat assistant.

## Example alert

A real item from the free check (December 2026):

> **Our page says €25.20, the official page says €26.20**
>
> **Our page:** Tuition fees. Search for "€25.20": "Mandatory Austrian Student Union (ÖH) fee: €25.20 per semester…"
>
> **Official page:** Johannes Kepler University. Search for "€26.20": "The Austrian Student Union fee is €26.20 (last update: winter term 2026/27)…"

## Results so far

| | |
| --- | --- |
| Website pages read | 62 |
| Official and outside sources watched | 150 |
| Unique links checked | 229 |
| Broken links found | 13 |
| Out-of-date facts caught on the live site | 4 |
| Time the team spends | One email every two weeks |

## Tech stack

- **Python** for the watcher: fetching, text extraction, comparison, reporting
- **GitHub Actions** for scheduling, and **GitHub Issues** for alerts
- **An LLM API** for explaining changes, drafting text and choosing new sources
- **TypeScript on Cloudflare Workers** for a prototype "Ask Linz Compass" chat assistant that answers with links to its sources (planned for a later phase)
- Automated tests for both parts

## My role

- Defined the goal with the team: accurate content with minimal manual work
- Designed the architecture and the cost-saving two-layer approach
- Built and tested the watcher, the free check and the demo mode
- Presented results and plans to the Tech team and to the whole volunteer team in two-week sprints
- Researched next steps, such as discovering new relevant sources and possible workflow tools like n8n

## Next steps

- Move the website to a setup where pages are files, so approved fixes can be applied automatically
- Launch the chat assistant for students
- Extend discovery of new official sources

---

Questions, or want to see the code? Reach me on [LinkedIn](https://www.linkedin.com/in/abdelrahmaneissa) or by [email](mailto:abdelrahmanabdelazeem.e@gmail.com).
