---
layout: page
title: Property Investment BI
description: End-to-end pipeline and dashboard for rental property income, expenses, NOI, and cash flow
img: assets/img/select-property-management.png
importance: 1
category: work
giscus_comments: false
mermaid:
  enabled: true
  zoomable: true
---


<p>
  <a href="https://github.com/Abranum737/property-finance-pipeline">View the code on GitHub</a>
</p>

## Overview

An end-to-end data pipeline and Tableau dashboard tracking the finances of five rental properties from 2022 to 2026. Ledgers from two accounting systems (Stessa and AppFolio) and bank exports, in four different layouts, are standardized, de-identified, modeled in dbt, and tested before they reach the dashboard.

**Stack:** Python (pandas) · DuckDB · dbt Core · Tableau Public · GitHub

## Architecture

```mermaid
flowchart LR
    A[Ledger exports<br/>Excel, 4 layouts] --> B[Python ingest<br/>standardize + combine]
    B --> C[(DuckDB)]
    C --> D[dbt staging<br/>types, cleanup]
    D --> E[dbt intermediate<br/>assign properties]
    E --> F[dbt marts<br/>star schema]
    F --> G[Tableau dashboard]
```

## Data model

A star schema built in dbt:

- **fct_transactions**: one row per ledger transaction (about 1,600 rows), with a unique key and an `is_estimated` flag
- **fct_property_monthly**: monthly totals by property and category, ready for the dashboard
- **dim_property**: one row per house, combining hand-entered attributes with dates derived from the ledger (first rent, first management fee)
- **dim_category**: maps each category to a profit-and-loss group (revenue, operating expense, debt service, capital expenditure) with flags for net operating income and cash flow
- **dim_date**: calendar table for time-based analysis

## Data quality and design decisions

- **De-identification.** Tenant, contractor, and family names, street addresses, and account numbers were replaced before any data entered the repository. Property tax amounts were adjusted by 3–6% so they can't be matched to public county records.
- **No double counting.** Owner payouts from the property manager are rent minus fees, so net operating income is built from gross rent, fees, and expenses, and payouts are kept only for reconciling against the bank.
- **Estimated rows are labeled.** Months missing from the source exports were estimated from known payouts and the 10% management fee, and every estimated row is flagged so the dashboard can style it separately.
- **Payee-to-property mapping.** Bank transactions without a property are assigned through a dbt seed, and a warning-level test tracks how many remain unassigned.
- **Tested.** 33 dbt tests cover keys, accepted values, relationships between facts and dimensions, and unmapped categories.
- **Predictable ingestion.** CSV parsing uses an explicit delimiter, so semicolons inside transaction notes can't break the load on any DuckDB version.

## Interactive dashboard

<!-- Property Investment Tableau Public Visualization -->
<div class="row justify-content-center">
    <div class="col-12 mt-3 mt-md-0">
        <div class="tableau-container">
            <div class='tableauPlaceholder' id='viz1724290948396' style='position: relative'>
                <noscript>
                    <a href='#'><img alt='Dashboard 2 ' src='https://public.tableau.com/static/images/Pr/PropertyInvestmentBI/Dashboard2/1_rss.png' style='border: none' /></a>
                </noscript>
                <object class='tableauViz' style='display:none;'>
                    <param name='host_url' value='https%3A%2F%2Fpublic.tableau.com%2F' />
                    <param name='embed_code_version' value='3' />
                    <param name='site_root' value='' />
                    <param name='name' value='PropertyInvestmentBI/Dashboard2' />
                    <param name='tabs' value='no' />
                    <param name='toolbar' value='yes' />
                    <param name='static_image' value='https://public.tableau.com/static/images/Pr/PropertyInvestmentBI/Dashboard2/1.png' />
                    <param name='animate_transition' value='yes' />
                    <param name='display_static_image' value='yes' />
                    <param name='display_spinner' value='yes' />
                    <param name='display_overlay' value='yes' />
                    <param name='display_count' value='yes' />
                    <param name='language' value='en-US' />
                </object>
            </div>
        </div>
    </div>
</div>

### How to use

<ul>
  <li>Click on property names to filter data for individual or multiple properties</li>
  <li>Adjust the time slider to view data for specific periods</li>
  <li>Use the category dropdown to focus on particular expense or income types</li>
  <li>Hover over data points for detailed information</li>
</ul>

<style>
    .tableau-container {
        width: 100%;
        max-width: 100%;
        margin: 0 auto;
        overflow: hidden;
    }
</style>

<script type='text/javascript'>
    function resizeViz() {
        var divElement = document.getElementById('viz1724290948396');
        var vizElement = divElement.getElementsByTagName('object')[0];
        var containerWidth = divElement.offsetWidth;
        var aspectRatio = 795 / 1366; // Original height / width

        vizElement.style.width = '100%';
        vizElement.style.height = (containerWidth * aspectRatio) + 'px';
        
        if (containerWidth < 500) {
            vizElement.style.height = (containerWidth * 1.5) + 'px'; // Adjusted for very small screens
        }
    }

    var scriptElement = document.createElement('script');
    scriptElement.src = 'https://public.tableau.com/javascripts/api/viz_v1.js';
    scriptElement.onload = function() {
        resizeViz();
        window.addEventListener('resize', resizeViz);
    };
    var divElement = document.getElementById('viz1724290948396');
    divElement.parentNode.insertBefore(scriptElement, divElement);
</script>