---
title: "alltests update: a page that gathers what other test-takers said, and a coffee button"
description: alltests.ai.kr now has a Test-taker Talk page that collects comments and reactions from every exam and question in one place. How it stays out of the way while you solve, plus a support button and email alerts for outages and new comments.
project: alltests
ref: alltests-talk-page-support
kind: dev
---

On [alltests](https://alltests.ai.kr/) you can leave a comment under a nickname on any exam, sitting or question, and tap a reaction: 😵 hard · 🤔 confusing · 😌 easy · 👍 good question · 🚨 answer looks wrong. But you only saw them after opening that question, so there was no way to see at a glance which questions tripped people up. This update adds a page that gathers them. As before, Claude Code did the work and I steered.

## The Test-taker Talk page

It opens from 💬 이야기 (Talk) in the top menu. You can filter by exam, and there are two tabs.

![The Test-taker Talk page: 17 exam chips and two tabs, latest talk and most-reacted questions](../../../../../assets/alltests/ko-12-talk-page.jpg)

- **Latest talk**: comments from every exam, sitting and question, newest first. Tap a question comment to open the question image and its other comments right there.
- **Most-reacted questions**: questions that drew the most reactions recently. Good for finding the ones everyone found confusing, or whose official answer people doubt.
- Short previews also appear on the home screen, the talk tab of each exam's page and the results screen. On the results screen it shows the questions in the paper you just took that others reacted to.

One rule shaped all of this: **nothing shows while you are solving.** The timed exam screen has no talk menu and no previews. In practice mode a question's talk opens only after you check the answer. Other people's reactions shouldn't become hints.

The backend is two new Supabase functions: `recent_comments`, which filters recent comments by exam, paper and device, and `hot_targets`, which counts the questions with the most reactions in a period. The screens reuse the existing question-image and talk components.

Nobody has posted yet, so the page is empty for now. Your first comment will show up here.

## A coffee support button

Past papers and explanations will stay free. If the site helped, there's now a button to buy me a coffee: under the stats on the home screen, on the results screen and at the bottom of every page. It goes to [Buy Me a Coffee](https://buymeacoffee.com/okeydokey), and support pays for more explanations, more papers and the servers.

![The home screen stats (17 exams, 2,750 papers, 71,836 questions, free) with a yellow support banner beneath, and the Test-taker Talk preview below that](../../../../../assets/alltests/ko-13-hub-coffee.jpg)

For the same reason there are only two Google ad spots: the bottom of each exam's page and the top of the results screen. The solving screen has none, and a spot with no ad filled stays hidden. AdSense is still reviewing the site.

## Email when something breaks

Running this alone, I worried I'd hear late that the site was down or an answer was wrong. So a GitHub Actions job checks every hour.

- It checks that the site, the question index file and the comment database respond. If not, it opens an "outage" issue, and closes it on its own once things recover.
- New comments, reports and 🚨 answer-looks-wrong reactions open a "talk alert" issue.
- The issues are assigned to me, so GitHub sends the email. No mail server or secret keys needed.

Take a paper at [alltests.ai.kr](https://alltests.ai.kr/), leave the first comment, and judge it gem or slop on [Slop](https://slop.ai.kr/#/p/05501232-1492-4a45-bca5-8f87f2cc607f).
