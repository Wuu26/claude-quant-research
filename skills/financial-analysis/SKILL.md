---
name: financial-analysis
description: This skill should be used when the user asks to "analyze earnings", "analyze financials", "review quarterly results", "what did the earnings show", "分析财报", "看一下这个财报", or "季报怎么样"
allowed-tools: WebSearch, WebFetch
---

# Financial Analysis

Respond in the same language the user used.

## Step 0: Get the data
- If the user has pasted earnings data, use it directly.
- Otherwise, use WebSearch to find the latest earnings report for the specified company.

## Step 1: Extract key metrics
- Revenue, net income, EPS, gross margin, operating cash flow

## Step 2: Compare vs expectations
- Beat / miss / in-line vs analyst consensus

## Step 3: Trend analysis
- YoY and QoQ for each metric
- Classify: accelerating / stable / decelerating

## Step 4: Risk flags
- Margin compression
- Guidance cut
- One-time items masking results

## Step 5: Output
**Key Numbers**: [table]
**vs Expectations**: [beat/miss detail]
**Trend**: [1 sentence]
**Risks**: [bullet list]
**Investment implication**: [1-2 sentences]
