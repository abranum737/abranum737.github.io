---
layout: page
title: "Building an AI-Ready Semantic Layer"
description: How I built a warehouse, semantic layer, and AI agent setup that people and agents could both rely on, at a high-volume lead generation platform
importance: 3
category: work
giscus_comments: false
mermaid:
  enabled: true
  zoomable: true
---

> **What this shows a client:** the full method behind my consulting offer, from tested models to one shared set of definitions to AI agents with guardrails.

## The setting

As a data engineer at a digital lead generation platform processing millions of events a day, I built and maintained the analytics warehouse and the layer that dashboards and AI agents read from. This page describes the approach in general terms. Company systems and data stay private.

## The approach

```mermaid
flowchart LR
    A[Source data] --> B[Staging<br/>typed and tested]
    B --> C[Marts]
    B --> D[History<br/>snapshots and archives]
    C --> E[Metrics]
    D --> E
    E --> F[Semantic layer<br/>one set of definitions]
    F --> G[Dashboards]
    F --> H[AI agents<br/>with written instructions]
```

- **A layered warehouse.** More than 100 dbt models moving from staging to marts to metrics, with tests at the edges so bad source data was caught early.
- **One set of definitions.** Snowflake Semantic Views held the agreed business metrics, and both dashboards and AI agents read from them, so the same question got the same answer everywhere.
- **Instructions for AI, shipped with the data.** Whenever a new area went into the semantic layer, the written instructions that teach agents how to use it shipped alongside it, in version control, through review. Those instructions were shared across the company and built into its company-wide AI assistant.
- **Guardrails.** Instructions are only half of a reliable agent setup. Agents queried the semantic layer, not the raw tables beneath it, ran with read-only access, and proposed changes only through reviewed pull requests.
- **Cost control.** Lean instructions and focused sessions kept agents from losing context and rereading the same material, which keeps token use, and the bill, predictable.
- **History that holds still.** Daily dbt snapshots (type 2 slowly changing dimensions) recorded each value with the dates it was in effect, and archive layers kept records the source systems purged. When an account changed owner or a deal changed stage, past reports still showed what was true at the time, so they stayed reproducible.
- **Dashboards under version control.** I worked with the CEO to put Power BI reports under version control, so dashboard changes were tracked and reviewed like code.

## What this looks like for a client

The same method, scaled to your team: agree on definitions first, put them in one semantic layer, ship AI instructions with every addition, and give agents only the access they need. See [services]({{ '/services/' | relative_url }}) for how an engagement works.
