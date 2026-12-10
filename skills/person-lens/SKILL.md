---
name: person-lens
description: Internal lookup - gathers one rep or CSM's deals and calls, with the numbers for each call, so a coaching note can point at a specific call. Called by rep-coaching and csm-coaching. Never builds a score or a comparison between people.
---

# Person lens

One rep or CSM. Other skills call this. It gathers facts per deal and per
call; it never produces a score, a rating, a rank, or a comparison with other
people or a team figure (core §14).

**Status: partial.** Calls are attributed to a person by `talk_share`, which
matches transcript speaker names to `crm_users.full_name`.

Load `starmesh-core` in the same turn as your first data calls if it isn't loaded yet — don't wait on it.

Visible people depend on the role (core §13): a Lead sees their team, an Admin
everyone, a Rep only themselves. A person who doesn't resolve in `crm_users` may
be outside the user's scope: say "not in the book I can show you".

## Steps
1. `query_table("crm_users", ...)` → resolve the person
2. Their owned deals via `crm_deals.owner_user_id`: stage, amount, close date,
   last touch
3. Their calls: recording_ids from the `*recording_deal_links*` table (or
   `list_transcripts` per deal), then `talk_share(file_ids)` — the calls whose
   `reps` include this person are theirs, whoever owns the deal
4. Per call: `buyer_share`, `seller_share` and `seller_questions_per_100_words`
   from `talk_share`; next-step discipline and objection handling from the
   primitives tables, joined on file_id. Keep them per call.

## Say it, don't guess it
- Do not pool this person's calls into one figure, and do not set it beside
  anyone else's or a team figure. The only roll-up `talk_share` returns is
  `team`, with no names; it is for team-level answers, not for this person.
- Question count is sentences ending in "?"; discovery quality is not
  measured. Name the gap.
- Speakers `talk_share` marks "unknown" (not a CRM user, not labelled buyer):
  report them, don't count them as buyers.
- Deal-owner facts are deal level, not call behaviour. Say which is which.
