---
name: speech-analytics-keywords
description: Generate speech-analytics keyword lists for QA scorecard line items from call transcripts, and check calls against saved keyword lists. Use when building or validating keywords for call QA.
---

# Speech Analytics Keywords

## Inputs

- The QA line items (name and what the agent must say or avoid).
- One or more call transcripts.

## Steps

1. For each line item, find the exact phrases agents actually used in the transcripts.
2. Build **30 keyword phrases per line item**:
   - 2 to 4 words each.
   - Start with exact transcript phrases, then add natural variations (synonyms, word order, common speech-to-text errors).
   - Avoid single words and phrases so generic they would fire on unrelated calls.
3. Mark **inverse keywords** separately: phrases the agent must NOT say (for example, profanity). Not said = pass, said = fail.
4. Flag any line item that keywords cannot measure (agent actions in a system, tone of voice) and suggest an AI validation question instead.

## Validation mode

When given a call and a saved keyword list:

1. Mark each line item as **Met / Not met** based on the transcript.
2. Compare with the keyword result and flag **false positives** and **false negatives**.
3. Suggest keywords to add or remove.

## Output

- One table per line item: keyword, source (exact or variation).
- A validation table: line item, transcript evidence, expected result, keyword result, fix.
