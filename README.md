# X Lead Gen Scout

A shareable assistant skill for scouting high-intent leads from X posts. It requires a complete Ideal Customer Profile (ICP) before searching and qualifies each retained lead with BANT (Budget, Authority, Need, Timeline).

## What it does

- Searches for recent posts matching the ICP's pain points and buying signals, using keyword and semantic searches when supported by the available X search method.
- Filters out vague complaints and sellers of the same offer, unless the ICP specifically targets hiring.
- Ranks qualifying leads with evidence-based BANT ratings, a grade, a short quote, and a link to the post.
- Returns no more than the requested count (10 by default) and reports honestly when fewer leads qualify.

The repository contains assistant instructions. It does not include an X API, scraper, browser integration, credentials, scheduler, or CRM connection. The assistant environment must provide an authorized way to search X, or the user can provide search results.

## Use

Read [lead-gen.md](lead-gen.md) and provide the six required ICP fields:

```text
Who: [relevant people or organizations]
Pain points: [specific problems they discuss]
Buying signals: [evidence of evaluation, spending, or attempted solutions]
Offer: [product or service]
Time window: [for example, last 7 days]
Number of leads wanted: [maximum; defaults to 10]
```

If any field is missing or unclear, the skill requires the assistant to ask for it before searching. Its output includes a ranked list with a full post link and BANT ratings for each lead.

## Responsible use

Use only authorized access to X. Respect current terms, access controls, and rate limits. Do not bypass restrictions. Keep lead data limited to what is needed, ground qualification in public post evidence, and make relevant, lawful outreach that honors opt-outs. Public posts do not by themselves establish consent to contact.

## Files

- [lead-gen.md](lead-gen.md) — complete skill instructions and examples.
