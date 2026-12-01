# Latimore Life & Legacy — Email Drip Campaign System
**Addendum to the Business + Marketing Plan**
**Drafted:** December 1, 2026

> DRAFT: PENDING HUMAN APPROVAL. Nothing below is wired into a live CRM or sent to any contact. This is copy and logic for Jackson to review, adjust, and approve before any automation is turned on.
> **Still blocking launch:** `phone_number`, `booking_link`, and `crm_name` are still placeholders in the app config (`app/page.tsx`) and below. Swap them in before enabling sends.

---

## 1. Overview — Why This Drip Exists

A single follow-up rarely earns trust from a family making a protection decision. Most people need to see Latimore Life & Legacy show up more than once, with something useful each time, before they're ready to talk. This sequence spaces six touches over 30 days so every lead — however they found us — gets a consistent, no-pressure nurture path: welcomed, educated, shown local proof, invited to a low-pressure review, reminded gently of the cost of waiting, and re-engaged if they've gone quiet. The goal isn't to pressure anyone into a sale; it's to stay helpful and local long enough that when they're ready, Latimore is the easy, trusted call.

---

## 2. Six-Stage Framework

| Stage | Day | Purpose |
|---|---|---|
| **Welcome** | 0 | Confirm receipt, set expectations, no pressure |
| **Education** | 2 | Teach one simple framework for estimating coverage needs |
| **Social Proof** | 5 | Local/community credibility (PAHS support, service area) |
| **Soft Ask** | 10 | Invite a low-pressure review |
| **Urgency Nudge** | 17 | Explain the real cost of waiting, without fear tactics |
| **Re-engagement** | 30 | Add fresh value, reopen the loop if quiet |

---

## 3. Trigger Sources → Sequence Assignment

| Lead Source | Sequence | Primary Intent | CRM Tags | Entry Criteria | Exit Criteria |
|---|---|---|---|---|---|
| PAHS QR code / community events | Family Protection / Community Trust | Build trust via community proof, move to a review | `src_pahs_qr`, `seq_family_protection`, `stage_new` | Scanned QR or attended event and left contact info | Booked, replied, or opted out |
| Website consultation form | General Protection Review | Diagnose needs, invite a review | `src_website`, `seq_general_review`, `stage_new` | Submitted site form | same |
| Ethos quote request | Fast Term / Living Benefits | Move a quote request to a booked conversation | `src_ethos`, `seq_fast_term`, `stage_new` | Requested an online quote | same |
| Retirement / annuity inquiry | Annuity / Safe Money | Educate on options, invite a review (no guarantees stated) | `src_retirement`, `seq_safe_money`, `stage_new` | Asked about retirement income or an existing annuity | same |
| Facebook DM "PROTECT" | Life Insurance Education | Educate a cold DM lead, warm to a conversation | `src_fb_dm`, `seq_life_ed`, `stage_new` | Sent "PROTECT" via Facebook DM | same |
| Google Business Profile | Local Trust / Policy Review | Convert local-search intent into a review | `src_gbp`, `seq_local_review`, `stage_new` | Messaged or called from GBP listing | same |

Every tag set is `source` + `sequence` + `stage`, applied together so a lead's full path is visible in one glance (e.g., `src_pahs_qr, seq_family_protection, stage_engaged`).

---

## 4. 30-Day Lead Nurture Sequence

| Day | Stage | Channel | Theme / Angle | Primary Goal | CTA | Personalization |
|---|---|---|---|---|---|---|
| 0 | Welcome | Email + Text | Confirm receipt, set expectations | Reassure, no pressure | Reply or book: {booking_link} | {{first_name}} |
| 2 | Education | Email + Text | Simple coverage-need framework (income, debts, years of support, final costs) | Teach one useful idea | Reply with questions or book | {{first_name}} |
| 5 | Social Proof | Email + Text | Local/community credibility (PAHS sponsorship, service area) | Build trust through local proof | Book a review | {{first_name}} |
| 10 | Soft Ask | Email + Text | Invite a short, no-pressure review | Get a review on the calendar | Book: {booking_link} | {{first_name}} |
| 17 | Urgency Nudge | Email + Text | The real cost of waiting (no fear language) | Create gentle momentum | Book or reply | {{first_name}} |
| 30 | Re-engagement | Email + Text | Fresh value, reopen the loop | Re-open contact if quiet | Reply "PROTECT" or book | {{first_name}} |

**Timing adjustments:** If a lead replies at any point, pause the automated sequence immediately and move to manual follow-up (tag `stage_engaged`). If a lead books, stop the sequence entirely regardless of day.

---

## 5. Six Email Drafts (Plug-and-Play)

**Day 0 Email — Welcome**
Subject: Thanks for reaching out, {{first_name}}
Hi {{first_name}},
Thanks for getting in touch with Latimore Life & Legacy. I wanted to reach out personally and let you know what to expect: no pressure, no jargon, just a conversation about your family's situation whenever you're ready.
Over the next few weeks I'll send a few short, useful notes. If you'd rather just talk now, grab a time here: {booking_link}
Jackson Latimore
Founder | Protection & Retirement Advisor
Latimore Life & Legacy LLC
{phone_number}
To stop receiving emails, reply "unsubscribe." [Business Mailing Address]

**Day 2 Email — Education**
Subject: One simple way to estimate what your family needs
Hi {{first_name}},
A quick, useful framework: add up your family's outstanding debts, the years of income they'd need replaced, and your estimated final expenses. That rough number is a good starting point for a coverage conversation — no guesswork required.
If you'd like help running your own numbers, I'm happy to walk through it together: {booking_link}
Jackson Latimore
Founder | Protection & Retirement Advisor
Latimore Life & Legacy LLC
{phone_number}
To stop receiving emails, reply "unsubscribe." [Business Mailing Address]

**Day 5 Email — Social Proof**
Subject: Why local matters to us
Hi {{first_name}},
Latimore Life & Legacy is proud to support PAHS through sponsorship, community outreach, and direct mail campaigns right here in our service area. We're not a call center — we're your neighbors, and we want every family nearby to have a plan that actually fits their life.
If you'd like to see what that looks like for your family, let's talk: {booking_link}
Jackson Latimore
Founder | Protection & Retirement Advisor
Latimore Life & Legacy LLC
{phone_number}
To stop receiving emails, reply "unsubscribe." [Business Mailing Address]

**Day 10 Email — Soft Ask**
Subject: Would a quick review help?
Hi {{first_name}},
No pressure at all — just an open door. If it would help to have a short, no-obligation review of where your family's protection stands today, I'd be glad to walk through it with you.
Pick a time that works here: {booking_link}
Jackson Latimore
Founder | Protection & Retirement Advisor
Latimore Life & Legacy LLC
{phone_number}
To stop receiving emails, reply "unsubscribe." [Business Mailing Address]

**Day 17 Email — Urgency Nudge**
Subject: One thing worth thinking about
Hi {{first_name}},
Most families don't plan to wait — life just gets busy, and the conversation keeps slipping. The honest truth: health and age are the two things that can make coverage harder or costlier to get later. Neither moves in your favor by waiting.
If now feels right, even a short call can clear this off your list: {booking_link}
Jackson Latimore
Founder | Protection & Retirement Advisor
Latimore Life & Legacy LLC
{phone_number}
To stop receiving emails, reply "unsubscribe." [Business Mailing Address]

**Day 30 Email — Re-engagement**
Subject: Still here if you need us
Hi {{first_name}},
I know life gets full, so no worries if now still isn't the right time. If anything has changed — a new home, a new baby, a new job — and you'd like a fresh look, just reply "PROTECT" and I'll follow up personally, or book a time directly: {booking_link}
Jackson Latimore
Founder | Protection & Retirement Advisor
Latimore Life & Legacy LLC
{phone_number}
To stop receiving emails, reply "unsubscribe." [Business Mailing Address]

*Compliance: Life insurance products are subject to underwriting approval. Not available in all states. No specific rates, guarantees, or policy values are stated in this sequence.*

---

## 6. Text Message Companions

**Day 0 Text:** Hi {{first_name}}, this is Jackson with Latimore Life & Legacy. Thanks for reaching out — no pressure, just here when you're ready. Book anytime: {booking_link} Reply STOP to opt out.

**Day 2 Text:** Quick tip from Latimore Life & Legacy: add up debts + years of income support + final costs for a rough coverage number. Want help running yours? Reply PROTECT. Reply STOP to opt out.

**Day 5 Text:** Proud to support PAHS and local families here in our community. Want a no-pressure look at your own plan? Book here: {booking_link} Reply STOP to opt out.

**Day 10 Text:** Hi {{first_name}}, would a quick, no-obligation review help? Book a time here: {booking_link} Reply STOP to opt out.

**Day 17 Text:** Just a gentle thought: health and age don't get easier to qualify on by waiting. A short call can take this off your list: {booking_link} Reply STOP to opt out.

**Day 30 Text:** Hi {{first_name}}, still here if anything's changed — new home, baby, job. Reply PROTECT or book: {booking_link} Reply STOP to opt out.

---

## 7. Automation Rules + Manual Task Logic

1. **Trigger:** New lead created and source captured in {crm_name}.
2. **Actions on entry:** Apply source + sequence + stage tags → send Day 0 email + text → schedule remaining touches (Day 2, 5, 10, 17, 30).
3. **Conditional branches:**
   - **Books a call** → stop sequence immediately, move pipeline stage to `Booked`, create a reminder task for Jackson.
   - **Replies** → pause automation for manual follow-up, move stage to `Engaged`.
   - **Opts out** → stop all messaging immediately, tag `Opted Out`.
4. **No-response rule:** If no reply and no booking after Day 10, create a manual call task for Jackson with a short script: *"Hi [Name], following up on the note I sent about your family's protection — is now a bad time, or would a quick call help?"*
5. **Re-engagement:** At Day 30, if still no engagement, tag `Cold` and move to a long-term (quarterly) nurture list rather than continuing active touches.

**Pseudo-flow:**
`Lead comes in → source tagged → sequence assigned → Day 0–30 drip → [reply/book/no-response branch] → task created → pipeline stage updated`

---

## 8. KPIs to Track

| KPI | Target | How to Measure in {crm_name} | Weekly Action if Below Target |
|---|---|---|---|
| Email open rate | 35%+ | Email open tracking per sequence | Test new subject lines |
| Click-through rate | 3–8% | Link clicks on {booking_link} | Tighten CTA placement/wording |
| Reply rate | 5%+ | Replies tagged per sequence | Shorten copy, ask a direct question |
| Booking conversion | 10–20% | Bookings / leads entering sequence | Move soft ask earlier, test urgency copy |
| Sequence completion | 80%+ | Leads reaching Day 30 without opt-out | Check for high opt-out points |
| Cold lead revival | 5–10% | `Cold` leads re-engaging after Day 30 | Refresh Day 30 value offer |

**Weekly review checklist (10 minutes):**
1. Pull open/click/reply rates by sequence.
2. Check bookings vs. leads entered this week.
3. Scan for leads stuck past Day 10 with no task created.
4. Confirm no opted-out contact received a message.
5. Note one thing to A/B test next week.

**Two A/B tests to run:** (1) Subject lines — direct ("Your family protection quote: next step") vs. warm ("Thanks for reaching out, {{first_name}}"). (2) CTA phrasing — "Book a time" vs. "Reply PROTECT" as the primary ask.

---

## Bottom Line

A lead comes in from any source, gets tagged by origin and sequence, moves through a 30-day drip of six spaced, useful touches, and is routed to a booking, a manual follow-up task, or a long-term nurture list the moment they respond — so no family that reached out to Latimore Life & Legacy falls through the cracks, and no automation keeps messaging someone who has booked, replied, or opted out.
