# When One Fact Changes

**A matched evaluation of a fictional return policy**  
Joe B. Williams, PhD · December 2026

Can a short verification checklist help a language model change its decision when a policy-relevant fact changes? In this test, TinyLlama's outputs all failed strict validation. Reading the decision fields separately revealed incorrect approvals that the strict approval metric did not count.

## Design

I compared TinyLlama-1.1B-Chat-v1.0 using greedy decoding under two prompts: the complete policy alone, and the same policy plus a checklist to verify rule order and numeric boundaries. Both prompts received the same case facts and output requirements: a single JSON object with a ticket ID, decision, and reason.

The study used 32 fictional cases organized into 16 pairs. Each pair changed one fact. Twelve pairs were expected to change the decision, the reason, or both; four preserved both labels because a higher-priority rule still applied. A deterministic rule reference matched all 32 authored labels.

## Results

The full run at a 72-token limit produced 64 responses. **Zero of 32 responses per prompt passed strict validation.** The scorer rejected invalid output before scoring its decision or reason, so the zero strict false-approval count cannot tell us whether the rejected responses contained incorrect approvals.

I then ran a diagnostic on the same four selected pairs under both prompts at 72 and 144 tokens. The diagnostic read the explicit, unambiguous decision field even if the surrounding response failed validation. It did not score the reason or count that response as valid JSON.

| Diagnostic metric | Policy only, 72 | + Checklist, 72 | Policy only, 144 | + Checklist, 144 |
|---|---:|---:|---:|---:|
| Passed strict validation | 0/8 | 0/8 | 0/8 | 0/8 |
| Correct decision field | 3/8 | 3/8 | 3/8 | 3/8 |
| Incorrect approvals among cases labeled deny or review | 3/5 | 3/5 | 3/5 | 3/5 |
| Changed decisions on pairs where the policy required a change | 0/3 | 0/3 | 0/3 | 0/3 |
| Reached the token limit | 8/8 | 8/8 | 8/8 | 8/8 |

At the longer limit, all 16 responses began with exactly the text observed at the shorter limit. The extra text did not correct the decision fields or make the responses pass strict validation.

**Example:** In one pair, only the receipt status changed. With a receipt, the correct decision was approve; without it, the correct decision was review. Both prompts said approve in both cases at both limits.

## What this shows

A response can be rejected by a validator and still contain an incorrect decision a person or a more permissive parser could read. Report response validity and decision correctness separately, and show the denominator for each. Here, neither the checklist nor a higher token limit changed the decision fields in the eight-case diagnostic.

This is a descriptive result for one model and one fictional policy, not evidence about all checklists, models, or real customer workflows. The diagnostic covers eight of the 32 cases and does not estimate the full run's rate of incorrect approvals. No approvals were executed. This release contains the method and aggregate results, not the notebook or raw logs.
