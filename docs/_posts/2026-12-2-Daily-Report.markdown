---
layout: post
title:  "Daily Report"
date:   2026-12-02 10:25:00 -0600
categories: AI
---

## Why have a daily report?
When some people wake up and immediately scroll through social media, consuming content that is not relevant to their lives, I start with a daily report instead. The report uses AI to summarize emails, news in sectors I care about such as technology, and activity in the stock market. It also provides a to-do list, which I plan to expand until it can hold all of my tasks.

The goal is not to create more information to read. It is to replace several separate sources with a small, organized briefing. I want to know what changed, why it matters, and what action it requires. A news headline is less useful without context, and an email is not important just because it arrived in my inbox.

Here is a sample of the report for Dec 2nd:

<iframe
  src="{{ '/assets/pdfs/Daily-Report-Demo-Final.pdf' | relative_url }}"
  title="Daily Report demo PDF"
  width="100%"
  height="700">
  <p>Your browser does not support embedded PDFs. <a href="{{ '/assets/pdfs/Daily-Report-Demo-Final.pdf' | relative_url }}">Open the Daily Report demo PDF</a>.</p>
</iframe>

## What the report contains

The report can be divided into sections that serve different purposes:

- **Email summaries:** Important messages, requests, deadlines, and follow-ups are condensed into a short list. Low-priority messages can be omitted or placed at the bottom.
- **Technology news:** Articles are grouped around companies, products, and developments that are relevant to the sectors I follow.
- **Market information:** The report summarizes relevant market movements and news for stocks I am watching or actively trading.
- **Tasks:** It produces a clear list of items that need attention, ideally with due dates and a recommended order.

The details that need to be accurate should remain separate from the parts that can be summarized. For example, a summary can explain that a stock moved, but the report should preserve its source and show the underlying number rather than asking the reader to trust a model-generated description.

## How it could work

A daily-report system could collect source material, organize it, ask an AI model to summarize it, and present the result in a consistent format. Keeping those steps separate is important. It makes it easier to determine whether a problem came from collection, summarization, or formatting.

The system should also distinguish confirmed information from interpretation. A headline or email is source material, while "this may affect sales" is an AI-generated interpretation. Labeling that difference prevents summaries from turning assumptions into facts.

The AI output should be checked for three kinds of errors: facts that are unsupported, details that came from the wrong source, and conclusions that are more confident than the available evidence. Repeating the same source names or links in the final report can make that review much easier.

## Why I use Claude

Different AI models have different strengths, and I chose Claude for this project. Its ability to follow instructions, summarize large amounts of text, and organize an answer into a clear structure made it a good fit for converting mixed sources into a readable report.

The model is still only one component of the system. A useful report depends on accurate collection, good source selection, and a format that is easy to scan. The AI can help draft and organize the briefing, but it should not have the final word on which facts are important or what action should be taken.

## Privacy and reliability

Email may contain private information, and financial sources may include information that should not be shared widely. Before the report processes data, I use only the minimum access required and avoid placing passwords or sensitive credentials into prompts. The reports should also be stored in a location with appropriate permissions.

AI summaries should be treated as drafts and not trusted as fact until  verified. Before acting on a reported deadline, trade-related news, or a market claim, it is smart to check the original source. This is especially important for fast-changing information, where a summary can remain plausible after the underlying event has already changed.

## Future additions

I plan to add a dashboard that keeps the report visible on my second monitor. Important updates would be easy to notice without opening several applications or repeatedly checking the same sources.

The dashboard could highlight:

- Tasks with the nearest deadlines
- Messages that need a response
- New developments in technologies or industries I follow
- Price alerts or significant news about stocks I am actively trading
- Short summaries with links to the original sources

I also want to move the task list beyond a static set of sample items. It should support priorities, dates, recurring tasks, project groups, and completed items. Ideally, the system would suggest an order for the day while clearly separating a recommendation from a fixed schedule.

For swing trading, timely and accurate news is especially important. A stock I am trading may react to earnings, regulatory changes, product announcements, or developments affecting the broader industry. The dashboard can help surface those updates, but it cannot replace independent research or make the trading decision for me.

## The direction

The daily report will be most valuable if it remains calm and selective. It should summarize enough information to prepare for the day, provide a clear starting point for work, and connect important claims to their sources. Over time, the goal is for it to become a consistent routine that saves attention rather than simply adding another dashboard to monitor.
