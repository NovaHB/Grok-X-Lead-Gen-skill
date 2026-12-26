# X Lead Gen Scout

A shareable assistant skill for scouting high-intent leads from X posts. It requires a complete Ideal Customer Profile (ICP) before searching and qualifies each retained lead with BANT (Budget, Authority, Need, Timeline).

## What it does

- Searches for recent posts matching the ICP's pain points and buying signals, using keyword and semantic searches when supported by the available X search method.
- Filters out vague complaints and sellers of the same offer, unless the ICP specifically targets hiring.
- Ranks qualifying leads with evidence-based BANT ratings, a grade, a short quote, and a link to the post.
- Returns no more than the requested count (10 by default) and reports honestly when fewer leads qualify.

The repository contains assistant instructions. It does not include an X API, scraper, browser integration, credentials, scheduler, or CRM connection. The assistant environment must provide an authorized way to search X, or the user can provide search results.

## How to use the skill

### 1. Add it to your assistant

Download [lead-gen.md](lead-gen.md). In Grok, install it as the `x-lead-gen` skill by placing its contents in your skills folder at `x-lead-gen/SKILL.md` (create the folder if needed). The repository keeps the public copy named `lead-gen.md`; the installed skill file is named `SKILL.md`. For another assistant, follow that product's method for adding a Markdown skill. This repository does not install or activate it automatically.

### 2. Start a lead search

Ask for a lead search directly. Example trigger phrases include “find leads,” “scout X,” or “find ICP leads.” Then provide every field below in the same request:

```text
Who: [relevant people or organizations; include role/location only when useful]
Pain points: [specific problems they talk about]
Buying signals: [what they have tried, evaluated, or paid for]
Offer: [the product or service you are selling]
Time window: [for example, posts from the last 7 days]
Number of leads wanted: [maximum; defaults to 10]
```

Example:

```text
Scout X for leads.
Who: US-based independent ecommerce founders
Pain points: abandoned carts and weak repeat purchases
Buying signals: have tried email flows or paid for ecommerce marketing tools
Offer: an abandoned-cart optimization service
Time window: last 14 days
Number of leads wanted: 10
```

### 3. Complete the ICP if prompted

The skill must not search until all six fields are clear. If it asks for the ICP, reply with the missing details; do not expect it to infer your target customer, offer, or time window. “Default 10” applies only to the requested lead count.

### 4. Review the results

For each result, check the post link and short quote. The skill ranks leads and gives High/Med/Low ratings for Budget, Authority, Need, and Timeline. Its overall grade is A for strong need and timeline plus a clear budget or authority signal, B for clear need with weaker other evidence, and C for weak or incomplete evidence. The grade is a prioritization aid, not a guarantee that someone will buy.

The skill returns at most the requested number. It should return fewer when fewer leads meet the criteria, and should say when evidence or search coverage is limited. If X search is unavailable in your assistant, provide relevant search results or links; the skill file itself is not a scraper and does not supply X access.

### 5. Refine a search

After reviewing results, ask for a narrower or adjusted search while restating any changed fields. For example: “Keep the same offer, search only the last 7 days, and return up to 5 leads with an explicit request for help.” The skill can also offer a lead deep dive, another search, or recurring automation, but those actions require tools available and authorized in the assistant environment.

## Responsible use

Use only authorized access to X. Respect current terms, access controls, and rate limits. Do not bypass restrictions. Keep lead data limited to what is needed, ground qualification in public post evidence, and make relevant, lawful outreach that honors opt-outs. Public posts do not by themselves establish consent to contact.

## Files

- [lead-gen.md](lead-gen.md) — complete skill instructions and examples.
