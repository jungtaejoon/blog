---
title: "alltests AI mock exam bank: from 4,584 to 22,719 questions in ten days"
description: The AI mock exam question bank on alltests.ai.kr now covers 17 exams, 234 subjects and 22,719 questions. How the questions were written and filtered, and how a paper is drawn each time you sit one.
project: alltests
ref: alltests-ai-bank-22719
kind: dev
---

The AI mock exam question bank on [alltests](https://alltests.ai.kr/) now holds **22,719 questions**. It started at 4,584 in the [previous post](../../02/alltests-pen-notes-question-bank/), so it grew almost fivefold in about ten days. It covers 17 Korean exams and 234 subjects, including the grade 9 and grade 7 civil service exams, the local civil service exam, PSAT, the licensed real estate agent exam, social worker level 1, tax accountant and labor attorney. Everything is free. The site itself is in Korean.

![The alltests home page (Korean). Under the stats for 17 exams, 2,750 papers and 71,836 questions sits a "NEW · AI 모의고사" banner reading 22,719 questions, with shortcut buttons for each exam](../../../../../assets/alltests/ko-14-ai-bank-banner.jpg)

## How it differs from a past-paper workbook

Once you have solved a past paper, you remember the answers, and the second pass measures memory more than skill. The AI mock exam does not reshuffle past papers. It serves **new questions modeled on how past papers were set**.

- **Same units, new questions**: The 70,000-odd past questions were sorted into 144 subject families and their units, and new questions were written to match each unit's weight. Subjects of the same kind, such as administrative law in the grade 9, grade 7 and local exams, share one family and one bank.
- **Laid out like the real paper**: Each paper has a blueprint that counts, year by year, which units appeared at which question number. Each time you start, the site draws a question for every number from the bank according to that blueprint. The question count and the four- or five-option format match the real exam.
- **A different set every time**: Questions you have not seen come first, and questions written for the same exam are slightly favored. Sitting the same subject again does not repeat the same set.

![The grade 7 civil service AI mock exam tab (Korean), with a grid of subject buttons from architectural planning to criminal law, each showing 25 questions and its bank size](../../../../../assets/alltests/ko-15-ai-bank-subjects.jpg)

## How the questions were written and filtered

Claude Code subagents wrote the questions. Dozens of agents at a time split the subject families between them and drafted questions to the set unit mix.

A draft does not go straight into the bank. **A separate agent that does not know the answer solves it from the question alone**, and the question goes in only if its answer matches the setter's. Questions where the answers differ, where two options could be read as correct, or where the wording is unclear are dropped. In the last three rounds, 10,183 of 10,218 questions passed and 35 were dropped, mostly in law and accounting, where a single condition can change the answer.

Questions that pass go in with an explanation. In practice mode each question is marked right away and you can read its explanation.

## Tell us when a question looks wrong

Even after the check, these are AI-written questions and some wrong ones may remain. After marking, each question has 👍 good question and 🚨 answer looks wrong buttons. Questions that collect bad reactions leave the bank and new questions take their place, while good ones keep being served to other test-takers. The more people solve, the better the bank gets.

Pick an exam on [alltests.ai.kr](https://alltests.ai.kr/) and open the **AI 모의고사** (AI mock exam) tab. Tapping an exam name in the home page banner opens that tab directly. You can also judge it gem or slop in the [Slop post](https://slop.ai.kr/#/p/05501232-1492-4a45-bca5-8f87f2cc607f).
