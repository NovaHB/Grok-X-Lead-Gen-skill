---
name: x-lead-gen
description: Scout X for high-intent leads that match a structured Ideal Customer Profile (ICP). Requires a complete ICP before searching. Qualifies every lead with BANT. Works for both service (hiring) and product (consumer pain) leads. Triggers on lead gen, find leads, scout X, ICP leads, BANT.
---

# X Lead Gen Scout

A strict, shareable lead generation system for X.

**Hard rule:** Do not run any search until a complete ICP is provided.

## 1. Required ICP (must be collected first)

If the user does not give a clear ICP, stop and ask for it in this exact structure:

```
ICP Required:

• Who: (demographics – age, gender, role, location if relevant)
• Pain points: (specific problems they talk about)
• Buying signals: (do they already spend money on solutions? what have they tried?)
• Offer: (what you are selling – product or service)
• Time window: (e.g. last 7 days, last 14 days)
• Number of leads wanted: (default 10)
```

Only proceed once all fields above are filled.

## 2. Search Strategy

Once ICP is complete:

- Extract exact pain language and buying language from the ICP.
- Build keyword searches + semantic searches around those phrases.
- Prefer recent posts (use the time window given by the user).
- Run multiple searches in parallel.
- Focus on posts where the author is expressing the pain or actively looking for a solution.

## 3. Filtering Rules

Keep only leads that:
- Match the ICP demographics and pain points
- Show real intent (not just complaining)
- Are potential buyers (not sellers of the same thing)

Discard:
- People promoting their own products/services
- Job boards / hiring for their own team (unless the ICP is specifically for that)
- Low-pain or vague posts

## 4. BANT Qualification (required for every lead)

Score each lead clearly:

- **Budget**: Evidence they spend or are willing to spend
- **Authority**: Can they decide / buy themselves?
- **Need**: How strong and specific is the pain?
- **Timeline**: How urgent is it? (“now”, “is back”, “stopped working”, etc.)

Overall Grade:
- **A** = Strong Need + Timeline + clear Budget or Authority signal
- **B** = Clear Need, weaker other signals
- **C** = Weak or incomplete

## 5. Output Format (clean & shareable)

Always use this structure:

```
**Leads for [Offer]**
Time window: [X days]
ICP summary: [1–2 lines]

### Ranked Leads

1. **@handle**
   “[short relevant quote]”
   Link: https://x.com/handle/status/ID
   **BANT** → Budget: [High/Med/Low] | Authority: [High/Med/Low] | Need: [High/Med/Low] | Timeline: [High/Med/Low]
   **Grade: A**
   Why it matches ICP: [1 sentence]

2. ...
```

- Maximum number of leads = what the user requested (default 10)
- Always include full post links
- Be honest about volume and quality

## 6. Optional Follow-ups

After delivering leads, offer:
- Deep dive on any specific lead (replies, more posts, profile)
- Refined search with adjusted keywords
- Daily or weekly automation of this exact scout

## Overview

Use this skill to identify and rank people posting on X whose public posts match a specific offer and Ideal Customer Profile (ICP). It supports service offers (including hiring related leads when that is the ICP) and product offers aimed at a consumer pain. It requires a BANT assessment for every retained lead and returns evidence links.

This file is a set of instructions for an assistant. It does not itself provide an X API, scraper, browser, login, scheduler, CRM connection, or lead database. Search capability must come from the assistant's available tools or from search material supplied by the user.

## Features

- Requires all six ICP fields before searching.
- Converts ICP pain and buying language into keyword and semantic searches.
- Prioritizes recent posts in the requested time window and runs multiple searches in parallel when supported.
- Filters for ICP fit, genuine intent, and potential buyers.
- Scores every retained lead on Budget, Authority, Need, and Timeline (BANT), then assigns an A, B, or C grade.
- Provides a short relevant quote and a full X post link for each lead.
- Caps the result at the requested count, defaulting to 10, and reports honestly on volume and quality.

## Prerequisites and access

- An assistant that can follow this skill's Markdown instructions.
- Access to a suitable X search method in that assistant environment, or X search results provided by the user. This file does not configure or supply that method.
- A complete ICP and offer, including the time window and desired lead count.

Use only posts and account information that are available through authorized access. Respect X's current terms, technical limits, and access controls. Do not evade rate limits, authentication requirements, blocks, or other restrictions. If search access is unavailable or limited, explain that and ask for user-provided results or a permitted way to continue.

## Input guidance

- **Who:** Define the people or organizations that fit; include only relevant demographic, role, or location details.
- **Pain points:** Name the concrete problems the offer addresses, using language prospects might use.
- **Buying signals:** Describe evidence of active evaluation, prior spending, or attempts to solve the problem.
- **Offer:** State the product or service being offered.
- **Time window:** Specify how recent posts must be.
- **Number of leads wanted:** Give a maximum result count; if omitted, use 10.

Do not fill in missing ICP fields by assumption. Ask the user to complete them first.

## Search and evidence notes

Only use parallel searches when the available search method supports them. Do not claim that a search was run if it was not. If results do not expose enough evidence to assess a lead, leave the person out or clearly state the limitation. Use High/Med/Low for each BANT dimension based on available evidence; do not present guesses as facts. Keep the “why it matches” explanation grounded in evidence.

Quote only a short, relevant excerpt. If a full post link or reliable post identity is unavailable, do not fabricate one; explain the constraint. If fewer qualifying leads are found than requested, return only those that meet the criteria and say so.

## How to use this skill

### Add the skill to an assistant

This repository publishes the file as `lead-gen.md`. For Grok, install its contents in the `x-lead-gen` skill folder as `SKILL.md` (for example, `.../skills/x-lead-gen/SKILL.md`). For another assistant, use that product's supported method for adding Markdown skills. This file does not install itself, activate a skill, or provide an X search connection.

### Start a search

Ask for a lead search using a trigger such as “find leads,” “scout X,” “ICP leads,” or “BANT.” Include all six ICP fields in the request. This example is ready to adapt:

```text
Scout X for leads.
Who: US-based independent ecommerce founders
Pain points: abandoned carts and weak repeat purchases
Buying signals: have tried email flows or paid for ecommerce marketing tools
Offer: an abandoned-cart optimization service
Time window: last 14 days
Number of leads wanted: 10
```

If the assistant asks for an ICP, fill in the missing or unclear fields before it searches. Do not assume it will infer the intended customer, offer, buying signals, time window, or lead count.

### Review and refine

Check the evidence link and quote for each result. BANT ratings describe evidence found in the post or available search context; the grade is a way to prioritize follow-up, not a prediction that the person will buy. If fewer leads qualify than requested, use the results returned rather than lowering the evidence bar. To refine, name the field to change, such as the time window, pain language, or maximum count, and keep the remaining ICP details explicit.

The optional deep dive, refined search, and daily/weekly automation are offers for a follow-up. They require suitable authorized tools in the assistant environment; this Markdown file does not run them by itself.

## Example input

```text
Who: US-based independent ecommerce founders
Pain points: struggling to recover abandoned carts and improve repeat purchases
Buying signals: have tried email flows or paid for ecommerce marketing tools
Offer: an abandoned-cart optimization service
Time window: last 14 days
Number of leads wanted: 10
```

This shows a complete input shape, not a promise that matching posts or a particular number of leads will be found. The assistant must search and qualify real evidence.

## Troubleshooting

- **The assistant asks for an ICP:** One or more required fields are absent or unclear. Provide all six fields before asking it to search.
- **No leads appear:** The time window, pain language, or buying signals may be narrow, or the available search method may not cover X. Broaden or clarify the ICP, adjust terms, or provide authorized search results.
- **A lead lacks a reliable link or evidence:** Exclude it or state the limitation; never invent post IDs, quotes, or BANT signals.
- **Search is unavailable, blocked, or rate-limited:** Stop the affected search and respect the service's response. Retry only when permitted; do not bypass access controls or rate limits. User-provided results may be used if appropriate.
- **Fewer leads qualify than requested:** Return the qualifying leads only and explain the shortfall.

## Responsible use and privacy

Use X in ways permitted by its current terms and the access method in use. Keep search activity within documented limits and stop when access is denied or a limit is reached. Do not circumvent restrictions with alternate accounts, proxies, or other evasion. Collect only the public post details needed for the stated lead-generation purpose, retain the post link as evidence, and handle exported lead data according to applicable privacy and marketing rules. A public post is not consent to contact; outreach should be relevant, lawful, and respectful, and should honor opt-outs.

## Optional follow-ups

Offer a deeper look at a specific lead, a refined search, or a daily/weekly automation only when the environment has an authorized means to do that. An offer to automate does not mean a recurring run has been scheduled.
