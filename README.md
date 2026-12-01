# Lead Enrichment & Outreach Pipeline

## Problem Statement

Cold email outreach requires verified professional email addresses of relevant decision-makers across target companies.

Finding and verifying these emails manually is time-consuming. Relying on a single data provider can result in incomplete coverage, while running multiple providers for every lead increases enrichment costs.

The challenge is to find verified email addresses at scale while minimizing enrichment costs and unnecessary API calls.

## Solution

A Clay-based automated lead enrichment pipeline that identifies company decision-makers and finds verified email addresses using a multi-provider waterfall enrichment approach.

The workflow moves to the next provider only when the previous method fails to return a usable email, avoiding unnecessary enrichment costs.

## Workflow Architecture

![Lead Enrichment Workflow](lead-enrichment-workflow.png)

## Input

- Company website URL
- Existing email address (optional)

## Output

- Decision-maker name, where identified
- Verified email address
- Outreach-ready contact data

## How It Works

### 1. Initial Email Validation

If an email address is provided, LeadMagic validates it.

- Valid: Skip further enrichment.
- Invalid or missing: Proceed to decision-maker identification.

### 2. Decision-Maker Identification

- Perform a Google search using the Serper API.
- Extract the top five organic search results.
- Use OpenAI to identify the company owner from the search results.

### 3. Waterfall Email Enrichment

Attempt email discovery through the following providers in sequence:

| Priority | Provider | Purpose |
|----------|----------|---------|
| 1 | Prospeo | Professional email discovery |
| 2 | LeadMagic | Alternative email lookup |
| 3 | ZenRows | Extract emails from the company website |
| 4 | Apollo | Contact database lookup |
| 5 | Claygent | AI-powered web research |

Each subsequent provider is triggered only if the previous method fails to return a usable email.

### 4. Email Verification

Validate discovered email addresses before accepting them for outreach.

If no valid email is found after all enrichment attempts, the lead remains unresolved.

### 5. Campaign Handoff

Prepare verified contacts for outbound email campaigns through Smartlead.

## Tech Stack

| Tool | Responsibility |
|------|---------------|
| Clay | Workflow orchestration and conditional execution |
| Serper.dev | Google Search API |
| OpenAI | Decision-maker identification |
| Prospeo | Email discovery |
| LeadMagic | Email discovery and validation |
| ZenRows | Website scraping |
| Apollo | Contact database lookup |
| Claygent | AI-powered fallback research |
| Smartlead | Cold email campaign management |

## Design Principles

- Improve email discovery coverage through multiple data sources.
- Stop enrichment once a suitable email is found.
- Minimize unnecessary API calls and credit consumption.
- Prevent unverified email addresses from entering outreach campaigns.
- Reserve deeper AI-powered research for unresolved leads.

## Current Limitations

- Decision-maker identification currently focuses on company owners.
- Email verification does not guarantee decision-maker ownership or email deliverability.
- Automated email personalization is not implemented.
- Smartlead account connection is pending.
- Enrichment coverage and cost savings have not been benchmarked.

## Future Improvements

- Configurable target personas based on job titles and seniority.
- Secondary email verification for uncertain results.
- AI-powered email personalization.
- Provider-level cost and performance tracking.
- Fully automated campaign enrollment.

## Live Workflow

[View Clay Workflow](https://app.clay.com/shared-workbook/share_0to85wlxVkbDPseXaKs)
