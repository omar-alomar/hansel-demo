# Proposal: Medical Referral Management Platform

**Prepared for:** Hansel
**Prepared by:** Omar Casey & Omar A.
**Date:** March 13, 2026

---

## The Problem

You've built a successful medical case management business by doing something no one else does well -- bridging the gap between personal injury attorneys and quality doctors. But the way it runs today is breaking:

- **Melanie is at capacity.** 100 new patients a month, 300+ appointments, 500+ touchpoints -- all managed through Zoho spreadsheets and WhatsApp group chats. Every new patient compounds the workload.
- **You're the bottleneck.** 20% of issues still flow up to you. "Hey, take a look at this chat. There's an issue." You're spending time on operations when you should be building relationships and growing.
- **You just acquired another MRI center.** That's 10-20 new attorneys and 30 new doctors to onboard. You either hire another Melanie (good luck finding one) or you automate.
- **Your data lives in your head.** You know which attorneys are reciprocating and which aren't, but it's gut feel and manual Power BI checks. Your reps walk into meetings without hard numbers.
- **The referral liability problem.** Some attorneys are shy about sending patients directly. You need a system where the patient picks their own doctor from a vetted network -- arms-length, defensible, but controlled.

---

## The Solution

We build you a custom platform that automates 70% of what Melanie does manually, gives attorneys and doctors their own portals, and puts real data in your hands.

**Four user views, one connected system:**

### For the Patient
A link the attorney texts to their client. Patient opens it, sees an interactive Google Map with your vetted doctors filtered by location and specialty. Patient picks a doctor. Done. Their choice is logged with a timestamp -- defensible if a defense attorney ever asks "how did you end up at that doctor?"

No app to download. No account to create. Just a clean map on their phone.

### For the Attorney
A simple dashboard where they:
- Submit a new patient in 30 seconds (name, contact, accident date, claim number → generate patient link)
- See every patient's status at a glance (scheduled, treating, MRI pending, records requested)
- Get automatic updates when something happens -- no more texting Hansel to ask "what's going on with my client?"
- Request bills & records from ALL providers with one click (Phase 2)

The attorney never has to call you to check on a patient again. It's all right there.

### For the Doctor's Office
A task board where they:
- See incoming patients with all info pre-formatted (the same template Melanie currently builds manually)
- Input appointment date and time → attorney and admin are notified automatically
- Confirm "did the patient show up?" after each appointment → one tap
- Log treatment updates: visit count, procedures, referrals to specialists

For offices that won't use a portal, they can do all of this via WhatsApp replies (Phase 3).

### For You & Melanie (Admin)
The command center that replaces Zoho:
- **Morning task board:** Auto-generated daily tasks based on the patient pipeline. "Confirm appointment." "Follow up -- Dr. Smith hasn't scheduled the patient in 3 days." "Check treatment progress -- last visit was 4 weeks ago." Tasks don't disappear until they're closed.
- **Escalation alerts:** If something is overdue, you see it immediately. No more digging through group chats to find out what's stuck.
- **Analytics dashboard:** Referral ROI by attorney, doctor performance scores, reciprocity tracking (patients sent vs. MRIs received), geographic heat maps, volume trends. Walk into a doctor's office with a tablet full of facts, not feelings.
- **Full audit trail:** Every notification, every status change, every update -- timestamped and searchable. "I told her five times" is now provable in the system, not buried in WhatsApp.

---

## How It Works (Patient Lifecycle)

```
Attorney submits patient
        ↓
Patient receives link via text
        ↓
Patient picks doctor from map
        ↓
Doctor's office gets notification with patient info
        ↓
Doctor schedules appointment → attorney & admin notified automatically
        ↓
Day of appointment → system asks "did patient show up?"
        ↓
Every 2-3 weeks → system prompts for treatment update
        ↓
If treatment gap detected → alert attorney & admin immediately
        ↓
MRI / specialist needed → same flow repeats
        ↓
Attorney requests bills & records → all providers notified at once
        ↓
Case package ready → attorney notified
```

Every step that Melanie currently does manually -- the texts, the follow-ups, the formatting, the relaying of information -- the system handles automatically. Melanie's job shifts from doing the work to monitoring that the work is getting done.

---

## What We'll Build (Phased Approach)

We build this in three phases so you see value fast and aren't paying for everything upfront. Each phase builds on the last.

### Phase 1: The Foundation
*Replaces Zoho + group chats. Gets the core workflow running.*

| What You Get | Details |
|---|---|
| Patient doctor selection page | Interactive Google Map with your vetted doctors, filtered by location & specialty. Mobile-friendly. |
| Admin task dashboard | Melanie's new home base. Auto-generated tasks, aging indicators, urgency sorting. Replaces Zoho completely. |
| Attorney portal | Submit patients, track status, receive notifications. No more group chat updates. |
| Doctor portal | Receive patients, input appointments, confirm attendance, log treatment updates. |
| Notification system | Automatic email + SMS alerts at every status change. Configurable per user. |
| User management | Role-based access. Admin invites attorneys and doctors. Each office can have multiple staff. |

**Timeline:** 4-6 weeks after receiving workflow documentation from Christian
**Investment:** $10,000

---

### Phase 2: Intelligence & Records
*Adds the data and records features that protect case value and give you leverage.*

| What You Get | Details |
|---|---|
| Bills & records system | Attorney clicks one button → request sent to ALL providers for that patient simultaneously. Track fulfillment, flag delays. |
| Treatment gap detection | System monitors days since last visit. Auto-alerts if a patient falls behind. Directly protects case value. |
| Analytics dashboard | Referral ROI, doctor performance, reciprocity tracker (patients sent vs. MRIs received), geographic heat maps, volume trends. |
| Audit trail | Full searchable history of every notification, update, and task. Timestamped proof of everything. |

**Timeline:** 3-4 weeks after Phase 1 launch
**Investment:** $7,500

---

### Phase 3: Automation & Scale
*Handles the new MRI center volume and starts generating subscription revenue.*

| What You Get | Details |
|---|---|
| WhatsApp integration | Doctor offices that won't use a portal can reply via WhatsApp. AI parses natural language responses and updates the system automatically. |
| Automated escalation engine | Configurable rules: auto-reminders, auto-escalations, auto-alerts. Reduces the 20% of issues that still flow up to you. |
| Rep visit toolkit | Auto-generated account summaries and talking points before weekly doctor visits. Visit logging. |
| Network onboarding tools | Invite links for new doctors and attorneys. Bulk import for the new MRI center's network. Territory management. |
| Subscription billing | Stripe-powered monthly subscriptions for doctors (and optionally attorneys) to be in the network. You set the pricing. |

**Timeline:** 3-4 weeks after Phase 2 launch
**Investment:** $6,000

---

### Phase 4: AI-Powered Features (Future)
*Discussed and scoped after Phases 1-3 are live. These are premium features that can generate additional revenue.*

| Feature | What It Does |
|---|---|
| Medical records summarization | Attorney uploads 200 pages of records → AI extracts a clean 1-2 page summary (injury, diagnosis, procedures, timeline, expenses). Saves attorneys hours per case. |
| Demand letter draft generation | System has the full treatment timeline. AI drafts the demand letter -- medical summary, itemized expenses, pain & suffering narrative. Attorney reviews and edits. |
| Case value prediction | After 6-12 months of data, AI predicts likely settlement range based on injury type, doctor, treatment pattern, comparable cases. The ultimate leverage tool. |
| Smart task prioritization | AI ranks Melanie's task board by what actually matters -- case value, attorney importance, treatment gap risk, doctor responsiveness history. |
| Automated patient outreach | AI-generated SMS to patients who are falling behind on treatment. Personalized, appropriate tone. Reduces no-shows and gaps. |

**Timeline & Investment:** Scoped separately once we have platform data and you're ready to add premium features.

---

## Investment Summary

| | Investment | Timeline |
|---|---|---|
| Phase 1: Foundation | $10,000 | 4-6 weeks |
| Phase 2: Intelligence & Records | $7,500 | 3-4 weeks |
| Phase 3: Automation & Scale | $6,000 | 3-4 weeks |
| **Total (Phases 1-3)** | **$23,500** | **10-14 weeks** |
| Monthly platform fee (after Phase 1 launch) | $600/mo | Ongoing |

**Monthly fee covers:** Cloud hosting (AWS), SMS/email delivery (Twilio, SendGrid), Google Maps API, ongoing maintenance, bug fixes, and support.

**Payment structure:**
- 50% at project start, 50% at delivery (per phase)
- Or: monthly installments available upon discussion

---

## Alternative: Partnership Model

If you'd prefer a lower upfront investment in exchange for shared upside as the platform generates subscription revenue:

| | |
|---|---|
| Phase 1 build | $6,000 (reduced) |
| Phases 2 & 3 | $4,000 each (reduced) |
| Monthly platform fee | $600/mo |
| Revenue share | 12% of subscription revenue collected through the platform |

This aligns our incentives -- we make money when you make money. As your doctor and attorney network grows and subscriptions come in, we share in that growth. If the platform generates $10,000/month in subscriptions, our share is $1,200/month.

---

## What Happens Next

1. **Christian sends workflow documentation** (screenshots, step-by-step process, Zoho walkthrough) -- expected by Monday, March 16
2. **Follow-up call:** We screenshare through Zoho and Power BI so we understand exactly how you work today
3. **You approve the proposal and pick a phase to start**
4. **We begin building.** You'll see progress weekly and can give feedback as we go -- not a black box where you wait 3 months and hope for the best

---

## Why Us

- We're local. No timezone issues, no hour-long calls trying to understand each other. You said it yourself -- you're a sit-down, look-at-this, visual guy. So are we.
- We move fast. Phase 1 in 4-6 weeks, not 6 months.
- We've worked with healthcare software before. HIPAA considerations, AWS infrastructure, the compliance side -- we've done it.
- You came to us through Christian. We're not going to screw that up.

---

*Questions? Call Omar at [phone] or email [email].*
