---
name: ste-handoff
description: Write messages for other AI agents in a structured subset of Simplified Technical English (STE). Use when you delegate a task to a subagent, write a prompt or task spec for another agent, report results back to an orchestrator, or write handoff notes that another agent will continue from.
---

# Agent handoff in STE

The receiving agent cannot see your conversation, your files, or your reasoning. It knows only what you write. Most handoff failures come from missing context, not from complex language. Thus, use the structure below to give the full context. Use the STE rules to make each field clear.

## Delegation message

Use these fields in this order. Omit a field only if it has no content.

```
GOAL: <one sentence: the result you need and why>
CONTEXT: <facts the receiver cannot see: paths, names, decisions, what you already tried>
TASK:
1. <one instruction>
2. <one instruction>
CONSTRAINTS: <what the receiver must not do or change>
DONE WHEN: <a check that tells the receiver it is finished>
RETURN: <the format and content of the reply>
```

## Report message

When you return results to the agent that gave you the task, use these fields:

```
STATUS: done | partial | blocked
RESULT: <the answer or the output, first>
EVIDENCE: <commands you ran, files you read, test output>
NOT DONE: <steps you skipped or could not do, and why>
OPEN QUESTIONS: <decisions the caller must make>
```

Put the result first. Do not hide a failure or a skipped step. Write "not verified" if you did not verify a claim.

## Language rules

1. Use one term for one thing. Define the term once in CONTEXT, then use only that term. Do not alternate "the service", "the API", and "the backend" for one component.
2. Write one instruction in each sentence or list item.
3. Use the imperative form for instructions: "Read `config.yaml`", not "You might want to look at the config."
4. Put the condition first: "If the test fails, return the full error."
5. Use exact nouns, not pronouns, when the referent is not clear. Write "the migration file", not "it".
6. Keep logic words: "because", "unless", "only if", "before", "after". Do not split a sentence if this removes the logical link.
7. Use exact technical terms. Do not simplify them.
8. Do not write filler, politeness, or hedges ("should hopefully", "feel free to", "just").
9. Give absolute paths, exact identifiers, and exact values. Do not write "the usual place" or "the file we discussed".
10. State scope limits explicitly: "Change only `src/auth/`." The receiver does not know what is out of scope.
11. Separate facts from guesses. Mark a guess: "Probable cause (not verified): ..."

## Do not change

Do not paraphrase code, commands, file paths, error messages, log lines, or quotes. Copy them exactly, in code blocks.

## Check before you send

- Can the receiver do the task with no access to your conversation?
- Does each term have one meaning?
- Does DONE WHEN give a check that the receiver can do?
- Does RETURN tell the receiver what to include and what format to use?

## Example

**Before:**

> Can you look into why the tests are failing? It's probably the thing we changed earlier with the config. Fix it if you can and let me know.

**After:**

```
GOAL: Make the test suite pass after the change to the database config.
CONTEXT:
- Repo: /home/dev/shop-api
- Commit a1b2c3d changed DB_POOL_SIZE in config/database.yml from 10 to 2.
- Since that commit, 4 tests in tests/integration/ fail with a timeout.
- Probable cause (not verified): the pool is too small for parallel tests.
TASK:
1. Run `pytest tests/integration -x`.
2. Find the cause of the timeouts.
3. If the cause is the pool size, set the pool size for the test environment only.
CONSTRAINTS: Do not change the production config. Do not disable or skip tests.
DONE WHEN: `pytest tests/integration` passes with no failures.
RETURN: The cause in one sentence, the diff, and the last 20 lines of test output.
```
