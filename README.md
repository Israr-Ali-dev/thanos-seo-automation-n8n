# Thanos SEO Automation (n8n)

A production n8n workflow in which 9 AI agents run the SEO process for a client website end to end: site audit, competitor and keyword research, content planning, article drafting, on-page optimization, monitoring and reporting. It is part of Thanos, an AI SEO system I built and run for clients.

![Workflow canvas](./screenshots/canvas.png)

---

## What it does

Input: a client website URL and a few settings (niche, target country, competitors).
Output: a keyword map, a content plan, draft articles ready for review, and a performance report.

Each stage is its own agent. It takes the previous agent's structured output, does its work with the tools below, and passes validated JSON to the next agent.

| # | Agent | What it does | Tools |
|---|-------|--------------|-------|
| 1 | Site audit | Crawls the client site and extracts pages, structure and on-page issues | Firecrawl, OpenAI |
| 2 | Competitor research | Finds who ranks for the niche and scrapes their top pages | DataForSEO (SERP), Firecrawl |
| 3 | Keyword research | Pulls keyword volumes and difficulty, then groups keywords by topic and intent | DataForSEO, OpenAI |
| 4 | Content planning | Turns keyword groups into a prioritized plan (topic clusters, gaps, bottom-of-funnel pages) | OpenAI |
| 5 | Research | Gathers current facts and sources for each planned article | Perplexity |
| 6 | Content generation | Drafts each article from its brief and the research | OpenAI |
| 7 | On-page optimization | Writes titles, meta descriptions, headings and internal link suggestions | OpenAI |
| 8 | Monitoring | Tracks rankings for target keywords on a schedule | DataForSEO |
| 9 | Reporting | Summarizes progress and changes for the client | OpenAI |

---

## Reliability and error handling

This workflow runs unattended, so failures have to surface on their own.

- **Error workflow:** an n8n Error Trigger workflow sends an alert with the workflow name, failed node and error message whenever a run fails.
- **Retries:** API nodes (DataForSEO, Firecrawl, Perplexity, OpenAI) use retry-on-fail with a wait between attempts.
- **Agent output validation:** after each agent, a Code node checks that the JSON has the expected shape and required fields. If the check fails, it re-prompts once and then stops the run instead of passing bad data to the next agent.
- **Silent-failure check:** a check confirms that every scheduled run actually finished, so a run that produces nothing still triggers an alert.
- **Human review gate:** articles are never published straight to a client's site. The workflow stops at a draft, and a person approves it before it goes live.

---

## Tech

- **Orchestration:** n8n (self-hosted)
- **LLM:** OpenAI [models you use]
- **SEO data:** DataForSEO (SERP, keyword data, rank tracking)
- **Web crawling and scraping:** Firecrawl
- **Live research:** Perplexity API
- **Custom logic:** JavaScript Code nodes for data shaping, validation and retry handling
- **Output storage:** [Google Sheets / Airtable / database you use]

---

## How to run it

1. In n8n, go to **Workflows → Import from File** and select `workflow.json`.
2. Create these credentials in n8n and attach them to the matching nodes:
   - DataForSEO (login and password, basic auth)
   - Firecrawl API key
   - Perplexity API key
   - OpenAI API key
   - [Output storage credential]
3. Fill in the client settings in the **Config** node (site URL, niche, country, competitors).
4. Run it once manually to check, then turn on the trigger.

> All credentials, API keys and client data have been removed from this export. Placeholders like `YOUR_API_KEY` and `client-site.com` mark where your own values go.

---

## What I built

I designed and built this whole workflow myself: the 9-agent design and data flow between agents, every prompt, every Code node, the DataForSEO, Firecrawl and Perplexity integrations, and the error-handling and monitoring setup.

**Author:** Israr Ali · [LinkedIn](https://www.linkedin.com/in/israr-ali-5a7540134/)
