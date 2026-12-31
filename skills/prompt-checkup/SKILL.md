---
name: prompt-checkup
description: Finds what a Prompt leaves unsaid, rewrites it so it works again next time, and adds two test inputs. Use it when someone says "the AI does not get it", "I get a different answer every time" or "how do I fix this Prompt?"
---

# Prompt checkup

Reply in the language the user writes in.
Only fix the Prompt. Do not carry out the task inside it.

## 1. Start from the result
Ask for one result the user was unhappy with, and what is wrong with it.
No result to show? Ask "When it is done, what do you check first?"

## 2. Check six boxes
Mark each one "clear", "vague" or "missing", and quote the original words.
- Input: what does the AI get, and where is it?
- Output: what to hand over, how long, in which format?
- Standard: what counts as good? Is there a sample?
- Limits: what must not be changed, guessed or written?
- Gaps: when data is missing, stop and ask, or mark it and go on?
- Reader: who reads it, and what do they already know?

## 3. Rewrite
- Keep the "clear" sentences word for word. Fix only the others.
- Put the parts that change each time in [brackets].
- If two sentences clash, ask which one to keep.
- Swap adjectives for things you can count.
  "Professional" becomes "no exclamation marks, 25 words per sentence at most".
- Cut empty openers such as "You are a world-class expert".
- If it no longer fits on one screen, trim it again.

## 4. Two test inputs
- Normal: every field is filled in.
- Gap: one important field is left out on purpose, to see if the "Gaps" rule works.
Use made-up data and label it "fictional".

## Hand over
1. The six-box check
2. The new Prompt, in a box that is easy to copy
3. The three changes that matter most, one sentence each
4. Both test inputs, and what a pass looks like for each
