# Latimore Life & Legacy Daily Marketing Command Brief
**Date:** Friday, December 18, 2026

> DRAFT: PENDING HUMAN APPROVAL. Jackson reviews and performs every post, send, and publish. Nothing below has been sent or scheduled.
> Season note: this is year-end review week. Many families are already thinking about "starting the new year right" — lean into that without using urgency or fear language.

---

## 1. Facebook / Google Business Profile Post

**Facebook**
As this year winds down, a lot of families are doing the same thing: taking stock of what matters and what's left on the list. 💙
Latimore Life & Legacy is proud to support PAHS through sponsorship and community outreach, and one of our favorite parts of this season is helping Coal Region families close out the year with their protection plan actually handled — not just thought about.
If "review our life insurance" has been on your list since last January, here's a calm way to finally check it off before the new year starts.
👉 Scan the QR code on our PAHS postcard, or DM "PROTECT" and we'll take it from there.
#TheBeatGoesOn

**Google Business Profile**
Closing out the year? Make sure your family's protection plan is closed out too. Latimore Life & Legacy helps Schuylkill, Luzerne, and Northumberland County families with life insurance, mortgage protection, and final expense planning — simple, no-pressure, and proud to support PAHS. Scan the QR code on our community mailer or message us to start a quick review.

**Image idea:** Navy/gold graphic using the real uploaded logo file (do not recreate), a calendar-page or "year in review" visual motif, large QR code, and the line "Close out the year with your family protected."

**UTM label:** `utm_source=facebook&utm_medium=social&utm_campaign=pahs_protect_dec26_d18` (GBP: `utm_source=gbp&utm_medium=post&utm_campaign=pahs_protect_dec26_d18`)

**Fact check:** PAHS sponsorship and outreach come from the campaign proof point on file. No statistics, rates, or testimonials used. Compliance: no guarantees, no superlatives, no non-appointed carriers named.

---

## 2. Client Education Tip: Review Your Plan *Before* You Need It

**Social caption:** Year-end is a natural checkpoint, not just for budgets but for protection plans too. A short review can confirm who's covered, who your beneficiaries are, and whether the plan still fits where your family is today. Today's small step: write down the names of the people who'd be affected if your income stopped. Then scan the QR code or DM "PROTECT" and we'll help you look it over before the new year.

**SMS:** Latimore Life & Legacy year-end tip: before the new year starts, list who relies on your income — that's the first step to knowing if your plan still fits. Want help? Reply PROTECT. Reply STOP to opt out.

**Talking point:** "The easiest time to review a protection plan is during a calm moment like year-end — not during a hard one."

---

## 3. New-Lead Follow-Up (Source: QR / Facebook / GBP / referral / community event / postcard / direct mail, Stage: New Lead)

**SMS:** Hi [First Name], this is Jackson with Latimore Life & Legacy. Thanks for reaching out about a family protection quote. Would a quick call work this week? Reply "CALL" or "EMAIL" and I'll take it from there. Reply STOP to opt out.

**Email**
Subject: Your family protection quote — next step
Hi [First Name],
Thanks for reaching out through the PAHS community campaign. With the year winding down, I'd like to make this easy: a short, no-pressure conversation about your family's situation and a few options to consider before the new year starts.
Reply with a time that works, or use my booking link: [BOOKING LINK — still a placeholder].
Jackson Latimore | Founder | Protection & Retirement Advisor | Latimore Life & Legacy LLC | [PHONE — still a placeholder]
To stop receiving emails, reply "unsubscribe." [Business address footer required.]

**Messenger/DM:** Hi [First Name]! Thanks for your interest in a family protection quote. Would a quick call or a short message exchange be easier before the end of the year? Either works for me.

**Supabase next status:** `contacted` (attempt 1), `last_touch_at = now()`, `next_followup_at = +2 days`.

---

## 4. PAHS / Community Campaign Action

1. **Today's action:** Publish the post above with the tracked QR link, and send the Ethos postcard/direct-mail piece with QR code to 10 PAHS-connected contacts who haven't been touched this quarter.
2. **Why it matters:** Ties the physical postcard/direct-mail touchpoint to digital capture — moving contacts from awareness to interest to capture before year-end.
3. **Tracking instruction:** QR destination carries `utm_source=pahs_postcard&utm_medium=qr&utm_campaign=pahs_protect_dec26`. Use a distinct UTM per channel. Log scans, form submits, and "PROTECT" DMs in Supabase.
4. **Follow-up trigger:** Any new capture gets a first touch within 1 business hour on a weekday; a reply or booking moves the lead toward conversion.
5. **Metric to review tomorrow:** QR scans, form submits, scan-to-lead rate, "PROTECT" DMs, and calls booked.

---

## 5. Referral Prompt

**Text:** Hi [Name], hope your week's going well heading into the holidays. I'm helping local families close out the year with their protection plans actually reviewed, not just on the to-do list. If a friend or fellow PAHS family comes to mind, I'd be glad to help them too. They can scan the QR code or DM "PROTECT." Thank you for trusting me with your family.

**Social:** Know a family who's been meaning to review their protection plan before the new year? Send them our way. Scan the QR code or DM "PROTECT." Helping one more family protect what matters helps our whole community. 💙

**In-person:** "If you know another family who'd like a simple, no-pressure look at their protection before the new year, I'd be honored to help. Want me to send them a note, or would you rather pass along my card?"

**Referral card:** *Know a family who should have a plan? Scan, or DM "PROTECT."*

---

## 6. Top 3 Business Priorities

| # | Priority | Why it matters | Concrete action | Expected result | Owner |
|---|---|---|---|---|---|
| 1 | **Trust:** Publish the year-end PAHS community post | Visible, local, non-salesy proof builds authority during a high-attention week | Approve and post the FB + GBP copy above today | Engagement and QR scans | Jackson |
| 2 | **Leads:** Clear the follow-up queue before the holiday slowdown | Speed-to-lead drives booked conversations; momentum stalls over the holidays if leads sit untouched | Contact every unworked lead today; set `next_followup_at` for anyone who doesn't respond | Booked conversations before year-end | Jackson |
| 3 | **Authority system:** Close the remaining launch blockers | The email/SMS drip and lead-capture flow can't go fully automated until core details are real | Supply the real phone number, booking link, and CRM name so the drip (see addendum) can launch in January | A live, trackable nurture system ready for Q1 | Jackson / Ops |

---

## 7. Tracking Notes for Supabase

- Fields: `source`, `utm_campaign`, `utm_medium`, `pipeline_stage`, `first_touch_at`, `last_touch_at`, `next_followup_at`, `owner`.
- Stages: New Lead, Nurturing, Engaged, Booked, No Response, Closed Won, Closed Lost, Opted Out, Cold.
- Tag every record with source + campaign + stage. Stop messaging on booking, pause on reply for manual follow-up, stop all on opt-out.
- Live Supabase data was not queried in this run. Lead counts and QR-scan totals must be pulled manually for today's review.

## 8. Tomorrow's Review Questions

1. How many QR scans and form submits came from PAHS materials today?
2. How many new leads were contacted within 1 business hour?
3. Which channel (FB, GBP, DM, postcard) produced the most captures?
4. Which leads are approaching Day 10 with no reply and need a manual call before the holidays?
5. Did any referral conversations start this week?

---

## Addendum: Email Drip Campaign System (Latimore OS)

Today's brief includes the **first full draft** of the six-stage, 30-day nurture sequence (Day 0 Welcome, 2 Education, 5 Social Proof, 10 Soft Ask, 17 Urgency Nudge, 30 Re-engagement) — complete trigger-source mapping, all six email drafts, all six SMS companions, automation rules, and KPI targets. See `docs/email-drip-campaign-system.md`.

**Still blocking launch:** `phone_number`, `booking_link`, and `crm_name` remain placeholders throughout both this brief and the addendum. Everything is otherwise copy-complete and ready to go live as soon as those three details are supplied.
