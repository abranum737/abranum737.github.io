---
layout: page
title: Property Investment BI
description: End-to-end pipeline and dashboard for rental property NOI, profit, cash flow, and equity
img: assets/img/select-property-management.png
importance: 2
category: work
giscus_comments: false
mermaid:
  enabled: true
  zoomable: true
---

> **What this shows a client:** turning messy data from several systems into one set of numbers that reconciles to the source.

<p>
  <a href="https://github.com/Abranum737/property-finance-pipeline">View the code on GitHub</a>
</p>

## Overview

An end-to-end data pipeline and Tableau dashboard tracking the finances of five rental properties from 2022 to 2026. Ledgers from two accounting systems (Stessa and AppFolio) and bank exports, in four different layouts, are standardized, de-identified, modeled in dbt, and tested before they reach the dashboard.

The dashboard answers the question a single "profit" number hides: a house can lose cash every month while still earning a profit and building equity. Each mortgage payment is split into interest, principal, and escrow, so every house gets three bottom lines: net operating income, net income, and cash flow.

**Stack:** Python (pandas) · DuckDB · dbt Core · Tableau Public · GitHub

## Architecture

```mermaid
flowchart LR
    A[Ledger exports<br/>Excel, 4 layouts] --> B[Python ingest<br/>standardize + combine]
    B --> C[(DuckDB)]
    C --> D[dbt staging<br/>types, cleanup]
    D --> E[dbt intermediate<br/>assign properties]
    L[Loan terms<br/>seeds] --> M[Amortization<br/>schedule]
    E --> F[dbt marts<br/>star schema]
    M --> F
    F --> X[Python export<br/>CSV]
    X --> G[Tableau dashboard]
```

## Data model

A star schema built in dbt:

- **fct_transactions**: one row per ledger transaction (about 1,600 rows), with a unique key and an `is_estimated` flag
- **fct_mortgage_payments**: each mortgage payment split into scheduled principal, extra principal, interest, and escrow
- **fct_pnl_lines**: every ledger line, with mortgage payments replaced by their principal, interest, and escrow parts
- **fct_property_monthly** and **fct_property_annual**: monthly and yearly totals by property, ready for the dashboard
- **dim_property**: one row per house, combining hand-entered attributes with dates derived from the ledger (first rent, first management fee)
- **dim_category**: maps each category to a profit-and-loss group, with flags for net operating income, net income, and cash flow
- **dim_date**: calendar table for time-based analysis

Two supporting models check the mortgage math: **int_amortization_schedule** builds each loan's month-by-month schedule, and **loan_balance_check** compares it to the servicer's reported balance.

## Data quality and design decisions

- **Three bottom lines.** Net operating income is rent minus operating expenses, including escrowed taxes and insurance. Net income subtracts mortgage interest. Cash flow also subtracts principal and capital expenses. Principal is kept out of net income because it's equity the owner keeps, not an expense.
- **Amortization reconciled to the servicer.** A recursive SQL model rebuilds each loan's schedule, including extra principal payments, which lower every later month's interest. All three mortgages match their servicer statements to within a few cents.
- **Splits that add up.** Two custom dbt tests check that each payment's principal, interest, and escrow add back to the original payment, and that splitting mortgages doesn't change any property's total.
- **De-identification.** Tenant, contractor, and family names, street addresses, and account numbers were replaced before any data entered the repository. Property tax amounts were adjusted by 3–6% so they can't be matched to public county records. Real loan terms stay out of the public repository; example loan files with the same monthly payments let anyone run the models.
- **No double counting.** Owner payouts from the property manager are rent minus fees, so net operating income is built from gross rent, fees, and expenses, and payouts are kept only for reconciling against the bank.
- **Estimated rows are labeled.** Months missing from the source exports were estimated from known payouts, the 10% management fee, policy premiums, and mortgage payments. Every estimated row is flagged, so it stays visible downstream.
- **Payee-to-property mapping.** Bank transactions without a property are assigned through a dbt seed with date ranges, so a payee can move from one house to another over time. A warning-level test tracks how many remain unassigned.
- **Tested.** 34 dbt tests cover keys, accepted values, relationships between facts and dimensions, unmapped categories, and the mortgage reconciliation.

## Interactive dashboard

<!-- Property Investment Tableau Public Visualization -->
<div class="row justify-content-center">
    <div class="col-12 mt-3 mt-md-0">
        <div class="tableau-container">
            <div class='tableauPlaceholder' id='viz1724290948396' style='position: relative'>
                <noscript>
                    <a href='#'><img alt='Portfolio overview' src='https://public.tableau.com/static/images/Pr/PropertyInvestmentBI/Dashboard3/1_rss.png' style='border: none' /></a>
                </noscript>
                <object class='tableauViz' style='display:none;'>
                    <param name='host_url' value='https%3A%2F%2Fpublic.tableau.com%2F' />
                    <param name='embed_code_version' value='3' />
                    <param name='site_root' value='' />
                    <param name='name' value='PropertyInvestmentBI/Dashboard3' />
                    <param name='tabs' value='no' />
                    <param name='toolbar' value='yes' />
                    <param name='static_image' value='https://public.tableau.com/static/images/Pr/PropertyInvestmentBI/Dashboard3/1.png' />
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
  <li>Choose a year in the <strong>Selected year</strong> dropdown to update the summary numbers and the house comparison</li>
  <li>Click a house's bar and choose <strong>See house details</strong> to open its breakdown: a waterfall from rent to cash flow, monthly operating expenses, and where each mortgage payment goes</li>
  <li>Use the <strong>Back</strong> button on the top right to return to dashboard homepage</li>
  <li>Hover over any bar or line for exact amounts</li>
</ul>

<style>
    .tableau-container {
        width: 100%;
        max-width: 100%;
        margin: 0 auto;
        overflow: hidden;
    }
    #viz1724290948396 {
        width: 1200px;           /* the dashboard's fixed size in Tableau */
        height: 927px;
        transform-origin: top left;
    }
</style>

<script type='text/javascript'>
    // The dashboard is a fixed 1200 x 927 in Tableau. Instead of cropping it,
    // shrink the whole thing to fit the page column (never enlarge it).
    var VIZ_W = 1200, VIZ_H = 927;

    function resizeViz() {
        var divElement = document.getElementById('viz1724290948396');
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
    var divElement = document.getElementById('viz1724290948396');
    divElement.parentNode.insertBefore(scriptElement, divElement);
</script>
