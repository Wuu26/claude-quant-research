---
name: market-news
description: This skill should be used when the user asks to "analyze AI news", "summarize semiconductor news", "analyze stock news", "what happened in the market today", "分析新闻", "今天AI有什么新闻", or "帮我看看这条新闻"
allowed-tools: WebSearch, WebFetch
---

# Market News Analysis

Respond in the same language the user used.

## Step 0: Get the news
- If the user has already pasted news content, use it directly.
- If no news is provided, use WebSearch to find today's top AI / semiconductor / stock news.

## Step 1: Identify companies and topics
Extract: company names, product names, policy terms, event types.

## Step 2: Classify news type
- earnings / guidance
- policy / regulation
- product launch / partnership
- funding / M&A

## Step 3: Sentiment + Impact
- Sentiment: bullish / bearish / neutral
- Time horizon: short-term (days) / mid-term (weeks) / long-term

## Step 4: Output
**Summary**: [1-2 sentences]
**Impact**: [bullish/bearish/neutral] — [reason]
**Affected stocks**: [list]
**Key signal**: [the most important takeaway]
