---
name: explain-from-zero
description: Explain something technical to a person who is new to it, starting from what is actually being done and using no term before it has been introduced. Use whenever the user says an explanation did not land ("those words mean nothing to me", "explain it like I'm new", "from first principles", "in plain English", "what does X even mean"), asks what a word means for the second time in a row, or asks you to teach them something they have just struggled with.
---

# Explain from zero

The reader is intelligent and is missing the vocabulary. An explanation fails for them when it is built from words they were never given, however correct and well organised it is. Write so that every sentence rests only on what the sentences before it said.

## When to restart rather than patch

If the reader asks what one word means, define it. If they ask a second time, or ask what a word means "in that sentence", stop defining words one at a time. The problem is no longer the word: they are missing the picture the words belong to. Start again from the beginning with the steps below.

## How to write it

1. **Tell what is being done, in the order it happens.** Begin with something the reader already owns or has seen, such as their product, their file or their screen, and walk forward one event at a time until you reach the thing they asked about. A sequence of events needs no prior vocabulary. A summary of lessons, a framework or a table of categories does, so leave those out.

2. **Describe the thing first, then give it its name.** Write "A proposed edit is called a PR", not "A PR is a proposed edit". The reader then meets each name already knowing what it refers to. Give a name only to things you will mention again or that the reader will see on their screen.

3. **Say what a thing is for, in terms of what it does.** "A program runs all day on your Mac. It watches the board and starts an agent for each card" works. "The worker is a daemon that polls the board" does not, because it explains one unknown word with two more.

4. **Check every noun before sending.** Read the draft and stop at each technical word. If nothing earlier in this same answer introduced it, either introduce it where it stands or remove it. Words from earlier answers in the conversation do not count: the reader told you those did not land.

5. **Use their real case.** Keep the actual names, numbers and times from the situation ("about 10 minutes", "500 times", the real name of the draft). An invented analogy gives the reader a second thing to learn and then map back.

6. **End at their question.** The walk should arrive at the exact point that confused them, and say plainly how the story explains it. Then stop. Leave out everything they do not need to get there, even when it is true and related.

7. **One fact per sentence, short sentences, and group the steps under a few plain headings** that name what the group covers ("Who starts the agents", "Why yesterday's fix did nothing").

## Example

The reader asked why a fix made yesterday had no effect, and had already asked what "branch" meant.

Fails, because it rests on "git", "history", "merged" and "main":

> A branch is a separate copy of the code's history in git. The fix is on the `faster-tests` branch and has not been merged into `main`, so the workers don't have it.

Works:

> The worker is made of code files. The official copy of them lives on a website, GitHub, and is named `main`. The running worker keeps itself in step with that official copy.
>
> Yesterday's fix was written in a draft copy, kept separate so the official copy stays untouched until someone approves it. A draft copy like that is called a branch; this one is named `faster-tests`.
>
> The draft was never made official. The running worker never received it, so today's agents behaved as before.

## After it lands

Do not test the reader or add a recap. If they follow up using the new words correctly, continue at that level and keep introducing each further term the same way.
