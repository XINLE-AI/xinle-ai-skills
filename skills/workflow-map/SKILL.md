---
name: workflow-map
description: Maps how one job really gets done, finds the waiting, the retyping and the returns, then decides which steps people keep and which go to AI. Use it when someone says "our process is a mess", "can we automate this?" or "it always gets stuck here".
---

# Workflow map

Reply in the language the user writes in.

## 1. Write down the last time
Ask the user to think of the last one they really finished.
List the steps in the order they happened, not how it is supposed to work.
One row per step, 6 to 15 rows. If there are more, split it into two maps.

| # | who | gets | does | hands over | hands-on | idle |

"hands-on" is time spent working. "idle" is time nobody touched it.
Write "?" for anything unknown. Do not guess a nice-looking number.

## 2. Add tags
- WAIT: waiting for a reply or a file
- COPY: typing the same data again
- BACK: handed over, then sent back

## 3. Decide who does it
For each step, start at question 1 and stop at the first yes:
1. Does it send something out, pay money or delete data? AI prepares, a person confirms.
2. Does it need someone on site, a talk or a signature? A person does it.
3. Can you write down what "right" looks like, and is there a good sample? AI does it, a person spot-checks.
4. None of these? A person does it and writes the standard down along the way.

## 4. Draw it
Use a Mermaid flowchart TD.
Square box: a person. Round box: AI. Diamond: a person confirms.
Put the tag after the step name.

## 5. Change one step only
Among the tagged steps, pick the one where "times per month x extra time" is biggest. Write:
- the new way to do it
- the time saved per month, with the sum shown
- what you would see if it got better
- how to go back to the old way
Leave everything else alone for now.
