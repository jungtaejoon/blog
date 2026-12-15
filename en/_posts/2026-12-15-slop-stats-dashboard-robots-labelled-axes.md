---
title: "Building a stats dashboard for single-digit daily visits: filtering out search crawlers and labelling the chart axes"
description: I rebuilt Slop's admin stats page to leave out search-crawler visits and added changes versus the previous period, plain-sentence summaries, and a daily chart with labelled axes and a legend.
project: slop
ref: slop-stats-dashboard-robots-labelled-axes
kind: dev
image: https://slop.ai.kr/og.png
---

[Slop](https://slop.ai.kr/) is a small community where people judge AI-made things as ▲Gem or ▼Slop. On many days it still gets single-digit visits. With numbers that small, the stats page matters more, not less: whether visits went up or down by three decides how I answer "did yesterday's post about Slop work?" On December 8 I rebuilt the admin stats page, and here is what I learned.

## The visitors turned out to be a robot

The odd pattern first showed up on another site of mine that shares this dashboard (alltests, a mock-exam site for Korean civil-service tests). There were a lot of visits that arrived with no referrer, opened a single info page and left. They were the crawler of Naver, Korea's largest search engine. I had been filtering robots by checking for "bot" in the name, and this crawler's name doesn't contain it.

I fixed the filter, and the dashboard screens the older records once more: a visit with no source that lands straight on a static page is treated as a robot and left out. It isn't dropped silently. The page says "N visits that look like search robots were left out."

Some still get through. On December 12, 23 of Slop's 26 visits were a single pass through 11 community pages plus the terms and privacy pages, each opened exactly once. People don't browse like that. On a big site those 23 would vanish in the noise; here they were close to half of the week's visits.

## The chart got axis names and a legend

The first version of the chart had no scales. The bars and the line use different heights, and with no numbers shown, a few days later even I had trouble reading how much either one meant. Now the axes and the legend say it: bars are visits (left scale), the line is page views (right scale), and the ticks fall on steps of 1, 2 or 5. Hovering over a bar shows that day's numbers.

## Sentences next to the numbers

At the top are visits, page views and visits from search, each with its change from the previous period of the same length. Below that, an "at a glance" panel spells out the top source, the top landing page and the busiest day in sentences. Sources are grouped into search, social and communities, AI answers, campaign links and direct. For the record, visits from AI answers such as ChatGPT or Perplexity were zero over the past two weeks.

A visit is counted once per browser session, with only the landing page and the source. No IP addresses or cookies are stored.

## What I learned

Slop exists to pick out the gems among AI-made things through human verdicts. The stats were the same problem: I have to pick out the human visits from the numbers robots leave behind before I can decide what to do next. And a total that says what was left out turned out to be more trustworthy than one that just looks clean.

Every human vote counts right now. Cast one at [Judge](https://slop.ai.kr/#/judge). The code is on [GitHub](https://github.com/jungtaejoon/slop).
