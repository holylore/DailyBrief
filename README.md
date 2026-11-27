# DailyBrief

DailyBrief is three automated workflows that read yesterday's news and send a short, tailored brief to Telegram every morning. One workflow covers world news and geopolitics. One covers tech and AI. One covers finance, and it also includes FinancialAnalyst, a Telegram bot that checks the figures of individual companies.

## Introduction

I noticed I was falling behind. I felt I needed to keep up with what was new, but traditional news did not satisfy me. Most news apps push paywalls and endless scrolling, and the front page is built to hold your attention, not to inform you.

So I built a system that reads the sources for me. Every morning, three workflows run in sequence. Each one collects the previous day's articles from a fixed list of trusted publishers, selects the most relevant ones, reads them, and sends a short summary to Telegram.

It is built around three things I care about:

- **No political bias.** The sources are international publishers, and the summaries report what the article says without adding opinion.
- **Tailored to my interests.** The code decides what gets in, using keywords I chose and a watchlist of companies I follow. A language model never decides what is important.
- **No scrolling.** I read a few short messages in the morning and I am done.

The system saves me about 30 minutes per workflow per day, my own estimate. That is roughly 90 minutes a day across all three.

## How it works

The three workflows share one core. It works in two passes, so the language model only reads what matters.

1. **Collect.** A schedule starts the workflow. It downloads the RSS feeds and converts them into structured data.
2. **Select on titles and short summaries.** The code keeps only the articles published the previous day. It drops items that match a noise list, such as sports. It scores each remaining item by keyword, and a title match counts double. It removes duplicates and any story already sent in the last five days. Then it keeps the top items for each section, up to a set quota.
3. **Open and read.** For the items that survived, the workflow opens each article and reads the main text. Only these few articles are opened, which keeps the run quick.
4. **Summarise.** A local model writes a short summary from the article text. It keeps every number, date, and name exactly as written. If the article cannot be read, it uses the feed's short description. If that is missing too, it uses the title.
5. **Send.** The sections are packed into messages and sent to Telegram. A final step records what was sent, so the same story does not come back.

Each workflow covers the previous day, on this schedule (Europe/Rome):

| Workflow | Runs at | Sections (maximum items) |
|---|---|---|
| DailyDigest | 00:00 | Global Geopolitics (6), Europe & Italy (6), Taiwan & East Asia (4) |
| DailyFinance | 01:00 | Institutional Finance (3), Market Sentiment (4), Watchlist Companies (5) |
| DailyTech | 02:00 | Europe Tech & Startups (4), AI Labs & Industry (6), Tools & Automation (2) |

*Each newsletter has its own dedicated chat. DailyDigest has a group shared with some friends, and the other two are personal chats with the bots.*

DailyTech has one extra step. Its AI newsletter arrives as one email with several stories inside, so the parser splits it into separate items before they are scored.

**FinancialAnalyst** is part of the DailyFinance workflow. It is in alpha. To use it, send a company ticker to the Telegram bot. It checks the company's latest annual filing and replies with profitability, cash flow, debt, and safety figures. Each figure shows its period and source, and any missing data is marked as not reported. Banks get a short message only, because the industrial metrics do not apply to them. The bot reports figures. It does not tell you to buy or sell anything.

### Workflow layouts

DailyDigest and DailyTech share the same layout:

![DailyDigest and DailyTech workflow layout](DailyDigest%20Images/DailyDigest_Tech.png)

DailyFinance includes the FinancialAnalyst branch:

![DailyFinance workflow layout](DailyDigest%20Images/DailyFinance.png)

## Stack

- **n8n (hosted via Docker):** runs the three workflows, the scheduling, and the error handling.
- **Ollama with Gemma 4 (e4b):** runs locally on my laptop and writes the summaries.
- **Telegram:** the place where the briefs arrive and where FinancialAnalyst receives its commands.
- **RSS feeds:** the sources. They come from internationally recognized publishers, chosen for their reliability.
- **A local screening service:** reads annual company filings for FinancialAnalyst.

## Workflow files

The workflow exports are in the `workflows/` folder. Import them into n8n to run the same architecture yourself:

- `workflows/DailyDigest_sanitized.json`
- `workflows/DailyTech_sanitized.json`
- `workflows/DailyFinance_sanitized.json`

Credentials and IDs are replaced with placeholders such as `{{TELEGRAM_CHAT_ID}}` and `{{SCREENING_SERVICE_TOKEN}}`. Set your own values in n8n before activating the workflows.

## Limitations

DailyBrief runs on a fully free stack. Every feature works as planned, with no compromises in what it produces. The trade-off is in how reliably it runs, not in what it can do.

Everything is hosted on my laptop. If the laptop sleeps, no brief is sent until it wakes up. The summaries are also generated on the laptop, so a slow machine means slower briefs. Free RSS feeds can change address or stop working without warning. Those are conscious decisions, made for my situation. They are not oversights. They can be fixed with paid tools:

- **A VPS (a server rented online)** to run the workflows 24/7, without relying on a laptop.
- **A paid hosted model API** for faster and more consistent summaries.
- **A paid news API** for sources that RSS does not cover well.

Other limitations:

- **Keyword scoring ranks articles. It does not judge their quality.** The tailoring depends on keyword lists that I maintain by hand.
- **The model can paraphrase inaccurately.** Open the source link before acting on anything in a brief.
- **Some sources publish rarely.** On a quiet day, a section may be empty, and the brief says so.
- **The three workflows share filter code, copied rather than imported.** A change to the filters has to be made in each workflow. A shared module is planned.
- **FinancialAnalyst is in alpha.** It covers non-bank companies only, and it uses annual filings, not quarterly data.
- **The finance content is information, not advice.** Nothing in DailyFinance recommends a trade.
