# Latimore Life & Legacy Daily Marketing Command Brief
**Date:** Wednesday, December 16, 2026

> DRAFT: PENDING HUMAN APPROVAL. Jackson reviews and performs every post, send, and publish. Nothing below has been sent or scheduled.
> Seasonal note: mid-December — lead with calm, family-centered tone (year-end protection review, "before the new year" framing), not urgency/fear.

---

## 1. Facebook / Google Business Profile Post

**Facebook**
As the year winds down, a lot of families are making lists: gifts, travel, what needs to get done before January. 💙
Here's one quiet item worth adding: has your family's protection plan been looked at this year? Latimore Life & Legacy is proud to support PAHS through sponsorship and community outreach, and that same community-first approach shapes every conversation we have with local families.
A short, no-pressure review before the new year can confirm your coverage, beneficiaries, and budget are still lined up with where your family is today.
👉 Scan the QR code on our PAHS postcard, or DM "PROTECT" and we'll take it from there.
#TheBeatGoesOn

**Google Business Profile**
Closing out the year? Add a quick protection check to your list. Latimore Life & Legacy proudly supports PAHS and local families with life insurance, mortgage protection, and final expense planning — no pressure, no jargon. Scan the QR code on our community mailer or message us to start a simple review before the new year.

**Image idea:** Navy/gold graphic with the real uploaded logo file (do not recreate), a postcard mock-up, large QR code, and the line "Close the year with a plan in place."

**UTM label:** `utm_source=facebook&utm_medium=social&utm_campaign=pahs_protect_dec26_d16` (GBP: `utm_source=gbp&utm_medium=post`)

**Fact check:** PAHS sponsorship and outreach come from the campaign proof point supplied by Jackson. No statistics or testimonials used. Compliance: no guarantees, no superlatives, no non-appointed carriers.

---

## 2. Client Education Tip: Review Your Plan *Before* You Need It

**Social caption:** Year-end is a natural checkpoint, not just for budgets, but for protection. A short review confirms who's covered, who your beneficiaries are, and whether the plan still fits your family's life today. Today's small step: write down the names of the people who'd be affected if your income stopped. Then scan the QR code or DM "PROTECT" and we'll help you look it over before the new year.

**SMS:** Latimore Life & Legacy tip: closing out the year is a good time to check your family's protection plan. Small step today: list who relies on your income. Want help? Reply PROTECT. Reply STOP to opt out.

**Talking point:** "A plan reviewed while life is calm means nobody has to figure it out during a hard moment — and year-end is as calm a checkpoint as any."

---

## 3. New-Lead Follow-Up (Source: QR / PAHS community campaign, Stage: New Lead)

**SMS:** Hi [First Name], this is Jackson with Latimore Life & Legacy. Thanks for scanning the PAHS postcard and asking about a family protection quote. Would a quick call work today or tomorrow before things get busy with the holidays? Reply "CALL" or "EMAIL" and I'll take it from there. Reply STOP to opt out.

**Email**
Subject: Your family protection quote: next step
Hi [First Name],
Thanks for reaching out through the PAHS community campaign. I'd like to keep this easy: a short, no-pressure conversation about your family's situation and a few options to consider — ideally before the new year, but whenever works for you.
Reply with a time that works, or use my booking link: [BOOKING LINK, still a placeholder].
Jackson Latimore | Founder | Protection & Retirement Advisor | Latimore Life & Legacy LLC | [PHONE, still a placeholder]
To stop receiving emails, reply "unsubscribe." [Business address footer required.]

**Messenger/DM:** Hi [First Name]! Thanks for your interest in a family protection quote through the PAHS campaign. Would a quick call or a short message exchange be easier? Either is fine, and we can move at whatever pace works for your holiday schedule.

**Supabase next status:** `contacted` (attempt 1), `last_touch_at = now()`, `next_followup_at = +2 days`.

---

## 4. PAHS / Community Campaign Action

1. **Today's action:** Publish the post above with the tracked QR link, and send the Ethos postcard image with QR to 10 PAHS-connected contacts as a "before year-end" reminder.
2. **Why it matters:** Ties the physical postcard/direct-mail touchpoint to digital capture (awareness → interest → capture), using the natural year-end checkpoint as the hook.
3. **Tracking:** QR destination carries `utm_source=pahs_postcard&utm_medium=qr&utm_campaign=pahs_protect_dec26`; use a separate UTM per channel. Log scans, form submits, and "PROTECT" DMs in Supabase.
4. **Follow-up trigger:** Any capture today gets a first touch within 1 business hour, or first thing the next business morning if after hours.
5. **Metric for tomorrow:** QR scans, form submits, scan-to-lead rate, "PROTECT" DMs, calls booked.

---

## 5. Referral Prompt

**Text:** Hi [Name], hope your December is going well. I'm helping local families review their protection plans before the new year. If a friend or fellow PAHS family comes to mind, I'd be glad to help. They can scan the QR code or DM "PROTECT." Thank you for trusting me.

**Social:** Know a family who's been meaning to review their protection plan before the new year? Send them our way. Scan the QR code or DM "PROTECT." Helping one family protect what matters helps our whole community. 💙

**In-person:** "If you know another family who'd like a simple, no-pressure look at their protection before the year wraps up, I'd be honored to help. Want me to send them a note, or would you rather pass along my card?"

**Referral card:** *Know a family who should have a plan? Scan, or DM "PROTECT."*

---

## 6. Top 3 Business Priorities

| # | Priority | Why | Action | Expected result | Owner |
|---|---|---|---|---|---|
| 1 | **Trust:** publish the year-end PAHS community post | Visible local proof builds authority, especially at a seasonal checkpoint | Approve and post FB + GBP post today | Engagement and QR scans | Jackson |
| 2 | **Leads:** clear the pre-holiday capture queue | Leads that go unworked over the holidays go cold fast | Contact all unworked leads within 1 business hour; set `next_followup_at` before year-end slowdown | Booked conversations before the new year | Jackson |
| 3 | **Authority system:** close launch blockers before the new year | Placeholders still block the drip and follow-ups | Replace phone, booking link, and CRM name placeholders; test scan → lead → Supabase row | Clean attribution and a live drip for January | Jackson / Ops |

---

## 7. Tracking Notes for Supabase

- Fields: `source`, `utm_campaign`, `utm_medium`, `pipeline_stage`, `first_touch_at`, `last_touch_at`, `next_followup_at`, `owner`.
- Stages: New Lead, Nurturing, Engaged, Booked, No Response, Closed Won, Closed Lost, Opted Out, Cold.
- Tag every record with source + campaign + stage. Stop messaging on booking, pause on reply for manual follow-up, stop all on opt-out.
- Live Supabase data was not queried in this run. Lead counts must be pulled manually.

## 8. Tomorrow's Review Questions

1. How many QR scans and form submits came from PAHS materials?
2. How many new leads were contacted within 1 business hour?
3. Which channel (FB, GBP, DM, postcard) produced the most captures?
4. Which leads reach Day 10 with no reply and need a manual call?
5. Did any referral conversations start?
6. Which leads are at risk of going cold over the holiday slowdown and need a pre-emptive touch?

---

# Addendum: Email Drip Campaign System — Full Build

This addendum was requested in full today (prior briefs on 2026-10-01 and 2026-10-10 deferred the complete email/SMS copy). It is paste-ready for the Business + Marketing Plan.

## Overview

One follow-up rarely earns trust. Six spaced touches over 30 days keep Latimore Life & Legacy helpful, local, and top of mind — without pressure. The sequence moves a lead from first contact to a booked conversation using a calm, plain-English, trust-building cadence instead of a single hard sell.

## Six-Stage Framework

Welcome → Education → Social Proof → Soft Ask → Urgency Nudge → Re-engagement

## 30-Day Cadence (Goals)

| Day | Stage | Goal |
|---|---|---|
| 0 | Welcome | Confirm receipt, set expectations, no ask |
| 2 | Education | Teach a simple framework to estimate coverage needs |
| 5 | Social Proof | Build local/community credibility (PAHS support) |
| 10 | Soft Ask | Invite a low-pressure review, first real CTA |
| 17 | Urgency Nudge | Explain the real cost of waiting, without fear tactics |
| 30 | Re-engagement | Add fresh value, reopen the loop for cold leads |

## Trigger Sources + Sequence Assignment Map

| Lead Source | Assigned Sequence | Primary Intent | CRM Tags | Entry Criteria | Exit Criteria |
|---|---|---|---|---|---|
| PAHS QR code / community events | Family Protection / Community Trust | Build trust via local proof, move to review | `src_pahs_qr`, `seq_family_protection`, `stage_new` | Scan or form submit tagged PAHS | Booked, replied, or opted out |
| Website consultation form | General Protection Review | Clarify needs, invite a review | `src_website`, `seq_general_review`, `stage_new` | Form submitted on site | Same |
| Quote request (Ethos) | Fast Term / Living Benefits | Move a rate-shopper into a full conversation | `src_ethos`, `seq_fast_term`, `stage_new` | Quote tool submission | Same |
| Retirement / annuity inquiry | Annuity / Safe Money | Educate on annuity maximization and safe-money options | `src_retirement`, `seq_safe_money`, `stage_new` | Retirement-related inquiry | Same |
| Facebook DM keyword "PROTECT" | Life Insurance Education | Educate a cold social lead on basics, build trust | `src_fb_dm`, `seq_life_ed`, `stage_new` | DM contains "PROTECT" | Same |
| Google Business Profile | Local Trust / Policy Review | Convert local-search intent into a review | `src_gbp`, `seq_local_review`, `stage_new` | GBP message or call | Same |

**Exit criteria (all sequences):** booked a call, replied, or opted out. On exit, stop remaining scheduled touches immediately.

## 30-Day Lead Nurture Table

| Day | Stage | Channel | Theme / Subject Angle | Primary Goal | CTA | Personalization Tokens |
|---|---|---|---|---|---|---|
| 0 | Welcome | Email + Text | "Thanks for reaching out" | Confirm receipt, set expectations | None — informational only | `{{first_name}}`, `[BOOKING LINK]` |
| 2 | Education | Email + Text | "A simple way to estimate coverage" | Teach income/debt/years/final-costs framework | Soft: "reply with questions" | `{{first_name}}` |
| 5 | Social Proof | Email + Text | "Why local families trust us" | Build credibility via PAHS/community presence | Soft: "learn more" | `{{first_name}}` |
| 10 | Soft Ask | Email + Text | "Want a second set of eyes on your plan?" | Invite a low-pressure review | Book a call via `[BOOKING LINK]` | `{{first_name}}`, `[BOOKING LINK]` |
| 17 | Urgency Nudge | Email + Text | "What waiting actually costs" | Explain real cost of delay (rates rise with age/health, not fear-based) | Book a call via `[BOOKING LINK]` | `{{first_name}}`, `[BOOKING LINK]` |
| 30 | Re-engagement | Email + Text | "Still here when you're ready" | Add fresh value, reopen the loop | Reply or book via `[BOOKING LINK]` | `{{first_name}}`, `[BOOKING LINK]` |

**Timing adjustment:** If a lead replies or books at any point, stop all remaining scheduled touches immediately and move the pipeline stage per the automation rules below. Do not let a scheduled send go out after a reply or booking.

## Six Email Drafts

**Day 0 Email — Welcome**
Subject: Thanks for reaching out, {{first_name}}

Hi {{first_name}},

Thanks for getting in touch with Latimore Life & Legacy. I wanted to confirm your message came through and let you know what to expect next.

Over the next few weeks, I'll send a few short, useful notes — no pressure, no sales pitch. Just plain information to help you think through your family's protection, at your own pace.

If you'd rather talk now, you're welcome to book a time directly: [BOOKING LINK].

Jackson Latimore
Founder | Protection & Retirement Advisor
Latimore Life & Legacy LLC
[PHONE]

To stop receiving these emails, reply "unsubscribe." [Business address footer required.]

---

**Day 2 Email — Education**
Subject: A simple way to estimate what your family needs

Hi {{first_name}},

Here's a plain-English way to think about coverage, no calculator required:

1. How many years would your family need your income replaced?
2. What debts would need to be paid off (mortgage, loans)?
3. What one-time costs would come up (final expenses, college, etc.)?

Add those together, and you have a rough starting number. It's not about finding the "perfect" amount — it's about having a number instead of a guess.

If you'd like help running this for your own situation, just reply, or grab time here: [BOOKING LINK].

Jackson Latimore
Founder | Protection & Retirement Advisor
Latimore Life & Legacy LLC
[PHONE]

To stop receiving these emails, reply "unsubscribe." [Business address footer required.]

---

**Day 5 Email — Social Proof**
Subject: Why local families work with us

Hi {{first_name}},

A quick note on who we are: Latimore Life & Legacy is based right here in Central Pennsylvania, and we're proud to support PAHS through sponsorship and community outreach. We believe protection planning works best when it's personal, local, and pressure-free.

That's the same approach we bring to every family we work with — including yours, whenever you're ready.

If you have questions in the meantime, just reply. If you'd like to talk, here's my booking link: [BOOKING LINK].

Jackson Latimore
Founder | Protection & Retirement Advisor
Latimore Life & Legacy LLC
[PHONE]

To stop receiving these emails, reply "unsubscribe." [Business address footer required.]

---

**Day 10 Email — Soft Ask**
Subject: Want a second set of eyes on your plan, {{first_name}}?

Hi {{first_name}},

No pressure here, just an offer: if it would help to have a second set of eyes on your current coverage (or lack of one), I'm glad to take a look with you. It's a short, no-obligation conversation, usually 15–20 minutes.

You can book directly here: [BOOKING LINK], or just reply and we'll find a time.

Jackson Latimore
Founder | Protection & Retirement Advisor
Latimore Life & Legacy LLC
[PHONE]

To stop receiving these emails, reply "unsubscribe." [Business address footer required.]

---

**Day 17 Email — Urgency Nudge**
Subject: What waiting usually costs

Hi {{first_name}},

Here's something worth knowing: the biggest factors in what coverage costs are age and health, and both only move in one direction over time. That's not a reason to panic, it's just a reason not to let "someday" become "never."

If you've been meaning to take the next step, there's no better time than now, while nothing has changed yet. Book a short conversation here: [BOOKING LINK].

Jackson Latimore
Founder | Protection & Retirement Advisor
Latimore Life & Legacy LLC
[PHONE]

To stop receiving these emails, reply "unsubscribe." [Business address footer required.]

---

**Day 30 Email — Re-engagement**
Subject: Still here when you're ready, {{first_name}}

Hi {{first_name}},

It's been a little while, so I wanted to check back in with something useful rather than just a reminder: if your situation has changed at all (new job, new home, growing family), it might be worth a fresh look at your protection plan.

No pressure, and no judgment if now still isn't the right time. I'm here when it is. Reply anytime, or book here: [BOOKING LINK].

Jackson Latimore
Founder | Protection & Retirement Advisor
Latimore Life & Legacy LLC
[PHONE]

To stop receiving these emails, reply "unsubscribe." [Business address footer required.]

## Six Text Message Companions

**Day 0 Text:** Hi {{first_name}}, this is Jackson with Latimore Life & Legacy. Got your info — thanks for reaching out. I'll send a few short, useful notes over the next few weeks. Want to talk sooner? [BOOKING LINK] Reply STOP to opt out.

**Day 2 Text:** Quick tip from Latimore Life & Legacy: estimate your coverage need by adding (years of income to replace) + (debts) + (final expenses). Questions? Just reply. Reply STOP to opt out.

**Day 5 Text:** Latimore Life & Legacy is proud to support PAHS and local families — that's the same care we bring to every client. Questions anytime, just reply. Reply STOP to opt out.

**Day 10 Text:** {{first_name}}, want a second set of eyes on your protection plan? No pressure, 15 minutes: [BOOKING LINK]. Reply STOP to opt out.

**Day 17 Text:** Coverage cost is mostly driven by age and health — both only move one way over time. If you've been meaning to look into it, now's a good time: [BOOKING LINK]. Reply STOP to opt out.

**Day 30 Text:** Hi {{first_name}}, checking back in — if anything's changed (new job, home, family), it might be worth a fresh look at your plan. Reply anytime, or [BOOKING LINK]. Reply STOP to opt out.

## Automation Rules + Manual Task Logic

1. **Trigger:** New lead created and source captured.
2. **Actions immediately on entry:**
   - Apply tags: source tag + sequence tag + `stage_new`
   - Send Day 0 email and Day 0 text
   - Schedule remaining touches (Day 2, 5, 10, 17, 30)
3. **Conditional branches:**
   - **Books a call:** stop sequence immediately, move pipeline stage to `Booked`, create a reminder task for Jackson to prep for the call.
   - **Replies at any point:** pause automation, move pipeline stage to `Engaged`, hand off to manual follow-up.
   - **Opts out:** stop all messaging immediately, tag `Opted Out`, remove from all scheduled sends.
4. **No-response rule:** If no reply and no booking after Day 10, create a manual task for Jackson with a short call-script outline ("Hi, following up on the note I sent, did it reach you okay? Happy to answer anything by phone.").
5. **Re-engagement:** At Day 30, if still no engagement, tag `Cold` and move to a long-term nurture list (quarterly touch, not daily drip).

**Pseudo-flow:**
```
Lead comes in → tag (source + sequence + stage_new) → Day 0 send
   → scheduled drip (Day 2, 5, 10, 17, 30)
      → IF books: stop drip → stage Booked → reminder task
      → IF replies: pause drip → stage Engaged → manual follow-up
      → IF opts out: stop all → tag Opted Out
      → IF no reply/booking by Day 10: manual call task
      → IF no engagement by Day 30: tag Cold → long-term nurture list
```

## KPIs to Track

| KPI | Target | How to Measure | Weekly Action if Below Target |
|---|---|---|---|
| Email open rate | 35%+ | CRM email open tracking | Test a more specific subject line (name the benefit, not the brand) |
| Click-through rate | 3–8% | CRM link tracking on `[BOOKING LINK]` and reply prompts | Simplify to one CTA per email, move it higher in the message |
| Reply rate | 5%+ | CRM reply/thread tracking | Add a direct question at the end of the email instead of a statement |
| Booking conversion | 10–20% | Bookings attributed to sequence tag | Shorten the ask in the Soft Ask (Day 10) email |
| Sequence completion | 80%+ | % of entered leads reaching Day 30 without opting out | Check for unsubscribe spikes after a specific day and revise that touch |
| Cold lead revival | 5–10% | Re-engaged leads from the `Cold` tag over a rolling 90 days | Add a one-time manual check-in call for the top 10 `Cold` leads |

**Weekly review checklist (10 minutes):**
1. Pull open/click/reply rates for the week
2. Scan for any opt-outs and note which touch preceded them
3. Check for leads stuck past Day 10 with no task created
4. Confirm no booked/replied leads are still receiving scheduled sends
5. Note any `Cold` leads from 90+ days ago for a manual revival check-in

**A/B tests to run:** (1) Subject lines — benefit-led ("A simple way to estimate what your family needs") vs. name-led ("Jackson here, quick note"). (2) CTA phrasing — "Book a time" vs. "Just reply" as the lower-friction ask in Day 0/2/5.

## Compliance

Include opt-out language ("Reply STOP to opt out") on every text, and an unsubscribe instruction plus business address footer on every email, per CAN-SPAM/TCPA. No specific rates, index returns, or policy values are guaranteed in any touch above — all phrased as illustrative or informational only.

## Bottom Line

A lead comes in and is immediately tagged by source and assigned a sequence; six spaced, plain-English touches over 30 days build trust and invite a low-pressure review; a reply or booking pulls the lead out of automation and into a manual task; a lead that goes quiet by Day 30 is tagged Cold and moved to long-term nurture instead of being dropped.

---

> ⚠️ **Still blocking launch:** `phone_number` (`[PHONE]` / `(###) ###-####`), `booking_link` (`[BOOKING LINK]` / `https://your-booking-link.com`), and `crm_name` remain placeholders. Once these are set, the automation rules above are ready to configure in the CRM as written.
