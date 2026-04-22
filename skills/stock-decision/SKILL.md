---
name: stock-decision
description: This skill should be used when the user asks for "investment decision", "should I buy", "bull or bear case", "what's the verdict on [stock]", "give me a decision", "这只股票怎么看", "要不要买", or "多空判断"
---

# Stock Decision Framework

Respond in the same language the user used.

## Step 1: Aggregate signals
Combine any available inputs the user has already shared:
- News sentiment
- Financial trend
- Capital flow
- Technicals (if mentioned)

## Step 2: Bull vs bear case
List top 3 bull signals and top 3 bear signals.

## Step 3: Risk assessment
- Macro risk (rates, geopolitics)
- Company-specific risk
- Positioning / sentiment risk

## Step 4: Verdict
**Verdict**: Bullish / Neutral / Bearish
**Confidence**: High / Medium / Low
**Key reasons**: [top 2-3]
**What to watch**: [1-2 upcoming catalysts or risks]
**Time horizon**: [short / mid / long term]

*This is structured analysis, not financial advice.*
