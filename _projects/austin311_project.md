---
layout: page
title: Austin 311 Response Times
description: Incremental pipeline, dbt warehouse, and Tableau dashboard on how long Austin takes to resolve 311 requests
img: assets/img/austin311.png
importance: 1
category: work
giscus_comments: false
mermaid:
  enabled: true
  zoomable: true
---

> **What this shows a client:** catching believable-but-wrong numbers before they reach decision-makers.

<p>
  <a href="https://github.com/abranum737/austin_311_analytics">View the code on GitHub</a> ·
  <a href="https://public.tableau.com/views/Austin311Analytics/Dashboard1">Open the dashboard on Tableau Public</a> ·
  <a href="https://abranum737.github.io/austin_311_analytics/dbt/">Data docs and lineage (dbt)</a>
</p>

## Overview

An end-to-end analytics project on 1.2 million City of Austin 311 service requests from fiscal years 2023 to 2026. A Python job pulls new and updated requests from the City's open data API, dbt models them in DuckDB, and a Tableau Public dashboard shows how long residents wait, by year, council district, and request type.

The dashboard answers two questions: **is Austin getting faster at resolving 311 requests, and who is still waiting longest?** The short answer: outside the February 2023 ice storm, the typical request has been resolved in about a day (22–35 hours) for four years running, with slower summers. FY2023's much higher median (45.5 hours) comes from roughly 43,000 storm-debris pickups that took a median of about 90 days. The real differences are between request types: parking enforcement takes hours, while code enforcement and abandoned vehicle cases take days to weeks.

**Stack:** Python · DuckDB · dbt Core (with the dbt semantic layer) · Tableau Public · GitHub

## Architecture

```mermaid
flowchart LR
    A[Austin Open Data API] -->|Python, incremental| B[Raw NDJSON<br/>append-only]
    B --> C[dbt staging<br/>typed + deduplicated]
    C --> D[dbt intermediate<br/>fiscal year, resolution time,<br/>quality flags]
    D --> E[dbt marts<br/>fct / dim / daily agg]
    E --> F[Semantic layer<br/>shared metrics]
    E --> X[Python export<br/>CSV]
    H[Council district<br/>boundaries GeoJSON] --> G
    X --> G[Tableau dashboard]
```

## Data model

- **stg_311\_\_service_requests**: one row per request. The API returns a request again every time it changes, so staging keeps only the latest version of each.
- **int_service_requests\_\_enriched**: adds the City's October–September fiscal year, hours to resolve, and data-quality flags
- **fct_service_requests**: one row per request, built incrementally
- **dim_request_types**: one row per request type (about 400), with first and last dates seen
- **agg_daily_requests**: day × district × department × request type × intake channel. It stores total hours and counts rather than averages, so any roll-up stays correct.
- **Semantic layer**: seven shared metric definitions, including requests opened, closure rate, and median hours to resolve, so every consumer uses the same math

14 dbt tests cover unique and required keys, valid council district numbers, the link from each request to its request type, non-negative resolution times, and a warning if more than 1% of requests have a close date before their create date.

## Data quality and design decisions

- **Append-only landing, dedupe in dbt.** Every version of a request lands as-is; staging keeps the latest. Ingestion stays simple, replayable, and auditable.
- **Incremental extraction by watermark.** Each run pulls only records updated since the latest update date already landed.
- **Complete history starts in FY2023.** Because extraction is keyed on _updated_ date, earlier years only contain old requests that happened to change later. FY2022 shows about 184,000 requests against about 341,000 in FY2023, so the dashboard starts at FY2023 instead of showing partial years as a real trend.
- **The ice storm is annotated, not removed.** The February 2023 storm drove both FY2023's request volume and its median. Removing it would make FY2023 look normal; leaving it unmarked would flatten every other month. The trend chart caps the y-axis and labels the spike.
- **Placeholder coordinates.** About 900 requests a year, mostly street light reports without an address, share a dummy location in the Pacific Ocean. They're kept out of the map but counted everywhere else.
- **Flag bad data, don't drop it.** Requests with a close date before their create date stay in the data and are excluded only from resolution-time metrics.
- **Medians, not averages.** A few requests stay open for months, so the median is the honest "typical wait."
- **Recent periods are still maturing.** Requests still open have no resolution time yet, so the latest months look faster, and the latest year's closure rate looks lower, than they will once everything closes. The dashboard says so on the affected charts.
- **District boundaries from the City.** Official council district shapes are joined on district number, so the map matches how the City reports.

## Validation

Every number on the dashboard is reconciled against an independent calculation from the exported data, for every fiscal year, with a script in the repository. That check caught several bugs that produced believable numbers with no error message:

- A calculation stored as a whole number silently dropped decimals, so a +0.4% change in median hours showed as "no change."
- A missing pair of parentheses turned a 1.2-point drop in closure rate into a 98.5-point drop.
- The "top request types" ranking ran before the year filter, so a type with 2 requests made the list.
- A filter removed from the dashboard view kept filtering its chart, showing one district's median as 1,647 hours instead of 214.

Each one is now fixed, and the reconciliation runs after every refresh.

## Interactive dashboard

<!-- Austin 311 Tableau Public Visualization -->
<div class="row justify-content-center">
    <div class="col-12 mt-3 mt-md-0">
        <div class="tableau-container">
            <div class='tableauPlaceholder' id='vizAustin311' style='position: relative'>
                <noscript>
                    <a href='#'><img alt='Austin 311 response times' src='https://public.tableau.com/static/images/Au/Austin311Analytics/Dashboard1/1_rss.png' style='border: none' /></a>
                </noscript>
                <object class='tableauViz' style='display:none;'>
                    <param name='host_url' value='https%3A%2F%2Fpublic.tableau.com%2F' />
                    <param name='embed_code_version' value='3' />
                    <param name='site_root' value='' />
                    <param name='name' value='Austin311Analytics/Dashboard1' />
                    <param name='tabs' value='no' />
                    <param name='toolbar' value='yes' />
                    <param name='static_image' value='https://public.tableau.com/static/images/Au/Austin311Analytics/Dashboard1/1.png' />
                    <param name='animate_transition' value='yes' />
                    <param name='display_static_image' value='yes' />
                    <param name='display_spinner' value='yes' />
                    <param name='display_overlay' value='yes' />
                    <param name='display_count' value='yes' />
                    <param name='language' value='en-US' />
                    <param name='filter' value='publish=yes' />
                </object>
            </div>
        </div>
    </div>
</div>

### How to use

<ul>
  <li>Choose a year in the <strong>Selected Fiscal Year</strong> dropdown to update the summary numbers, the district map, and the request-type ranking</li>
  <li>Click a district on the map to filter the summary numbers, trend, request types, and intake channels to that district. Click it again to return to the whole city</li>
  <li>Orange marks districts and request types that are slower than the citywide median</li>
  <li>Hover over any bar, line, or district for exact values</li>
</ul>

<style>
    .tableau-container {
        width: 100%;
        max-width: 100%;
        margin: 0 auto;
        overflow: hidden;
    }
    #vizAustin311 {
        width: 1200px;           /* the dashboard's fixed size in Tableau */
        height: 1227px;
        transform-origin: top left;
    }
</style>

<script type='text/javascript'>
    // Set these to the dashboard's fixed size in Tableau (Dashboard > Size).
    // The dashboard shrinks to fit the page column instead of being cropped.
    var VIZ_W = 1200, VIZ_H = 1227;

    function resizeViz() {
        var divElement = document.getElementById('vizAustin311');
        var container = divElement.parentNode;
        var vizElement = divElement.getElementsByTagName('object')[0] || divElement.getElementsByTagName('iframe')[0];
        var scale = Math.min(1, container.offsetWidth / VIZ_W);

        if (vizElement) {
            vizElement.style.width = VIZ_W + 'px';
            vizElement.style.height = VIZ_H + 'px';
        }
        divElement.style.transform = 'scale(' + scale + ')';
        container.style.height = (VIZ_H * scale) + 'px';
    }

    var scriptElement = document.createElement('script');
    scriptElement.src = 'https://public.tableau.com/javascripts/api/viz_v1.js';
    scriptElement.onload = function() {
        resizeViz();
        window.addEventListener('resize', resizeViz);
        setTimeout(resizeViz, 1500);   // re-run once the viz iframe has loaded
    };
    var divElement = document.getElementById('vizAustin311');
    divElement.parentNode.insertBefore(scriptElement, divElement);
</script>
