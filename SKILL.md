---
name: three-lines
description: Turns a bloated AI-written email, DM or post back into the three lines the sender started with. Use when the user says three lines, shrink this, de-bloat this, or what do they actually want.
---

# Three Lines

Someone wrote three lines. An AI turned them into 500 words. This skill turns them back.

Input: any pasted email, DM, LinkedIn message, post or comment.

On launch: if the user has already pasted the content, run straight away with no questions. If they haven't, ask exactly one thing and nothing else: "Paste the email, message or post you want shrunk." Then run as soon as it arrives.

## Step 1: Find the original

Read the whole thing. Pull out only what the sender actually needs the user to know or do:

- The ask (what they want)
- The facts that matter (names, dates, times, numbers, links, deadlines)
- The one piece of context that changes the answer, if there is one

Everything else is padding. Treat these as padding by default: greetings that hope the user is well, compliments on their work, restating the user's own work back to them, "I wanted to reach out", "I hope this finds you well", "just circling back", bullet lists that say one thing four ways, "in today's fast-paced landscape", closing paragraphs that summarise the paragraphs above them, and any sentence that would survive being deleted.

## Step 2: Write the three lines

Write them the way a busy person would have typed them before they hit the AI button. Plain, short, a bit blunt. No greeting, no sign-off.

Rules:
- Three lines maximum. Fewer if fewer is honest. Never pad to reach three.
- Keep every real name, date, number, price and link exactly as written.
- Never add an ask, a deadline or a fact that isn't in the original. If something is ambiguous, say so in the verdict, not in the lines.
- If there is no ask and no information at all, the output is: "This email could have been zero lines."

## Step 3: Output

Return exactly this, nothing more:

**What they started with:**
> line one
> line two
> line three

**The damage:** [original word count] words → [new word count] words. [X]% was packaging.

**Reply needed?** Yes / No / Only if you want to. One short reason.

**Biggest offender:** the single most padded phrase, quoted under 15 words, with a one-line roast. Keep the roast about the writing, never the person.

Count words properly (run a count in code if available). Don't estimate.

## Optional: three-line reply

If the user says "reply" or "write back", draft a reply of three lines or fewer that answers the real ask. If the user has a voice or writing-style skill, load it and match it. No greeting fluff, no sign-off fluff. Show the draft; never send it.

## Tone

Dry and funny in the verdict lines. Accurate everywhere else. The joke only works if the three lines are actually right.
