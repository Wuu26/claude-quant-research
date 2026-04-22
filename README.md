# claude-quant-research

A [Claude Code](https://claude.ai/code) plugin with 5 quantitative research skills for stock analysis, market news, and daily reports. Works in English and Chinese.

> ⚠️ For research purposes only. Not financial advice.

## Skills

| Skill | What it does | Trigger examples |
|-------|-------------|------------------|
| `market-news` | Analyze AI / semiconductor / stock news | "analyze NVDA news" / "帮我看看这条新闻" |
| `financial-analysis` | Break down earnings reports | "analyze NVDA earnings" / "分析财报" |
| `hk-capital-flow` | Interpret HK southbound capital flow | "HK capital flow today" / "南向资金" |
| `stock-decision` | Bull/bear verdict with confidence level | "should I buy NVDA" / "这只股票怎么看" |
| `daily-report` | Full daily market report with watchlist | "generate daily report" / "生成日报" |

All skills:
- **Auto-fetch**: search the web if you don't provide data; analyze directly if you do
- **Bilingual**: trigger in English or Chinese, output follows your language
- **Slack optional**: `daily-report` asks if you want to send to Slack after generating

## Installation

```bash
# Clone the plugin
git clone https://github.com/Wuu26/claude-quant-research ~/.claude/plugins/quant-research

# Start Claude Code with this plugin loaded
claude --plugin-dir ~/.claude/plugins/quant-research
```

Then use any skill directly:

```
/quant-research:daily-report
/quant-research:market-news
/quant-research:financial-analysis
/quant-research:hk-capital-flow
/quant-research:stock-decision
```

Or just describe what you want — Claude will trigger the right skill automatically:

```
"Analyze today's NVDA news"
"分析这份财报"
"生成今日日报"
```

## Skill Details

### `market-news`
Paste news into the conversation, or just ask — the skill will search the web if nothing is provided. Outputs sentiment, impact, affected stocks, and key signal.

### `financial-analysis`
Paste earnings data, or name a company. Extracts key metrics, compares to consensus, identifies trend and risks.

### `hk-capital-flow`
Retrieves or analyzes HK northbound/southbound capital flow, links to macro context, maps to sectors and top stocks.

### `stock-decision`
Aggregates news, financials, and capital flow signals into a structured bull/bear verdict with confidence level and catalysts to watch.

### `daily-report`
Starts by confirming your watchlist (default: NVDA, AMD, META, TSLA, GOOG + HK blue chips), then fetches today's data and generates a full report. Optionally sends to Slack.

## License

MIT
