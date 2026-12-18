# Email Drip Campaign System — Addendum to the Latimore Life & Legacy Business + Marketing Plan

**Prepared for:** Latimore Life & Legacy LLC (Latimore OS)
**Owner:** Jackson Latimore, Founder | Protection & Retirement Advisor
**Status:** DRAFT — copy-complete, pending three launch inputs (`phone_number`, `booking_link`, `crm_name`) before go-live.

---

## 1. Overview — Why This Drip Exists

A single follow-up rarely earns trust. Most families need several small, spaced touches before they're ready to have a real conversation about protecting their income, their mortgage, or their legacy — and most leads who don't hear back within the first week are not "lost," they're just not ready yet. This sequence keeps Latimore Life & Legacy helpful, local, and top of mind for 30 days without pressure, so that when a family *is* ready, Jackson is the name they already trust.

## 2. The Six-Stage Framework

| Stage | Goal |
|---|---|
| **Welcome** | Confirm receipt, set expectations, remove anxiety about "what happens next" |
| **Education** | Teach one simple, useful framework for thinking about coverage |
| **Social Proof** | Build local/community credibility — PAHS support, not statistics or testimonials |
| **Soft Ask** | Invite a low-pressure review, make saying yes easy |
| **Urgency Nudge** | Explain the real cost of waiting, without fear-based language |
| **Re-engagement** | Add fresh value and reopen the loop for anyone who's gone quiet |

## 3. The 30-Day Cadence

| Day | Stage | One-line goal |
|---|---|---|
| 0 | Welcome | Confirm the lead's action was received and tell them what to expect next |
| 2 | Education | Give them a simple way to estimate what "enough coverage" looks like |
| 5 | Social Proof | Reinforce that Latimore is a known, trusted name in their own community |
| 10 | Soft Ask | Invite a short, no-pressure review call |
| 17 | Urgency Nudge | Name the real risk of an unprotected gap, plainly and without scare tactics |
| 30 | Re-engagement | Offer one new piece of value and reopen the conversation |

**If the lead replies or books at any point:** stop the remaining scheduled sends immediately. A reply pauses automation for manual follow-up (stage → Engaged); a booking stops the sequence entirely (stage → Booked). Never let an automated touch go out after a human has already responded.

---

## 4. Trigger Sources + Sequence Assignment Map

| Lead Source | Assigned Sequence | Primary Intent | CRM Tags | Entry Criteria | Exit Criteria |
|---|---|---|---|---|---|
| QR code / community (PAHS) events | Family Protection / Community Trust | Warm a community-sourced lead into a booked review | `src_pahs_qr`, `seq_family_protection`, `stage_new` | QR scan resolves to a form submit or DM | Booked, replied, or opted out |
| Website consultation form | General Protection Review | Move a self-identified prospect to a scheduled call | `src_website`, `seq_general_review`, `stage_new` | Form submitted with contact info | Booked, replied, or opted out |
| Quote request (e.g., term/Ethos-style quote tool) | Fast Term / Living Benefits | Convert a price-shopper into a real conversation | `src_quote_request`, `seq_fast_term`, `stage_new` | Quote request completed | Booked, replied, or opted out |
| Retirement / annuity inquiry | Annuity / Safe Money | Educate toward a pension-max or annuity-maximization conversation | `src_retirement`, `seq_safe_money`, `stage_new` | Inquiry tagged "retirement" or "annuity" | Booked, replied, or opted out |
| Facebook DM keyword ("PROTECT") | Life Insurance Education | Turn a soft social signal into a qualified lead | `src_fb_dm`, `seq_life_ed`, `stage_new` | DM contains trigger keyword | Booked, replied, or opted out |
| Google Business Profile message/review reply | Local Trust / Policy Review | Capture high-intent local-search traffic | `src_gbp`, `seq_local_review`, `stage_new` | GBP message received | Booked, replied, or opted out |

Every tag set is `source + sequence + stage`, applied together at entry so one glance at a contact's tags shows exactly where they came from and what they're receiving.

---

## 5. 30-Day Lead Nurture Table

| Day | Stage | Channel | Theme / Subject Angle | Primary Goal | CTA | Personalization Tokens |
|---|---|---|---|---|---|---|
| 0 | Welcome | Email + Text | "You're set — here's what happens next" | Confirm receipt, remove first-contact anxiety | Reply with a good time, or book directly | `[First Name]`, `[Booking Link]` |
| 2 | Education | Email | "A simple way to think about how much coverage you need" | Teach the income + debts + years-of-support + final-costs framework | Reply with questions, or book a review | `[First Name]`, `[Booking Link]` |
| 5 | Social Proof | Text | "Proud to support PAHS and families like yours" | Build local credibility without stats or testimonials | Reply PROTECT, or book | `[First Name]` |
| 10 | Soft Ask | Email | "Want a second set of eyes on your plan?" | Invite a short, no-pressure review call | Book a 15-minute review | `[First Name]`, `[Booking Link]` |
| 17 | Urgency Nudge | Email + Text | "What waiting actually costs" | Name the real risk of an unprotected gap, plainly | Book before rates/health change your options | `[First Name]`, `[Booking Link]` |
| 30 | Re-engagement | Email | "One more thing that might help" | Offer new value, reopen the loop for quiet leads | Reply or book — no pressure either way | `[First Name]`, `[Booking Link]` |

**Timing adjustment rule:** If a lead replies at any point, the next scheduled automated send is cancelled and the contact is handed to Jackson for manual follow-up. If a lead books at any point, all remaining sends for that contact are cancelled immediately, regardless of which day they're on.

---

## 6. Six Email Drafts (Plug-and-Play)

> Signature block used on every email:
> Jackson Latimore
> Founder | Protection & Retirement Advisor
> Latimore Life & Legacy LLC
> [PHONE — still a placeholder]
>
> To stop receiving these emails, reply "unsubscribe." [Business address footer required by CAN-SPAM.]

### Day 0 Email — Welcome
**Subject:** You're set — here's what happens next

Hi [First Name],

Thanks for reaching out to Latimore Life & Legacy. I wanted to confirm I received your information and let you know what happens from here.

Over the next few weeks I'll send a few short, useful notes — no pressure, no sales pitch, just the kind of information I'd want if I were in your shoes. If you'd rather skip ahead, you're always welcome to grab time directly on my calendar: [Booking Link].

Talk soon,
Jackson Latimore
Founder | Protection & Retirement Advisor
Latimore Life & Legacy LLC
[PHONE — still a placeholder]

To stop receiving these emails, reply "unsubscribe." [Business address footer required.]

---

### Day 2 Email — Education
**Subject:** A simple way to think about how much coverage you need

Hi [First Name],

One question I get a lot: "How much life insurance do I actually need?" Here's a simple framework, no spreadsheet required:

1. What income would stop if something happened to you?
2. What debts would still be due (mortgage, loans, etc.)?
3. How many years would your family need support to get steady?
4. What would final expenses cost today?

Add those up, and you've got a reasonable starting number. It's not perfect, but it's a real place to start — and it's usually the conversation that matters more than the exact dollar figure.

If you'd like a second set of eyes on the math, I'm happy to help: [Booking Link].

Jackson Latimore
Founder | Protection & Retirement Advisor
Latimore Life & Legacy LLC
[PHONE — still a placeholder]

To stop receiving these emails, reply "unsubscribe." [Business address footer required.]

---

### Day 5 Email — Social Proof
**Subject:** Why I sponsor PAHS

Hi [First Name],

A quick bit of context on who you're talking to: Latimore Life & Legacy sponsors and supports PAHS because I believe in showing up for the community I actually live in, not just advertising to it.

I don't have flashy stats to share — just a track record of helping local families get a plan that fits their actual life, and a commitment to being straightforward about it. If that's the kind of advisor you're looking for, I'd welcome the chance to talk.

No pressure either way: [Booking Link].

Jackson Latimore
Founder | Protection & Retirement Advisor
Latimore Life & Legacy LLC
[PHONE — still a placeholder]

To stop receiving these emails, reply "unsubscribe." [Business address footer required.]

---

### Day 10 Email — Soft Ask
**Subject:** Want a second set of eyes on your plan?

Hi [First Name],

No major update here — just a simple offer. If you already have some coverage, a short review can confirm it still fits (right amount, right beneficiaries, right budget). If you don't have coverage yet, the same short conversation can help you figure out where to start.

Either way, it's 15 minutes, no obligation: [Booking Link].

Jackson Latimore
Founder | Protection & Retirement Advisor
Latimore Life & Legacy LLC
[PHONE — still a placeholder]

To stop receiving these emails, reply "unsubscribe." [Business address footer required.]

---

### Day 17 Email — Urgency Nudge
**Subject:** What waiting actually costs

Hi [First Name],

I'll keep this one plain: the two things that change your options over time are your health and your age. Neither moves in your favor by waiting. That's not meant to scare you — it's just the honest reason "I'll get to it eventually" often turns into a more limited (or more expensive) set of choices later.

If protecting your family is something you already know you want to do, there's rarely a better time than now to lock it in: [Booking Link].

Jackson Latimore
Founder | Protection & Retirement Advisor
Latimore Life & Legacy LLC
[PHONE — still a placeholder]

To stop receiving these emails, reply "unsubscribe." [Business address footer required.]

---

### Day 30 Email — Re-engagement
**Subject:** One more thing that might help

Hi [First Name],

It's been a few weeks, so I wanted to check in with something useful rather than just a reminder. A lot of families find it helpful to simply write down who depends on their income and what bills would still be due if that income stopped — it takes five minutes and makes the rest of the conversation much easier.

If now's a better time to talk than it was a few weeks ago, I'm here: [Booking Link]. If not, no hard feelings — just reply and let me know, and I'll check back down the road instead.

Jackson Latimore
Founder | Protection & Retirement Advisor
Latimore Life & Legacy LLC
[PHONE — still a placeholder]

To stop receiving these emails, reply "unsubscribe." [Business address footer required.]

---

## 7. Text Message Companions

*Each under 240 characters, with opt-out language per compliance notes.*

**Day 0 Text:** Hi [First Name], this is Jackson with Latimore Life & Legacy. Got your info — thanks for reaching out. I'll send a few short, useful notes over the next few weeks. Want to just grab time now? [Booking Link] Reply STOP to opt out.

**Day 2 Text:** Quick tip from Latimore Life & Legacy: a simple way to estimate coverage is income + debts + years of support + final costs. Questions? Just reply, or book here: [Booking Link] Reply STOP to opt out.

**Day 5 Text:** Hi [First Name], proud to support PAHS and families in our community. If you'd like help reviewing your protection plan, I'm glad to talk — no pressure. Reply PROTECT or book: [Booking Link] Reply STOP to opt out.

**Day 10 Text:** Hi [First Name], no update needed from you — just an open offer for a 15-min, no-obligation plan review whenever it's useful: [Booking Link] Reply STOP to opt out.

**Day 17 Text:** Hi [First Name], your age and health are the two things that affect your options over time — and waiting doesn't help either one. Happy to talk when you're ready: [Booking Link] Reply STOP to opt out.

**Day 30 Text:** Hi [First Name], checking in with something useful: write down who depends on your income — it makes this conversation a lot easier. Ready to talk? [Booking Link] Reply STOP to opt out.

---

## 8. Automation Rules + Manual Task Logic

1. **Trigger:** New lead created and source captured (per the Trigger Sources map in Section 4).
2. **Actions immediately on entry:**
   - Apply tags: `source` + `sequence` + `stage_new`.
   - Send the Day 0 email and Day 0 text.
   - Schedule the remaining touches (Day 2, 5, 10, 17, 30) against the entry timestamp.
3. **Conditional branches:**
   - **If lead books:** stop the sequence immediately, move pipeline stage to `Booked`, create a reminder task for Jackson to prep for the call.
   - **If lead replies:** pause automation for manual follow-up, move pipeline stage to `Engaged`.
   - **If lead opts out:** stop all messaging immediately, tag `Opted Out`, remove from all active sequences.
4. **No-response rule:** If there's no reply and no booking by Day 10, create a manual task for Jackson with a short call-script outline (reference the Day 10 soft-ask theme).
5. **Re-engagement rule:** At Day 30, if there's still no engagement, tag the contact `Cold` and move it to a long-term, low-frequency nurture list rather than closing it out entirely.

**Pseudo-flow:**
```
Lead comes in → tags applied (source + sequence + stage_new) → Day 0 send
     → scheduled drip continues (Day 2 → 5 → 10 → 17 → 30)
     → [replies at any point] → pause drip → stage: Engaged → manual follow-up
     → [books at any point] → stop drip → stage: Booked → reminder task
     → [opts out at any point] → stop drip → stage: Opted Out
     → [Day 10 reached, no reply/booking] → manual call task created
     → [Day 30 reached, no engagement] → stage: Cold → long-term nurture list
```

---

## 9. KPIs to Track

| KPI | Target | How to measure | Weekly action if below target |
|---|---|---|---|
| Email open rate | 35%+ | CRM email analytics | Test a different subject line angle (curiosity vs. directness) |
| Click-through rate | 3–8% | CRM link tracking on `[Booking Link]` | Simplify the CTA to a single, clearer ask per email |
| Reply rate | 5%+ | Manual tag or CRM reply tracking | Shorten the email and ask one direct question instead of several |
| Booking conversion | 10–20% | Bookings tagged to sequence source | Move the booking CTA earlier in the sequence (e.g., add it to Day 2) |
| Sequence completion | 80%+ | % of contacts reaching Day 30 without opting out | Check Day 10 and Day 17 for tone that may feel too pushy |
| Cold lead revival | 5–10% | Contacts moving from `Cold` back to `Engaged`/`Booked` | Refresh the long-term nurture content with a new seasonal hook |

**Weekly review checklist (10 minutes):**
1. Pull open, click, reply, and booking numbers for the week.
2. Scan for any contact stuck in automation past Day 30 that should have exited.
3. Confirm no message went out after a reply or booking (automation hygiene check).
4. Review any `Opted Out` contacts to confirm suppression held.
5. Note one thing to A/B test next week.

**Two A/B tests to run:**
1. **Subject lines:** direct/plain ("Want a second set of eyes on your plan?") vs. curiosity-driven ("One more thing that might help").
2. **CTA phrasing:** "Book a 15-minute review" vs. "Reply or book — no pressure either way."

---

## 10. Bottom Line

A lead comes in from a known source → gets tagged by source, sequence, and stage → enters a 30-day drip of email and text touches that teach, build trust, and softly invite a conversation → any reply or booking immediately stops the automation and hands the contact to Jackson → unresponsive leads get a manual call task at Day 10 and move to long-term nurture at Day 30. The system is built to stay helpful and local the entire way through, never pushy, and to make sure no real lead quietly falls through the cracks.

---

> ⚠️ **Open items before launch:** `phone_number`, `booking_link`, and `crm_name` are still placeholders throughout this document. All email and SMS copy above is otherwise final and ready to paste into the CRM's sequence builder as soon as those three details are supplied.
