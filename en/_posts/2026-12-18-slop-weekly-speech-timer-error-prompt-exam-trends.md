---
title: "This week on Slop: a speech timer that measures your own pace, an error-message prompt that gives one fix at a time, and exam-trend charts"
description: "New on Slop in the third week of December: a speech script timer, a beginner's error-message prompt, and two updates from AllTests, a Korean exam-practice site, including its 31,068-question AI mock exam bank."
project: slop
ref: slop-weekly-speech-timer-error-prompt-exam-trends
kind: weekly
image: https://slop.ai.kr/og.png
---

Four new pieces went up on [Slop](https://slop.ai.kr/) this week: one runnable tool, one prompt, and two updates from AllTests, a site I build. As of today all four still have zero votes, so this post is both an introduction and a request to judge them.

## A speech timer that uses your own pace

The [speech script timer](https://slop.ai.kr/p/f454b005-bbf5-4e52-b853-cb73890a0eb3/) takes a pasted script and shows the total time plus a start time for every paragraph. Set a target length and it tells you roughly how many words to cut.

What sets it apart from a word counter is that it measures you. Read the first paragraph aloud, pressing the button before and after, and the whole script is recalculated at that pace. With a start time on each paragraph, you can tell mid-rehearsal whether you are running late.

The poster lists the weak points too. It counts words, so numbers like "2026" throw it off, and a pace taken from one paragraph cannot know that you speed up on stage. The starting value of 140 words per minute is just a number to begin with. The script is never stored, so closing the tab loses it.

## A prompt that explains errors one step at a time

[This prompt](https://slop.ai.kr/p/a5ace97c-2682-48b0-8c90-a06ed64123f2/) fixes the shape of the AI's answer: one sentence of meaning, one line to look at, one most common cause, one thing to try first, and one thing to paste if that fails. Lists of fixes are off limits, and so is inventing anything the message does not show.

I liked step 2. It makes the AI quote the line that matters, so over time you learn where to look in an error message. The post says it also works for printer errors and spreadsheet formulas, not just code.

The weak points are clear as well. The most common cause may not be yours, and experienced people will find it slow. The post also admits this is a template built from an idea, not the result of testing across many errors. That is why it needs verdicts from people who have tried it.

## AllTests: exam-trend tab and 30,000 questions

I posted these two myself. AllTests is a site for practising past papers from Korean civil service and licensing exams, and both posts are in Korean only. It now has an [exam-trend tab](https://slop.ai.kr/p/0955f49e-87ac-4c8e-b88b-5ca36dbae429/): pick a subject and you see each unit's share of past questions and how it changed over the last three years. For the grade 9 civil service Korean exam, 660 questions from 2014 to 2026 are split into 27 units, and logic and argument grew from 3% overall to 11% in the last three years. The units were assigned by an AI (Claude), so borderline questions may be filed differently.

The [AI mock exam bank](https://slop.ai.kr/p/6c956d25-2ebe-4b4f-990f-3a10a40d617d/) has reached 31,068 questions. A second AI that does not know the answer solves each question again, and only matching answers get in. Of the 8,414 questions made in this round, 49 were dropped at that step. Wrong questions may still have slipped through.

## Please judge

If you have a talk coming up, try the timer. If an error stopped you recently, try the prompt. Then tell us whether each is a ▲ gem or ▼ slop [on the judge page](https://slop.ai.kr/#/judge). And if you are preparing for one of these exams, I would like to know whether the trend charts match what you see.
