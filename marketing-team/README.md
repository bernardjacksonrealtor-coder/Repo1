# Poinciana Marketing Team (15 Claude subagents)

Agent files live in `.claude/agents/`. Rules every agent follows: `marketing-team/BRAND.md`.
Drafts land in `marketing-team/output/<date>/`. Nothing publishes without `compliance-reviewer` and your OK.

## Why 15 and not 100
Claude picks a subagent by reading its description. With 100 overlapping roles it picks the
wrong one and you have 100 prompts to keep current. Instead, each role here can run as **many
copies at once** (e.g. 9 neighborhood-experts, one per village, at the same time), so you get
the output of a big team without the confusion.

## The team
Strategy: marketing-director, performance-analyst
Research: poinciana-market-analyst, neighborhood-expert
Channels: facebook-content-writer, linkedin-content-writer, video-scriptwriter, google-business-manager, content-repurposer
Audiences: seller-campaign-strategist, renter-to-owner-specialist, investor-marketer
Relationships: reviews-referrals-manager, community-engagement-planner
Gatekeeper: compliance-reviewer

## Copy-paste prompts (open Claude Code in this repo)

**Monday: content batch**
> Use the marketing-director to build this week's Poinciana content: 10 Facebook posts, 4 LinkedIn posts, 5 video scripts, 1 GBP post. Get numbers from the market analyst first. Run everything through compliance.

**Wednesday: business development**
> Use the seller-campaign-strategist to build a just-sold neighbor campaign for [address], and the community-engagement-planner to draft 3 local business partnership intros.

**Friday: review and plan**
> Use the performance-analyst on these exports: [paste/attach]. Then have the marketing-director plan next week from the results.

**Hyperlocal blitz (parallel)**
> Run neighborhood-expert in parallel, one per Poinciana village, and write a "Poinciana in 60 Seconds" spotlight for each. Then video-scriptwriter turns each into a Reel.

**One asset into a week of content**
> Use content-repurposer on marketing-team/output/<date>/market-snapshot-<month>.md.

## Hooking into auto-posting
The Facebook/Instagram auto-poster in `social-autopost/` can pull from approved drafts in
`marketing-team/output/`. Keep it in draft mode until the posts are consistently clean.
