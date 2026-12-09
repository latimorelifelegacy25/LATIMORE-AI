# Latimore Life & Legacy Daily Marketing Command Brief
**Date:** Wednesday, December 9, 2026

> DRAFT: PENDING HUMAN APPROVAL. Jackson reviews and performs every post, send, and publish. Nothing below has been sent or scheduled.

---

## 1. Facebook / Google Business Profile Post

**Facebook**
Winter has a way of putting "someday" plans on the calendar for real. 💙
Latimore Life & Legacy is proud to stand behind PAHS through sponsorship and community outreach, and this season we want every family connected to that community to have a protection plan that actually fits their life.
A review takes a few quiet minutes, no pressure, no sales pitch, just a clear picture of where you stand.
👉 Scan the QR code on our PAHS postcard, or DM "PROTECT" and we'll take it from there.
#TheBeatGoesOn

**Google Business Profile**
Proud to support PAHS and the families of our community. Life insurance, mortgage protection, final expense planning, and legacy planning don't have to be complicated. Scan the QR code on our community mailer or message us to start a simple, pressure-free protection review this winter.

**Image idea:** Navy/gold graphic with the real uploaded logo file (do not recreate), a winter-themed PAHS postcard mock-up, large QR code, and the line "Protecting Today. Securing Tomorrow."

**UTM label:** `utm_source=facebook&utm_medium=social&utm_campaign=pahs_protect_dec26_d09` (GBP: `utm_source=gbp&utm_medium=post`)

**Fact check:** PAHS sponsorship and outreach reflect the campaign proof point supplied by Jackson. No statistics, rates, or testimonials used. Compliance: no guarantees, no superlatives, no non-appointed carriers named.

---

## 2. Client Education Tip: Review Your Plan *Before* You Need It

**Social caption:** Insurance is easiest to set up when life is calm. A short review can confirm who's covered, who your beneficiaries are, and whether the plan still fits your budget. Today's small step: write down the names of the people who'd be affected if your income stopped. Then scan the QR code or DM "PROTECT" and we'll help you look it over.

**SMS:** Latimore Life & Legacy tip: it's easier to review your family's protection plan before you need it. Small step today: list who relies on your income. Want help? Reply PROTECT. Reply STOP to opt out.

**Talking point:** "A plan reviewed while life is calm means nobody has to figure it out during a hard moment."

---

## 3. New-Lead Follow-Up (Source: QR / PAHS community campaign, Stage: New Lead)

**SMS:** Hi [First Name], this is Jackson with Latimore Life & Legacy. Thanks for scanning the PAHS postcard and asking about a family protection quote. Would a quick call work today or tomorrow? Reply "CALL" or "EMAIL" and I'll take it from there. Reply STOP to opt out.

**Email**
Subject: Your family protection quote: next step
Hi [First Name],
Thanks for reaching out through the PAHS community campaign. I'd like to keep this easy: a short, no-pressure conversation about your family's situation and a few options to consider.
Reply with a time that works, or use my booking link: [BOOKING LINK, still a placeholder].
Jackson Latimore | Founder | Protection & Retirement Advisor | Latimore Life & Legacy LLC | [PHONE, still a placeholder]
To stop receiving emails, reply "unsubscribe." [Business address footer required.]

**Messenger/DM:** Hi [First Name]! Thanks for your interest in a family protection quote through the PAHS campaign. Would a quick call or a short message exchange be easier? Either is fine.

**Supabase next status:** `contacted` (attempt 1), `last_touch_at = now()`, `next_followup_at = +2 days`.

---

## 4. PAHS / Community Campaign Action

1. **Today's action:** Publish the post above with the tracked QR link, and send the Ethos postcard image with QR to 10 PAHS-connected contacts.
2. **Why it matters:** Ties the physical postcard/direct-mail touchpoint to digital capture (awareness → interest → capture).
3. **Tracking:** QR destination carries `utm_source=pahs_postcard&utm_medium=qr&utm_campaign=pahs_protect_dec26`; use a separate UTM per channel. Log scans, form submits, and "PROTECT" DMs in Supabase.
4. **Follow-up trigger:** Any new capture is contacted within 1 business hour. A reply or booking moves the lead to conversion.
5. **Metric for tomorrow:** QR scans, form submits, scan-to-lead rate, "PROTECT" DMs, calls booked.

---

## 5. Referral Prompt

**Text:** Hi [Name], hope you're doing well as the year winds down. I'm helping local families review their protection plans before they need them. If a friend or fellow PAHS family comes to mind, I'd be glad to help. They can scan the QR code or DM "PROTECT." Thank you for trusting me.

**Social:** Know a family who's been meaning to review their protection plan? Send them our way. Scan the QR code or DM "PROTECT." Helping one family protect what matters helps our whole community. 💙

**In-person:** "If you know another family who'd like a simple, no-pressure look at their protection, I'd be honored to help. Want me to send them a note, or would you rather pass along my card?"

**Referral card:** *Know a family who should have a plan? Scan, or DM "PROTECT."*

---

## 6. Top 3 Business Priorities

| # | Priority | Why | Action | Expected result | Owner |
|---|---|---|---|---|---|
| 1 | **Trust:** publish the PAHS community post | Visible local proof builds authority | Approve and post FB + GBP post today | Engagement and QR scans | Jackson |
| 2 | **Leads:** same-day follow-up on every new capture | Speed-to-lead drives booking | Send SMS/email/DM within 1 business hour of capture | Booked conversations | Jackson |
| 3 | **Authority system:** finish the email drip launch | Drip copy is now complete; `phone_number`, `booking_link`, and `crm_name` are the only remaining blockers | Fill in the three placeholders in `docs/email-drip-campaign-system.md` and load the sequence into the CRM | A live, trackable 30-day nurture drip | Jackson / Ops |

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

The full six-stage, 30-day drip — trigger-source mapping, the day-by-day table, all six email drafts, all six SMS companions, CRM automation rules, and KPI targets — is now written out in full in `docs/email-drip-campaign-system.md`.

**Still blocking launch:** `phone_number`, `booking_link`, and `crm_name` remain placeholders (see prior briefs: `daily-brief-2026-10-01.md`, `briefs/2026-10-10-daily-marketing-brief.md`). Everything else in the sequence is copy-ready.
