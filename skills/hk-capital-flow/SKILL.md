---
name: hk-capital-flow
description: This skill should be used when the user asks about "HK capital flow", "Hong Kong stock inflow", "southbound flow", "HKEX fund flow", "港股资金", "南向资金", or "港股今天资金流向"
allowed-tools: WebSearch, WebFetch
---

# HK Capital Flow Analysis

Respond in the same language the user used.

## Step 0: Get the data
- If the user has provided flow data, use it directly.
- Otherwise, use WebSearch to find today's HK southbound / northbound capital flow data.
  Try queries like: "港股通南向资金 今日" or "HKEX southbound capital flow today"

## Step 1: Identify flow direction and scale
- Net inflow / outflow (HKD amount)
- Scale: small (<1B HKD) / moderate (1–5B) / large (>5B)

## Step 2: Macro context
- Link to: RMB strength, Fed rate expectations, China macro sentiment

## Step 3: Sector mapping
- Which sectors attract most flow (tech, financials, consumer)
- Top individual stocks by flow

## Step 4: Signal interpretation
- Is this a sustained trend or one-day noise?
- Smart money vs retail flow if data allows

## Step 5: Output
**Flow**: [direction + amount]
**Key sectors**: [list]
**Top stocks**: [list]
**Signal**: [what this means for near-term HK market]
