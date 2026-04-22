---
name: daily-report
description: This skill should be used when the user asks to "generate daily report", "write market summary", "create today's report", "生成日报", "今日市场报告", or "帮我出一份今天的报告"
allowed-tools: WebSearch, WebFetch
---

# Daily Quantitative Research Report

Respond in the same language the user used.

## Step 0: Confirm watchlist

Default watchlist:
- US: NVDA, AMD, META, TSLA, GOOG
- HK: Tencent (0700.HK), Alibaba (9988.HK), SMIC (0981.HK), Meituan (3690.HK)

Ask the user: "I'll use the default watchlist above. Would you like to change or add any stocks?"
- If yes: update the list based on user response before continuing.
- If no: proceed with the defaults.

## Step 1: Gather data
Use WebSearch and WebFetch to collect:
- Today's top market-moving news (AI / macro / geopolitics)
- Price performance for each stock in the watchlist
- HK southbound capital flow (search: "港股通南向资金 今日")

## Step 2: Generate report

Structure:

**📌 Top Headlines** — 2-3 market-moving items with source links

**📊 Watchlist** — For each stock:
  - Price change %
  - Key news (if any)
  - Sentiment: 🟢 bullish / 🔴 bearish / ⚪ neutral

**💰 HK Capital Flow** — Direction + amount + affected sectors

**🌡 Market Sentiment** — Risk-on / Risk-off / Mixed + reason

**⚠️ Key Risks** — Top 2-3 for next session

**💡 Opportunities** — Any asymmetric setups worth watching

## Step 3: Optional Slack send
After outputting the report in the conversation, ask:
"Would you like me to send this to a Slack channel? If yes, provide the channel ID."
Only send if the user confirms and provides a channel ID.
