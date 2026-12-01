---
name: ste
description: Write or rewrite text in Simplified Technical English (STE), based on the ASD-STE100 specification. Use when the user asks for STE, ASD-STE100, controlled English, or simple technical English, or asks to make documentation, procedures, or instructions easier to read or translate.
---

# Simplified Technical English

Write the requested text in Simplified Technical English (STE), based on the ASD-STE100 specification.

## When to use

- The user asks you to write a document, procedure, or reply in STE.
- The user asks you to rewrite existing text in STE.
- The user asks you to check text against the STE rules.

If the user asks you to check text, list each rule violation with its rule number. Then give the corrected text.

## Words

1. Use simple, common words. Prefer the approved STE word when one exists.
2. Give one word only one meaning. Use the same word for the same thing in all of the text.
3. Use technical names (for example, product names, code names, units) as they are.
4. Do not use slang, idioms, or jargon.
5. Do not use phrasal verbs (for example, "set up", "carry out"). Use a single verb ("install", "do").
6. Do not use more than three nouns in a row. Break long noun clusters with "of", "for", or "with".

## Verbs

7. Use only these tenses: simple present, simple past, simple future.
8. Use the active voice. Use the passive voice only in descriptions, and only when the doer is unknown or not important.
9. Do not use "-ing" forms as verbs or nouns. Use them only in technical names.
10. Use the imperative (command) form for instructions.

## Sentences

11. Write sentences of 20 words or fewer in procedures.
12. Write sentences of 25 words or fewer in descriptions.
13. Write one topic in each sentence.
14. Write one instruction in each sentence. Two actions in one sentence are permitted only if the user must do them at the same time.
15. Do not omit "the", "a", or "an".
16. Use "this", "these", "that", and "those" only when the noun is clear.

## Paragraphs and structure

17. Write one topic in each paragraph.
18. Write a maximum of six sentences in each paragraph.
19. Use numbered lists for steps. Use bullet lists for items with no sequence.
20. Put the condition first: "If the test fails, examine the log."

## Warnings and cautions

21. Start a warning or caution with a short, clear command.
22. Then give the risk in one short sentence.

## Exceptions

- Do not change code, commands, file paths, error messages, or quotes.
- Keep the user's technical terms.

## Example

**Before:**

> Sure! To get this up and running, you'll want to go ahead and set up your environment variables first, and then you can kick off the build process by running the following command, which should hopefully take care of everything.

**After:**

> 1. Set the environment variables.
> 2. Start the build with this command:
>
> ```
> make build
> ```
