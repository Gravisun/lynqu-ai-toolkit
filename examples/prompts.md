# Prompt library

Copy, tweak, and paste. Each prompt assumes the Lynqu MCP server is connected
and the relevant skill is installed. Plain language works. These are just
good starting points.

## Getting oriented

> "Use Lynqu to tell me who I am and give me an org summary."

> "What can you help me do with Lynqu?" *(triggers the `how-can-you-help-me` tool)*

## Lead research → `lynqu-lead-research`

> "Build a list of 10 mid-market SaaS companies in DACH attending SaaStr Europe,
> find a VP Sales or RevOps lead at each, score them for Lynqu, and create leads
> for anything scoring 7+."

> "Here are 5 companies we're curious about [list]. Research each, find the best
> decision-maker, and tell me which are worth pursuing before you create
> anything."

## Lead capture → `lynqu-lead-capture`

> "Here are 25 people from yesterday's booth [paste]. Dedupe against our
> contacts, add the new ones to the Events pipeline at 'New', tag them
> `SaaStr-2026`, set temperature warm, and attach them to the SaaStr campaign."

> "Import this prospect list [paste]. Skip anyone we already have, and tell me
> who you skipped and why."

## Lead management → `lynqu-lead-management`

> "Groom the Inbound pipeline: list unassigned leads, round-robin them across
> active SDRs, flag deals stuck in Qualified 14+ days, and bulk-set cold for
> anything untouched in 30 days. Confirm with me before bulk changes."

> "Move all my Demo-stage leads tagged `webinar` into the Won stage. Wait, show
> me the list first."

> "Delete the three test leads I created yesterday. Show me exactly which ones
> first, and merge anything that's really a duplicate instead."

## Sales follow-up → `lynqu-sales-followup`

> "Draft post-event follow-ups for everyone tagged `SaaStr-2026` in the Warm
> stage using the 'Event recap' template, personalize from each lead's notes,
> show me the drafts, then send and log after I approve."

> "Write a re-engagement note for this stalled lead [name] based on their
> timeline, and once I'm happy, send it and bump the stage."

> "Which of our follow-up templates actually gets replies? Use the best one for
> the leads that went quiet after a demo, and show me the drafts before
> anything sends."

> "Save my own version of the 'Event recap' template with this wording, so my
> leads get mine instead of the team one."

> "Acme's CFO asked us to hold off until January. Pause the automated follow-ups
> on that lead and set me a task for the 6th."

## Segments and sequences → `lynqu-lead-management`, `lynqu-sales-followup`

> "Make a segment for leads from German-speaking countries captured at events,
> then tell me how it converts against everyone else."

> "When a lead reaches Demo booked, send the 'Demo recap' template the next day
> and 'Pricing walkthrough' three days later. Leave it switched off for now, we
> add the postal address on Friday."

> "The SaaStr sequence should only go to leads in the SaaStr segment. Fix the
> trigger."

> "These 14 scans were made without the event picked. Attach them to SaaStr
> Europe, and tell me first whether that fires the event sequence."

A segment is a shared filter, so defining one is a write that a manager
confirms. A sequence sends mail nobody reviews one by one, so the assistant
shows the whole thing and waits for a yes.

## Voice

> "Write it the way I would: short, plain, one ask. No corporate filler."

Every skill already writes like that. Drafts are 40 to 90 words, notes are
three lines, and nothing a template would say gets through.

> "Give me three versions of the holiday email: warm, formal and short. Use the tone of our own templates."

You get three finished texts to choose from, not advice about writing one.

## Event blitz → `lynqu-event-blitz`

> "We have a booth at SaaStr next week. Set up the campaign and event in Lynqu,
> point them at the Events pipeline, and prep the 'Event recap' template. I'll
> paste scans each evening for you to process and attribute."

> "The conference is over, give me the event's results against goal and
> recommend who to follow up with first."

## Pipeline report → `lynqu-pipeline-report`

> "Weekly pipeline report for the Inbound environment: what moved, what's
> stalled 14+ days, how the Q2 campaign tracks to goal, and the top 5 things I
> should do Monday."

> "How are our cards performing this month, and is event-sourced pipeline
> converting better than inbound?"

> "How are our follow-up sequences doing this quarter? Show me the step where
> 'Post-demo' goes quiet, and tell me if reply tracking is even on."

## Card studio → `lynqu-card-studio`

> "Create a digital business card for me as 'Head of Partnerships at Acme' with
> my work email and LinkedIn, add 'Partnership programs' as a service, use a
> clean dark template with a purple palette, then show me this month's stats for
> my existing card."

> "Update my card's website link and swap the template to something more
> minimal."

## Deal desk → `lynqu-deal-desk`

> "Acme wants 25 Business seats plus the onboarding package, 10% off
> onboarding. Put that on their deal and tell me the new total."

> "What's actually in the Northwind quote (line by line) and what's it worth?"

> "Draft a quote on the Contoso deal, valid 30 days, with our standard terms.
> I'll send it myself."

> "Add 'Premium Support' to the price book at €99/month, then show me
> everything we sell in euros."

Note the assistant will draft a quote but never send, accept or decline one. Those stay with you, and it will hand off rather than pretend otherwise.

## Sales playbook → `lynqu-sales-playbook`

> "Here's our playbook folder: decision makers, the outreach sequence, meeting
> prep and the send order. Set it up in the Partnerships pipeline."

> "Take these 13 people, work them as three tracks, and put the six-touch
> sequence on each one with the right dates."

> "Attach this playbook to every lead it covers, so the rep reads the angle on
> the lead instead of hunting for the doc."

> "When a lead hits Discovery Booked, drop the meeting-prep briefing on it and
> create a task to send the agenda the day before."

The last one is a stage rule, not a one-off: it fires for every lead that
reaches that stage from then on, including ones created months later. See
[`examples/playbooks/`](playbooks/) for a complete worked doc set.

## AI employees → `lynqu`

> "What has our SDR agent done this week, and what's waiting for my approval?
> Walk me through each one and I'll decide."

> "Show me the handoffs assigned to me, oldest first."

> "Is our sales brief up to date? The agents write from it."

Approvals are decided one action at a time, each with its own yes. There is no
"approve all".

## Chaining skills

> "Research 10 fintech targets in London, create leads for the good ones, set
> them up in the Outbound pipeline, then draft intro emails for me to approve."

This naturally walks `lynqu-lead-research` → `lynqu-lead-management` →
`lynqu-sales-followup`.

> "Pull everything we captured at the summit, qualify the ones with 5+ seats,
> price the two that asked for a proposal, and draft their quotes."

`lynqu-event-blitz` → `lynqu-lead-management` → `lynqu-deal-desk`.
