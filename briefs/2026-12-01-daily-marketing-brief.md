# Latimore Life & Legacy Daily Marketing Command Brief
**Date:** Tuesday, December 1, 2026

> DRAFT: PENDING HUMAN APPROVAL. Jackson reviews and performs every post, send, and publish. Nothing below has been sent or scheduled.

---

## 1. Facebook / Google Business Profile Post

**Facebook**
December brings a different kind of to-do list — gifts, gatherings, closing out the year. It's also a good moment to ask one quiet question: if something happened to you, would your family know exactly what to do?
Latimore Life & Legacy is proud to support PAHS through sponsorship and community outreach, and we want every family connected to this community heading into the new year with a plan, not just a hope.
A short, no-pressure protection review can be this month's easiest win.
👉 Scan the QR code on our PAHS postcard, or DM "PROTECT" and we'll take it from there.
#TheBeatGoesOn

**Google Business Profile**
Closing out the year? Make sure your family's protection plan is closed out too. Life insurance, mortgage protection, and final expense planning don't have to be complicated — scan the QR code on our community mailer or message us to start a simple, pressure-free review.

**Image idea:** Navy/gold graphic with the real uploaded logo file (do not recreate), a postcard mock-up, large QR code, and the line "Close Out the Year With a Plan in Place."

**UTM label:** `utm_source=facebook&utm_medium=social&utm_campaign=pahs_protect_dec26_d01` (GBP: `utm_source=gbp&utm_medium=post`)

**Fact check:** PAHS sponsorship and outreach come from the campaign proof point supplied by Jackson. No statistics, testimonials, rates, or guarantees used. No non-appointed carriers named.

---

## 2. Client Education Tip: Review Your Plan *Before* You Need It

**Social caption:** Insurance is easiest to set up when life is calm. A short review can confirm who is covered, who your beneficiaries are, and whether the plan still fits your budget heading into the new year. Today's small step: write down the names of the people who would be affected if your income stopped. Then scan the QR code or DM "PROTECT" and we'll help you look it over.

**SMS:** Latimore Life & Legacy tip: it's easier to review your family's protection plan before you need it. Small step today: list who relies on your income. Want help? Reply PROTECT. Reply STOP to opt out.

**Talking point:** "A plan reviewed while life is calm means nobody has to figure it out during a hard moment."

---

## 3. New-Lead Follow-Up (Source: QR / PAHS community campaign, Stage: New Lead)

**SMS:** Hi [First Name], this is Jackson with Latimore Life & Legacy. Thanks for scanning the PAHS postcard and asking about a family protection quote. Would a quick call work today or tomorrow? Reply "CALL" or "EMAIL" and I'll take it from there. Reply STOP to opt out.

**Email**
Subject: Your family protection quote: next step
Hi [First Name],
Thanks for reaching out through the PAHS community campaign. I'd like to keep this easy: a short, no-pressure conversation about your family's situation and a few options to consider before the new year.
Reply with a time that works, or use my booking link: [BOOKING LINK, still a placeholder].
Jackson Latimore | Founder | Protection & Retirement Advisor | Latimore Life & Legacy LLC | [PHONE, still a placeholder]
To stop receiving emails, reply "unsubscribe." [Business address footer required.]

**Messenger/DM:** Hi [First Name]! Thanks for your interest in a family protection quote through the PAHS campaign. Would a quick call or a short message exchange be easier? Either is fine.

**Supabase next status:** `contacted` (attempt 1), `last_touch_at = now()`, `next_followup_at = +2 days`.

---

## 4. PAHS / Community Campaign Action

1. **Today's action:** Publish the post above with the tracked QR link, and send the Ethos postcard image with QR to 10 PAHS-connected contacts as a year-end check-in.
2. **Why it matters:** Ties the physical postcard/direct-mail touchpoint to digital capture (awareness → interest → capture) during a season when families are naturally thinking about the year ahead.
3. **Tracking:** QR destination carries `utm_source=pahs_postcard&utm_medium=qr&utm_campaign=pahs_protect_dec26`; use a separate UTM per channel. Log scans, form submits, and "PROTECT" DMs in Supabase.
4. **Follow-up trigger:** Every capture gets a first touch within 1 business hour. Reply or booking moves the lead toward conversion.
5. **Metric for tomorrow:** QR scans, form submits, scan-to-lead rate, "PROTECT" DMs, calls booked.

---

## 5. Referral Prompt

**Text:** Hi [Name], hope your week is off to a good start. I'm helping local families close out the year with their protection plans reviewed. If a friend or fellow PAHS family comes to mind, I'd be glad to help. They can scan the QR code or DM "PROTECT." Thank you for trusting me.

**Social:** Know a family who's been meaning to review their protection plan before year-end? Send them our way. Scan the QR code or DM "PROTECT." Helping one family protect what matters helps our whole community. 💙

**In-person:** "If you know another family who'd like a simple, no-pressure look at their protection before the new year, I'd be honored to help. Want me to send them a note, or would you rather pass along my card?"

**Referral card:** *Know a family who should have a plan? Scan, or DM "PROTECT."*

---

## 6. Top 3 Business Priorities

| # | Priority | Why | Action | Expected result | Owner |
|---|---|---|---|---|---|
| 1 | **Trust:** publish the PAHS community post | Visible local proof builds authority, and year-end is a natural trust moment | Approve and post FB + GBP post today | Engagement and QR scans | Jackson |
| 2 | **Leads:** work every open lead before year-end | Speed-to-lead drives booking; fewer business days left in December | Contact all unworked leads within 1 business hour; set `next_followup_at` | Booked conversations | Jackson |
| 3 | **Authority system:** close launch blockers on the drip campaign | Placeholders still block turning on the 30-day email/text drip | Replace `phone_number`, `booking_link`, and `crm_name` in `app/page.tsx` and the drip copy; test scan → lead → Supabase row | Clean attribution and a live, launch-ready drip | Jackson / Ops |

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

---

## Addendum: Email Drip Campaign System (Latimore OS)

The full 30-day, six-stage drip — complete copy for all six emails and all six matching SMS texts, the trigger-source tagging map, CRM automation rules, and KPI targets — is now fully drafted in [`briefs/email-drip-campaign-system.md`](./email-drip-campaign-system.md), a paste-ready addendum to the Business + Marketing Plan.

**Still blocking launch:** `phone_number`, `booking_link`, and `crm_name` remain placeholders in both that document and `app/page.tsx`. Once Jackson supplies real values, the sequence is ready to load into the CRM.
