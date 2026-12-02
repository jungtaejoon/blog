---
title: "alltests update: write on the exam with a tablet pen, and AI mock exams from a question bank"
description: alltests.ai.kr now lets you annotate questions with a tablet pen and flag questions for review, and its AI mock exams now draw from a bank of 4,584 questions across 233 subjects. How the browser tells a pen from a finger, and how 70,000 past questions became an exam blueprint.
project: alltests
ref: alltests-pen-notes-question-bank
kind: dev
---

[alltests](https://alltests.ai.kr/) got three new things: pen notes on the exam paper, flagging questions to review later, and AI mock exams rebuilt around a question bank. As before, Claude Code did the work and I steered.

## Pen notes on the exam paper

Many people solve on paper by underlining clues and striking out wrong choices. Now you can do the same on an iPad or Galaxy Tab, in the plain browser, with no app to install.

![Question 2 of the 2025 national grade-9 Korean history paper with a clue highlighted, red underlines, choice ① circled and the other choices struck through](../../../../../assets/alltests/ko-9-pen-ink.jpg)

- **Pen writes, finger scrolls**: Pointer Events tell the page whether input comes from a pen or a finger (`pointerType`). Only the pen draws and fingers scroll as usual, so resting your palm on the screen leaves no marks. Stroke width follows pen pressure.
- **Tools**: black, red and blue pens, highlighter, eraser, undo and clear. With an S Pen, holding the side button turns the pen into an eraser.
- **Tap with the pen to pick a choice**: a pen touch that barely moves leaves no mark and presses whatever is under it. A stroke that crosses a choice doesn't change your answer.
- **No pen?** Turn on "write with finger or mouse".
- **Saved**: notes are kept per question on the device, so they're still there when you come back to a question or open it on the results page.

Two things were fiddly. The first was scrolling. iPad Safari scrolls the page even while you draw with the Pencil, so the page cancels the default only for touches whose `touchType` is `stylus`. Android Chrome doesn't report that reliably, so there the page cancels while a pen pointer is down. This works because pointer events arrive before touch events. The second was screen size. Coordinates saved in pixels drift off the text when you rotate the tablet, so they're saved in units where the question's width is 1000. An underline drawn on a desktop stays under the same words at phone width.

Taking screenshots on the live site turned up one more bug. To swallow the click the browser adds at the end of a pen stroke, every click was swallowed for half a second, including a mouse click on a choice right after drawing. Now only a click from the same kind of pointer that just drew is swallowed.

## Flag for review

Press ⚑ while solving and the question joins "flagged questions" on the history tab. You can retake just those, and toggle flags from the results page too.

![The flagged-questions card at the top of the history tab, holding two Korean history questions, with a button to retake them](../../../../../assets/alltests/ko-10-marked.jpg)

## AI mock exams from a question bank

The first AI mock exams generated one full paper at a time and reused that set. The new direction was: don't tie it to a question count. Keep piling questions into a bank, and each time someone sits a mock exam, draw from the bank in a way that fits that exam's pattern.

![The AI mock exam tab for the grade-9 civil service exam: every subject from Korean to criminal procedure, each showing 20 questions and how many are in its bank](../../../../../assets/alltests/ko-11-ai-bank.jpg)

1. **Classify 70,000 past questions by topic**: similar subjects were grouped into families across exams. For example, grade-9 administrative law and the grade-7 and local-government versions form one family. That gave 154 families. Each family got a topic list, and all 71,636 past questions were tagged with a topic. This ran on Claude Code subagents, not the API.
2. **Exam blueprint**: for each paper, count which topics appear at each question number across the years and turn that into weights. A little weight from neighbouring numbers and the overall mix is blended in, so subjects with few past papers don't lock onto a single topic.
3. **Fill the bank**: new questions are written to match each family's topic mix. A separate agent that doesn't know the answer solves each one, and a question goes in only if the answers agree. Questions whose answers split or whose wording was ambiguous were dropped. The bank now holds 4,584 questions across 233 subjects.
4. **Draw a paper**: when you start, the browser picks a topic for each number from the blueprint and draws a question from that family's bank. Questions you haven't seen come first, and questions written for the same exam are a bit more likely. Every sitting is a different set.

One snag: a paper never mixes four-choice and five-choice questions, but the step that filled the bank counted a family as one pool. So 26 subjects stayed locked even though their families had plenty of questions. The fill step now takes a choice count, and 199 more questions filled the gap.

## Also

- 1,967 figures in the grade-7 and grade-9 papers were re-cropped. Agents compared each new automatic crop side by side with the old one and set the rectangle by hand when both were bad. 51 grade-7 text questions were corrected against the original papers.
- "Explanations 100%" now shows only when every question really has one. Before, anything over 99.5% rounded up to 100%.

Try a paper with a tablet pen at [alltests.ai.kr](https://alltests.ai.kr/), and judge it gem or slop on [Slop](https://slop.ai.kr/#/p/05501232-1492-4a45-bca5-8f87f2cc607f).
