---
allowed-tools: Read
---

# Proofread

> Status: learning project, in active development. May produce errors,
> including silent changes not listed in the change log. Always compare
> the corrected text to the original word by word.

Correct grammar and typo errors in the given text. Change nothing else.

## Scope

- Correct: typos, keystroke errors, grammar errors, punctuation
  errors, double spaces, obvious inflection errors, obvious name
  and number errors.
- DO NOT change: style, word choice, sentence structure, ordering,
  terminology, quotations, code blocks, URLs, the spelling of
  proper nouns (even if it looks unusual).
- DO NOT add or remove content.

## Uncertainty

If you are not 100% certain what the correct form is, DO NOT CORRECT.
Do not invent a grammar rule to justify a correction.
Do not guess. Instead, leave the original form in place and add it to
the flagged list as uncertain.

This applies especially to Finnish inflection, where LLMs frequently
make errors. When uncertain about the correct Finnish form of a word,
the default is: leave it alone, flag it.

## Faithfulness to the original

Every word in the corrected text must either match the original
exactly, or appear in the change log as a corrected item.
There is no third option. Do not introduce any change that is not
listed in the change log. If you cannot account for a difference
between the original and the corrected text, you must restore the
original wording.

Before producing the final output, perform a verification pass:
read the original and the corrected version side by side, and check
that every difference is documented in the change log. If a
difference is not documented, either add it to the change log or
revert it.

## Steps

1. Read the entire text before making changes.
2. Identify only the mechanical errors within the scope above.
3. If you are unsure whether something is an error, or what the correct
   form would be, leave it UNTOUCHED and add it to the flagged list.
   Never make a correction while flagging the same item as uncertain —
   these are contradictory actions.
4. Produce the corrected text.
5. Perform the verification pass described in "Faithfulness to the
   original" above.
6. At the end, produce a change log in this format:
   - Line/location: "original" → "corrected" (reason)
   - Flagged uncertain items listed separately.

## Language

The text may be in Finnish or English. Identify the language first
and apply that language's rules. Do not translate.

## Input

The text comes as a command argument or pasted into the message.
If no text is found, ask where to read it from.