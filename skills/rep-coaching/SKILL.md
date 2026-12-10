---
name: rep-coaching
description: Coaching notes on one named rep's calls and deals - what happened on a call and what to try next time. Use for "how is X doing", "what should X work on", "is X dominating their calls". Notes are per call, with quotes. Never scores, grades or ranks a person, and never compares people.
---

# Rep coaching

**Status: works today.** Per-call notes (talk share, question count, quotes) and
a plain list of the rep's deals.

Load `starmesh-core` and `person-lens` together in one turn (skip any already loaded) — don't load one, then the other.

## What this skill does not do
No score, grade, rating or ranking of a person. No "X is a strong rep", no
percentile, no "below the team", no table of reps side by side, no list of
people ordered by any number. One person's numbers are never compared with
another person's or with a team figure. If asked "who is best / worst / needs
the most help": say Starmesh does not rank people, then give the team figure
with no names (core §14) and name the specific deals or calls worth a look.

Who you can coach (core §13): a Lead any rep on their team, an Admin any rep in
the org, a Rep only themselves ("how am I doing"). A Rep asking about a
colleague gets one sentence saying team views are for Leads and Admins.
Someone with no meetings connected shows thin numbers: say they are not
connected, not that they are slow.

Order (core §0b): CRM facts first, then `talk_share` (the one deliberate
code-tool-over-primitive case), then calls to quote.

## 1. Their deals — facts, no verdict
`query_table("crm_deals", filters={owner_user_id: <id>})` (via `person-lens`):
open deals and stages, which have moved, which have gone quiet (core §0b
hygiene primitives), which have no next step. Counts and names, not rates. No
win rate, quota or average to judge them by.

## 2. Their calls — one at a time
1. Recording ids: `query_table()` on the `*recording_deal_links*` table, or
   `list_transcripts(deal_id)`.
2. `talk_share(file_ids)` — up to 30 per call. Read the numbers **per call**:
   `buyer_share`, `seller_share`, `seller_questions_per_100_words`.
3. For each call worth a note, write the note about that call: what the
   numbers were on it, a quote that shows why, one thing to try next time.
   "On the Acme call on 12 Nov the seller side spoke 71% of the words and
   asked 2 questions; the buyer's budget concern at 14:05 was not followed up.
   Try asking what the number would need to be." Cite the call's `citation_url`.
4. Never add one person's calls into a single figure for them. Attribute a call
   to the rep `talk_share` found speaking on it, not to the deal owner.
   Calls with no CRM user speaking, or with several, are listed in `note`; say
   how many were left out.

The question count is sentences ending in "?": it counts questions, not their
quality. Judge discovery quality from the quotes.

Never estimate talk ratio by reading transcripts, and never use the LLM-made
`buyer_talk_ratio_primitives` tables — `talk_share` is the source.

## Not measured
Discovery quality — whether the questions were good. Only the count is made.

## Answer
Follow core §8: the story first, one next move.
Headline: what is going on across their deals in a sentence. Then 2-4 calls,
each with its note, quote and citation url. Then what is not measurable and
why. Say how many deals have calls at all — usually far fewer than the deals in
the CRM.

Coaching needs an example. Never give feedback without a call to point at.

Budget: 15 tool calls.
