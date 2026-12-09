# Email Drip Campaign System (Latimore OS)
### Addendum to the Latimore Life & Legacy Business + Marketing Plan
**Drafted:** December 9, 2026

> DRAFT: PENDING HUMAN APPROVAL. This is copy-ready content for Jackson to review, personalize, and load into the CRM. Nothing here has been sent. `phone_number`, `booking_link`, and `crm_name` are placeholders — replace them before launch.

---

## 1. Overview — Why This Drip Exists

One follow-up rarely earns trust. Families deciding whether to protect what matters need to see Latimore Life & Legacy show up more than once, calmly and usefully, before they'll book a conversation. This sequence gives every lead six spaced touches over 30 days — a welcome, a piece of education, a dose of local credibility, a soft invitation, an honest nudge about waiting, and a fresh re-engagement — so no lead goes cold from silence, and no lead gets pressured. It is plain-English, clarity-first, and local in tone throughout, matching the Latimore OS voice.

**Six-stage framework:** Welcome → Education → Social Proof → Soft Ask → Urgency Nudge → Re-engagement

**30-day cadence:**

| Day | Stage | One-line goal |
|---|---|---|
| 0 | Welcome | Confirm receipt, set expectations for what happens next |
| 2 | Education | Teach a simple framework for estimating coverage needs |
| 5 | Social Proof | Build local/community credibility (PAHS, Central PA roots) |
| 10 | Soft Ask | Invite a low-pressure review, make booking easy |
| 17 | Urgency Nudge | Explain the real cost of waiting, without fear tactics |
| 30 | Re-engagement | Add fresh value and reopen the conversation |

**Adjusting timing:** If a lead replies or books at any point, the remaining scheduled touches in that sequence are cancelled — see Automation Rules, Section 6.

---

## 2. Trigger Sources & Sequence Assignment

| Lead Source | Assigned Sequence | Primary Intent | CRM Tags | Entry Criteria | Exit Criteria |
|---|---|---|---|---|---|
| PAHS QR code / community events | Family Protection / Community Trust | Build on PAHS trust, move to a review | `src_pahs_qr`, `seq_family_protection`, `stage_new` | QR scan lands on tracked capture page and submits contact info | Booked, replied, or opted out |
| Website consultation form | General Protection Review | Answer "where do I start" | `src_website`, `seq_general_review`, `stage_new` | Form submitted on site | Booked, replied, or opted out |
| Quote request (e.g., Ethos) | Fast Term / Living Benefits | Move a rate-shopper toward a real conversation | `src_quote_request`, `seq_fast_term`, `stage_new` | Quote tool submission captured | Booked, replied, or opted out |
| Retirement / annuity inquiry | Annuity / Safe Money | Educate on annuity maximization and safe-money options | `src_retirement`, `seq_safe_money`, `stage_new` | Inquiry tagged "retirement" or "annuity" | Booked, replied, or opted out |
| Facebook DM "PROTECT" | Life Insurance Education | Warm a social lead with foundational education | `src_fb_dm`, `seq_life_ed`, `stage_new` | DM contains keyword "PROTECT" | Booked, replied, or opted out |
| Google Business Profile | Local Trust / Policy Review | Convert local-search intent into a review | `src_gbp`, `seq_local_review`, `stage_new` | Message or call started from GBP listing | Booked, replied, or opted out |

All six sequences share the same Day 0/2/5/10/17/30 cadence and the same automation rules (Section 6); only the opening hook and a few lines of copy differ by source. Full copy below is written for the **PAHS / Family Protection** sequence as the primary template — the same structure applies to the other five with the bracketed source line swapped.

---

## 3. 30-Day Lead Nurture Sequence

| Day | Stage | Channel | Theme / Subject Angle | Primary Goal | CTA | Personalization Tokens |
|---|---|---|---|---|---|---|
| 0 | Welcome | Email + Text | "We got your message" | Confirm receipt, set expectations | Reply or book | `{{first_name}}`, `{{booking_link}}` |
| 2 | Education | Email + Text | A simple way to estimate coverage | Teach the income/debt/years framework | Reply with questions | `{{first_name}}`, `{{booking_link}}` |
| 5 | Social Proof | Email + Text | Why local families trust Latimore | Build credibility via PAHS/community ties | Book a review | `{{first_name}}`, `{{booking_link}}` |
| 10 | Soft Ask | Email + Text | A short, no-pressure review | Invite a low-pressure booking | Book a review | `{{first_name}}`, `{{booking_link}}` |
| 17 | Urgency Nudge | Email + Text | What waiting actually costs | Explain real risk of delay, calmly | Book a review | `{{first_name}}`, `{{booking_link}}` |
| 30 | Re-engagement | Email + Text | A fresh, useful check-in | Reopen the conversation with new value | Reply or book | `{{first_name}}`, `{{booking_link}}` |

**Rules applied:** Day 0 confirms receipt and sets expectations (no sales push). Day 2 teaches a simple coverage-estimate framework. Day 5 leans on local/community credibility. Day 10 is a genuinely low-pressure review invite. Day 17 explains the cost of waiting without fear language. Day 30 reopens the loop with something new, not a repeat of earlier touches.

**Timing adjustment note:** If the lead replies at any point, automation pauses immediately and the touch calendar resets to manual follow-up (see Section 6). If the lead books, all remaining touches for that lead cancel the same day.

---

## 4. Email Drafts (Plug-and-Play)

Signature block for all six emails:
```
Jackson Latimore
Founder | Protection & Retirement Advisor
Latimore Life & Legacy LLC
(###) ###-####
```
Compliance footer (append to every email): *"Life insurance products are subject to underwriting approval. Not available in all states. To stop receiving emails, reply 'unsubscribe.' [Business address footer required per CAN-SPAM.]"*

---

### Day 0 Email — Welcome
**Subject:** Thanks for reaching out, {{first_name}}

Hi {{first_name}},

Thanks for connecting with Latimore Life & Legacy through the PAHS community campaign.

Here's what happens next: over the next few weeks, I'll send a few short, useful notes about family protection planning, no pressure attached. If you'd rather skip ahead, you can grab time on my calendar whenever it's convenient: {{booking_link}}.

If you have a question right now, just hit reply. I read every message myself.

Talk soon,
Jackson Latimore
Founder | Protection & Retirement Advisor
Latimore Life & Legacy LLC
(###) ###-####

*Life insurance products are subject to underwriting approval. Not available in all states. To stop receiving emails, reply "unsubscribe." [Business address footer required per CAN-SPAM.]*

---

### Day 2 Email — Education
**Subject:** A simple way to estimate how much coverage you need

Hi {{first_name}},

A lot of families overthink this, so here's a plain-English way to get close:

1. Add up what your family would need to replace your income for a set number of years (many families use 10–15).
2. Add any debts you'd want covered — mortgage, loans, final expenses.
3. Subtract savings or existing coverage you already have.

Whatever's left is a reasonable starting point for a conversation, not a final number. An advisor can help you refine it from there.

If it'd help to walk through your own numbers together, you can grab time here: {{booking_link}}.

Jackson Latimore
Founder | Protection & Retirement Advisor
Latimore Life & Legacy LLC
(###) ###-####

*Life insurance products are subject to underwriting approval. Not available in all states. To stop receiving emails, reply "unsubscribe." [Business address footer required per CAN-SPAM.]*

---

### Day 5 Email — Social Proof
**Subject:** Why local families trust Latimore Life & Legacy

Hi {{first_name}},

Latimore Life & Legacy is proud to support PAHS through sponsorship, community outreach, and direct mail, not as a marketing gimmick, but because showing up locally is part of how we do business.

Families across Schuylkill, Luzerne, and Northumberland counties have worked with us because we keep things plain-English and pressure-free. No guarantees, no hard sells, just clear options so you can decide what's right for your family.

If you'd like that same straightforward conversation, I'm glad to make time: {{booking_link}}.

Jackson Latimore
Founder | Protection & Retirement Advisor
Latimore Life & Legacy LLC
(###) ###-####

*Life insurance products are subject to underwriting approval. Not available in all states. To stop receiving emails, reply "unsubscribe." [Business address footer required per CAN-SPAM.]*

---

### Day 10 Email — Soft Ask
**Subject:** Want a short, no-pressure review?

Hi {{first_name}},

No pitch here, just an offer: a short call to look at where your family's protection stands today, and whether anything's worth adjusting. Most of these conversations run 15–20 minutes.

If that sounds useful, pick a time that works for you: {{booking_link}}. If now isn't the right time, that's completely fine, I'll still be here when it is.

Jackson Latimore
Founder | Protection & Retirement Advisor
Latimore Life & Legacy LLC
(###) ###-####

*Life insurance products are subject to underwriting approval. Not available in all states. To stop receiving emails, reply "unsubscribe." [Business address footer required per CAN-SPAM.]*

---

### Day 17 Email — Urgency Nudge
**Subject:** What waiting usually costs

Hi {{first_name}},

Here's the honest version, without the scare tactics: coverage generally costs less the earlier you lock it in, and health changes can limit your options later. Waiting doesn't just delay a decision, it can quietly narrow it.

That's not a reason to rush into anything. It's just worth knowing before more time passes. If you'd like to see where you stand while your options are still open, let's talk: {{booking_link}}.

Jackson Latimore
Founder | Protection & Retirement Advisor
Latimore Life & Legacy LLC
(###) ###-####

*Life insurance products are subject to underwriting approval. Not available in all states. To stop receiving emails, reply "unsubscribe." [Business address footer required per CAN-SPAM.]*

---

### Day 30 Email — Re-engagement
**Subject:** One more thing that might help, {{first_name}}

Hi {{first_name}},

It's been a few weeks since we last connected, so here's something a little different: a quick gut-check. If your income, your family size, or your mortgage has changed recently, your protection needs may have changed too.

No pressure either way, just a standing invitation. If you'd like a fresh look, I'm here: {{booking_link}}. And if timing's still not right, feel free to reply and let me know, I'll check back down the road.

Jackson Latimore
Founder | Protection & Retirement Advisor
Latimore Life & Legacy LLC
(###) ###-####

*Life insurance products are subject to underwriting approval. Not available in all states. To stop receiving emails, reply "unsubscribe." [Business address footer required per CAN-SPAM.]*

---

## 5. Text Message Companions

Each under 240 characters. Opt-out language included per compliance notes.

**Day 0 Text:** Hi {{first_name}}, Jackson here from Latimore Life & Legacy. Thanks for reaching out through PAHS. A few short, useful notes are coming your way, or book now: {{booking_link}}. Reply STOP to opt out.

**Day 2 Text:** Quick tip, {{first_name}}: estimate coverage by adding years of income + debts, minus savings/existing coverage. Want to run your numbers together? {{booking_link}}. Reply STOP to opt out.

**Day 5 Text:** {{first_name}}, Latimore Life & Legacy proudly supports PAHS and local families. Straightforward, pressure-free guidance is our whole approach. Book here: {{booking_link}}. Reply STOP to opt out.

**Day 10 Text:** No pitch, {{first_name}}, just an offer: a short, no-pressure review of your family's protection. 15–20 min. Pick a time: {{booking_link}}. Reply STOP to opt out.

**Day 17 Text:** Honest heads-up, {{first_name}}: coverage often costs less and options are wider the earlier you lock it in. Worth a quick look? {{booking_link}}. Reply STOP to opt out.

**Day 30 Text:** Checking in, {{first_name}} — if your income, family, or mortgage changed lately, your coverage needs might have too. Fresh look anytime: {{booking_link}}. Reply STOP to opt out.

---

## 6. Automation Rules (CRM Implementation Spec)

**[CRM]** — replace with the actual CRM name before implementation.

1. **Trigger:** New lead created and source captured.
2. **Actions immediately on entry:**
   - Apply tags: source tag + sequence tag + `stage_new` (see Section 2 table).
   - Send the Day 0 message (email + text) immediately.
   - Create the full remaining touch schedule (Day 2, 5, 10, 17, 30) against the lead's entry timestamp.
3. **Conditional branches:**
   - **If lead books:** stop the sequence immediately, move pipeline stage to `Booked`, create a reminder task for Jackson to confirm the appointment.
   - **If lead replies:** pause automation for manual follow-up, move pipeline stage to `Engaged`.
   - **If lead opts out:** stop all messaging immediately, tag `Opted Out`, remove from all active sequences.
4. **No-response rule:** If no reply and no booking by Day 10, create a manual task for Jackson with a short call-script outline (open warmly, reference the original PAHS/source touchpoint, offer the 15–20 minute review, no pressure if they decline).
5. **Re-engagement rule:** At Day 30, if still no engagement, tag the lead `Cold` and move to the long-term nurture list for periodic, lower-frequency check-ins.

**Pseudo-flow:**
```
Lead comes in → tags applied (source + sequence + stage_new)
           → Day 0 sent immediately
           → Day 2 / 5 / 10 / 17 / 30 scheduled
           → [reply?] → pause, stage = Engaged, manual follow-up
           → [books?] → stop sequence, stage = Booked, reminder task
           → [opts out?] → stop all, tag = Opted Out
           → [no reply by Day 10] → manual call task for Jackson
           → [Day 30, no engagement] → tag = Cold → long-term nurture list
```

---

## 7. KPIs to Track

| KPI | Target | How to Measure in [CRM] | Weekly Action if Below Target |
|---|---|---|---|
| Email open rate | 35%+ | Open tracking per sequence step | Test a new subject line on the weakest-performing day's email |
| Click-through rate | 3%–8% | Link clicks on `{{booking_link}}` per message | Tighten the CTA line, move it earlier in the message |
| Reply rate | 5%+ | Replies logged against the sequence | Make the ask more specific (e.g., offer two time options) |
| Booking conversion | 10%–20% | Leads moved to `Booked` stage ÷ leads entered | Shorten the path to booking; confirm `{{booking_link}}` works on mobile |
| Sequence completion | 80%+ | Leads reaching Day 30 without opting out | Review Day 10/17 copy for tone — check it isn't too pushy |
| Cold lead revival | 5%–10% | `Cold`-tagged leads that re-engage after Day 30 | Refresh the long-term nurture content; try a new hook |

**Weekly review checklist (10 minutes):**
1. Pull open, click, and reply rates for the week's active sequences.
2. Check booking conversion against target.
3. Spot-check 2–3 Day 10/17 sends for tone.
4. Review the manual-call task queue (Day 10 no-response leads) — confirm Jackson worked them.
5. Note any opt-outs and scan for a pattern (source, sequence, or specific message).

**Two A/B tests to run:**
1. Subject lines — plain/direct vs. warm/personal, tested on the Day 0 welcome email.
2. CTA phrasing — "book a time" vs. "grab 15 minutes" vs. "let's talk," tested on the Day 10 soft ask.

---

## 8. Bottom Line

Lead comes in → gets tagged by source and sequence → receives six spaced, genuinely useful touches over 30 days → any reply or booking stops automation and hands the lead to Jackson → leads that go fully quiet get a manual call task at Day 10 and a Cold tag with long-term nurture at Day 30 → weekly KPI review keeps the whole system honest and improving.

**Still blocking launch:** `phone_number`, `booking_link`, and `[CRM]` name need real values before this goes live. Once filled in, this sequence is copy-ready for all six trigger sources listed in Section 2 (swap the opening hook line per source; the rest of the structure holds).
