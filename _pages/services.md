---
layout: page
title: services
permalink: /services/
description: Find where AI will be wrong about your company's data, fix it, and keep it right. Fixed prices, work your team owns.
nav: true
nav_order: 1
---

Every project starts with a free 20-minute call and ends with work your team owns: the definitions, the tests, and the AI instructions. You get one fixed price up front, so there are no surprise invoices.

<p><a class="btn btn-primary" href="{{ site.booking_url }}">Book a 20-minute call</a></p>

<div class="card-grid three">
<div class="pkg-card featured">
<span class="badge-start">Start here</span>
<h3>Answer Key Audit</h3>
<p><strong>For</strong> companies with a data warehouse and dashboards that are about to put AI on their data, or already have and aren't sure the answers are right.</p>
<ul>
<li><strong>Before rollout:</strong> I check your data for the patterns that reliably trip AI up and predict where it will be wrong</li>
<li><strong>Already live:</strong> I test your AI tool on about 20 of your real questions and trace every wrong answer to its cause</li>
<li>Either way, I grade against an answer key: answers I compute from your source data and confirm with your team</li>
<li>A written report with the fixes ranked by impact and effort, walked through with your team in an hour</li>
</ul>
<div class="meta">2–3 weeks · $5,000 fixed</div>
</div>
<div class="pkg-card">
<h3>Connect AI to Your Data</h3>
<p><strong>For</strong> teams ready to fix what the audit found and put AI to work on their real numbers.</p>
<ul>
<li>Your core metrics agreed on and defined once, in one shared place</li>
<li>AI tools like Claude, ChatGPT, and Copilot connected to those definitions, plus one recurring email or Slack report written from them</li>
<li>Guardrails: read-only access, sensitive fields kept out of reach, queries logged, spending limits</li>
<li>A side-by-side check of the AI's answers against your current dashboard, with any differences explained, plus tests that catch wrong or drifting answers before anyone acts on them</li>
<li>Everything in your version control, a handoff doc, and a recorded walkthrough</li>
</ul>
<div class="meta">6–10 weeks · fixed quote, usually $12,000–$20,000</div>
</div>
<div class="pkg-card">
<h3>AI Tuning &amp; Support</h3>
<p><strong>For</strong> teams who want their AI answers kept right as the business changes, without hiring full time.</p>
<ul>
<li>The accuracy tests rerun every month</li>
<li>Cost reviews and trimming</li>
<li>New and changed definitions, reviews of your team's changes, and questions</li>
<li>A short written summary each month</li>
</ul>
<div class="meta">Monthly, cancel anytime · from $1,800 a month</div>
</div>
</div>

<p class="mt-4"><strong>Not ready for an audit?</strong> Start with a one-week <strong>AI Risk Scan</strong>. I review your table and column descriptions, with no access to your actual records, and send you a short list of where AI is likely to go wrong. $750, credited toward the audit if you go ahead within 30 days.</p>

<h3 id="where-ai-goes-wrong">Where AI goes wrong on company data</h3>

These are the patterns I check for first. Each one is predictable from how your data is set up, before any AI touches it.

| What's in your data                                               | What the AI will do                                     |
| ----------------------------------------------------------------- | ------------------------------------------------------- |
| A metric calculated more than one way                             | Pick one and state it with confidence                   |
| Several date fields (created, paid, shipped)                      | Answer "last month's sales" on the wrong date           |
| Tables at different levels, like orders, line items, and payments | Double count when it joins them                         |
| Systems that only keep today's values                             | Rewrite history, like sales by rep after a reassignment |
| Cancelled, test, or deleted records left in                       | Inflate the totals                                      |
| Cryptic column names and codes                                    | Guess what they mean                                    |
| Customer IDs that repeat for every order                          | Overcount customers and repeat rates                    |
| Stale or partial data loads                                       | Report incomplete days as real drops                    |
| Sensitive fields within reach                                     | Show data it shouldn't                                  |
| No written definitions anywhere                                   | Fill the gap by making things up                        |

### How I work

<div class="card-grid steps">
<div class="pkg-card"><span class="badge-start">1</span><h3>Intro call</h3><p>20 minutes, free. You tell me what you're planning or what's going wrong; I tell you honestly whether I can help.</p></div>
<div class="pkg-card"><span class="badge-start">2</span><h3>Proposal</h3><p>A short written scope with what I'll deliver, when, and one fixed price.</p></div>
<div class="pkg-card"><span class="badge-start">3</span><h3>The study</h3><p>Run like research: a clear question, evidence from your data, a test, and a fix. Weekly check-ins throughout.</p></div>
<div class="pkg-card"><span class="badge-start">4</span><h3>Handoff</h3><p>Everything lives in your version control, including dashboards and AI instructions. Nothing depends on me to keep running.</p></div>
</div>

### FAQ

<details class="faq">
<summary>Do we need AI running already?</summary>
<p>No, and it's cheaper if you don't. Fixing definitions before launch costs far less than cleaning up after leadership has acted on a wrong answer. If you're already live, the audit starts from your AI's real answers instead.</p>
</details>
<details class="faq">
<summary>What if you don't use our tools?</summary>
<p>I work with what you already have. Switching tools costs you money and retraining, so I only suggest changes when something really isn't working. My deepest experience is dbt on Snowflake with Power BI and Tableau, and the same approach works on Databricks, BigQuery, Microsoft Fabric, and others. If your setup is outside what I've shipped on, I'll tell you on the first call.</p>
</details>
<details class="faq">
<summary>Can you work with our existing data team?</summary>
<p>Yes, and I prefer it. I work in your repository and your accounts, follow your conventions, and leave your team able to own everything I build.</p>
</details>
<details class="faq">
<summary>How do you handle our data?</summary>
<p>Everything stays in your accounts, on your billing. I get my own login with read-only access wherever I can, don't copy data to my own machines unless we agree in writing, and my access is removed when the project ends. I'm happy to sign an NDA.</p>
</details>
<details class="faq">
<summary>Are AI tools safe to use on our data?</summary>
<p>They can be, but good instructions are only half of it. The other half is limiting what the AI can touch. I set assistants up to answer only from your agreed definitions, with read-only access, so they can't change anything. Any change goes through a person first, the same as code from your team.</p>
</details>
<details class="faq">
<summary>Won't AI tools run up a big bill?</summary>
<p>They can if nobody plans for it. I keep the instructions lean, keep each task focused so the AI isn't rereading everything, limit what it can query, and set spending limits and alerts with your providers.</p>
</details>
<details class="faq">
<summary>Which AI tools do you use?</summary>
<p>I'm not tied to one vendor. I've built with agents on top of a semantic layer, and I can connect tools like Claude, ChatGPT, and Copilot through standard connectors such as MCP. What matters most is the layer underneath: clear definitions and written business context that any good AI tool can use.</p>
</details>
<details class="faq">
<summary>How soon can you start?</summary>
<p>I only take on a few projects at a time and schedule start dates ahead. Book a call and I'll give you a date.</p>
</details>

<p class="mt-4"><a class="btn btn-primary" href="{{ site.booking_url }}">Book a 20-minute call</a></p>
