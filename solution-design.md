# Solution Design: Hansel's Medical Referral Management Platform

## The Problem

Hansel runs a medical case management business that sits between personal injury (PI) attorneys and doctors in South Florida. He coordinates the entire patient journey -- from initial doctor selection after an accident, through treatment, MRIs, surgeries, and bills/records collection for the attorney's demand package.

Today this runs on:
- **Zoho** -- used as a glorified Excel sheet with manual task reminders
- **WhatsApp/SMS group chats** -- separate chats per doctor and per attorney, all info passes through manually
- **Power BI** -- connected only to his MRI centers for referral ROI tracking
- **One administrator (Melanie)** -- handles ~100 new patients/month, ~300 appointments, 400-500+ touchpoints that compound monthly

The system is at capacity. He just acquired another MRI center that will add 10-20 attorneys and 30 doctors. He needs automation to scale without hiring.

---

## What We're Building

A web platform with four user types, each with their own portal:

1. **Admin Portal** (Hansel's team / Melanie)
2. **Attorney Portal** (law firms)
3. **Doctor Portal** (medical offices)
4. **Patient View** (patient-facing doctor selection page)

---

## User Portals & Features

### 1. Patient View (Public-Facing)

This is what the patient sees when an attorney sends them a link. It solves the **referral liability problem** -- the patient picks their own doctor, so there's no direct attorney-to-doctor referral.

**How it works:**
- Attorney generates a unique patient link from their portal
- Patient opens the link, enters their address (or allows location access)
- An interactive Google Map displays vetted doctors in the network, filtered by proximity
- Doctors are shown with specialty tags (chiropractor, orthopedic, pain management, MRI, therapy)
- Patient selects a doctor and confirms
- System automatically notifies: the doctor's office, the attorney, and Hansel's admin

**Key details:**
- The map only shows doctors in Hansel's vetted network -- it looks like an open directory but is curated
- Doctors can be filtered by specialty, distance, ratings, availability
- The patient's selection is logged with timestamp (defensible in court: "I picked the closest doctor to my house")
- No medical records stored on this view -- just name, contact, address, accident date, claim number, attorney info

---

### 2. Attorney Portal

What law firms see when they log in. Replaces the WhatsApp group chats and phone calls to Hansel.

**Dashboard:**
- List of all active patients with status indicators (color-coded pipeline)
- Filter by: status, doctor, date range, case manager
- Notifications feed (new updates on their cases without having to ask)

**Patient Pipeline View (per patient):**
Each patient card shows their journey through treatment stages:

| Stage | Status |
|-------|--------|
| Doctor Selected | Completed - Dr. Smith, 3/15 |
| Initial Appointment | Scheduled - 3/18 at 1pm |
| Treatment Progress | In Progress - 6/10 visits |
| MRI | Pending |
| Specialist Referral | Not Started |
| Bills & Records | Not Requested |

**Key Features:**
- **One-click patient intake:** Enter patient name, contact, accident date, claim number → generates patient link
- **One-click bills & records request:** Select a patient → click "Request Bills & Records" → system sends requests to ALL providers that saw that patient simultaneously
- **Real-time notifications:** Push notifications and/or email when patient status changes (scheduled, showed up, missed appointment, MRI completed, surgery recommended, etc.)
- **Case timeline:** Full audit trail of every event, notification, and status change (defensible if case manager ever blames Hansel's team)
- **Treatment gap alerts:** Automatic flag if patient hasn't been seen in X days (configurable) -- this is critical for case value

---

### 3. Doctor Portal

What the medical office staff sees. Replaces the doctor-side WhatsApp group chats.

**Dashboard:**
- Incoming patient referrals (new patients to schedule)
- Open tasks (appointments to confirm, records requests to fulfill)
- Task aging indicators (yellow at 24hrs, red at 48hrs -- visible to admin)

**Key Features:**
- **Patient intake queue:** New patients appear with all info pre-formatted (name, contact, accident date, attorney, claim number -- the same template Melanie currently reformats manually)
- **Appointment scheduling:** Doctor's office inputs date/time → automatically notifies attorney and admin
- **Appointment confirmation:** After appointment time passes, system prompts "Did patient show up?" → Yes/No → auto-notifies attorney
- **Treatment updates:** Simple form to log visits, procedures, referrals to specialists (e.g., "Ordered MRI," "Referred to orthopedic," "Patient completed 10/12 therapy sessions")
- **Bills & records fulfillment:** When attorney requests records, it appears as a task with the specific attorney/contact to send them to. Task stays open until marked complete.
- **Multi-department routing:** Ability to assign tasks to specific people within the office (front desk for scheduling, billing dept for records, etc.) -- this solves the "you're asking the wrong person" problem Hansel described

---

### 4. Admin Portal (Hansel & Melanie)

The command center. Replaces Zoho, Power BI (partially), and Hansel's manual oversight.

**Morning Dashboard (replaces Zoho daily task list):**
- Today's tasks, auto-generated based on the patient pipeline:
  - "Confirm Christian's patient showed up at Dr. Smith (appt was yesterday at 1pm)"
  - "Follow up: Dr. Martinez received patient 3 days ago, no appointment scheduled yet"
  - "Check treatment progress: Patient J. Rodriguez, last visit was 4 weeks ago"
- Tasks sorted by urgency (overdue → due today → upcoming)
- Tasks only close when the underlying action is confirmed (same as Zoho behavior Hansel likes)

**Open Tasks / Escalation Board:**
- All open items across all doctors and attorneys
- Aging indicators: how long each task has been open
- Filter by doctor, attorney, task type
- Escalation triggers: if a doctor hasn't responded in X days, auto-escalate (send reminder, flag for Melanie to call)

**Analytics Dashboard (replaces Power BI + gut feel):**
- **Referral ROI by attorney:** Patients sent → visits completed → MRIs generated → surgeries → case value
- **Doctor performance:** Scheduling speed, no-show rates, treatment compliance, average visits per patient
- **Geographic heat map:** Which areas generate the most patients (pricing intelligence for subscriptions)
- **Patient volume trends:** Monthly new patients, active cases, settled cases
- **Attorney scorecard:** For Hansel's reps to walk into meetings with facts ("Doc, your volume dropped 40% in 3 months -- here's the data")
- **Reciprocity tracker:** Patients sent to attorney X → MRIs received from attorney X (the leverage data Hansel uses daily)

**Communication Log:**
- Every notification sent, every status change, every task completion -- timestamped and tied to the user who did it
- Searchable audit trail ("I told her five times this patient wasn't scheduled" -- now it's in the system, not buried in WhatsApp)

---

## Automated Workflow Engine

This is the core of the platform -- the thing that eliminates 70% of manual work.

### Patient Lifecycle Automation

```
STAGE 1: INTAKE
  Attorney submits new patient
  → System generates patient link
  → Patient selects doctor from map
  → Doctor's office receives new patient notification (formatted template)
  → Admin sees new case in pipeline
  → Timer starts: if no appointment scheduled in 48hrs → auto-reminder to doctor → flag for admin

STAGE 2: INITIAL APPOINTMENT
  Doctor's office inputs appointment date/time
  → Attorney notified: "Your client is scheduled for [date] at [time] with Dr. [name]"
  → Day of appointment: system prompts doctor office "Did patient show up?"
  → If YES → log visit, notify attorney, set follow-up timer (2-3 weeks)
  → If NO → notify attorney, flag for admin to intervene, reschedule task created

STAGE 3: ONGOING TREATMENT
  Every 2-3 weeks (configurable per doctor type):
  → System prompts doctor: "Treatment update for [patient]?"
  → Doctor logs: visits completed, procedures done, next steps
  → Attorney receives update automatically
  → If gap detected (no visit in X days) → alert attorney AND admin

STAGE 4: DIAGNOSTICS (MRI, etc.)
  Doctor recommends MRI/specialist
  → System creates referral task
  → Patient can select MRI center / specialist from map (same flow as initial)
  → Timer starts for completion
  → Results logged when done → attorney notified

STAGE 5: SPECIALIST / SURGERY
  If orthopedic/surgery recommended:
  → Same flow: schedule, confirm, update
  → Surgery completion logged → major milestone notification to attorney

STAGE 6: CASE READY
  Attorney clicks "Request Bills & Records"
  → System sends request to ALL providers simultaneously
  → Each provider gets a task in their portal
  → Admin monitors fulfillment (aging tracker)
  → When all records received → attorney notified "Case package ready"
```

### Notification Channels
- **In-app notifications** (when users are logged in)
- **Email** (configurable per user)
- **SMS/WhatsApp** (for doctor offices that won't log into a portal -- critical for adoption)
  - Could use Twilio for SMS, WhatsApp Business API for WhatsApp
  - Doctor can reply to a text "Patient scheduled 3/18 1pm" and system parses it
  - This bridges the gap between users who will adopt the portal and those who won't

---

## Monetization Model

### Doctors (Primary Revenue)
- **Monthly subscription** to be listed in the network
- Tiered pricing based on geography (hot areas cost more -- data from the analytics dashboard informs this)
- Higher tiers could get priority placement on the map, more specialties listed, etc.

### Attorneys (Secondary Revenue)
- **Free tier:** Basic access, submit patients, view status updates
- **Paid tier:** Advanced analytics, treatment gap alerts, one-click bills/records, priority support
- The free tier is the hook -- once they're dependent on the workflow, upsell

### Future Revenue
- AI-powered demand letter drafting (Hansel mentioned this on the call -- attorneys are already using AI for this)
- Medical records summarization
- Per-transaction fees for bills/records requests

---

## Technical Architecture

### Stack Recommendation
- **Frontend:** Next.js (React) -- fast, SEO-friendly for the patient-facing map, responsive for mobile
- **Backend:** Next.js API routes or separate Node.js API
- **Database:** PostgreSQL on AWS RDS
- **Maps:** Google Maps JavaScript API + Places API
- **Auth:** Role-based (admin, attorney, doctor, patient) -- simple email/password + invite codes
- **Notifications:** Twilio (SMS), SendGrid (email), WhatsApp Business API
- **File Storage:** AWS S3 (HIPAA-eligible if needed later)
- **Hosting:** Vercel (frontend) + AWS (backend/database)
- **Analytics:** Built-in dashboards (Chart.js or Recharts), not Power BI

### HIPAA Considerations
Hansel's preference is to avoid storing Protected Health Information (PHI). The platform can be designed to store only:
- Patient name, contact info, accident date, claim number
- Appointment dates, visit counts, procedure types (e.g., "MRI completed" -- not the MRI results)
- Status updates and task completions

This is **case management metadata**, not medical records. The actual medical records, images, and clinical notes stay with the doctor's EMR. This keeps us out of full HIPAA compliance requirements while still providing all the tracking Hansel needs.

If Hansel later wants to store actual records (bills, medical documents), AWS S3 with encryption + BAA covers HIPAA. Storage cost for 20K patients worth of documents would be ~$20-50/month -- negligible as we told him.

---

## Build Phases

### Phase 1: Foundation ($8,000 - $12,000)
**What it replaces:** Zoho task board + manual doctor selection + attorney/doctor group chats

**Deliverables:**

1. **Patient Doctor Selection Page**
   - Interactive Google Map showing vetted doctors in Hansel's network
   - Patient enters address or shares location → nearby doctors appear, filtered by specialty
   - Patient selects a doctor → system captures selection with timestamp (legal defensibility)
   - Works on mobile (patients will open this from a text link)

2. **Admin Task Dashboard (replaces Zoho)**
   - Morning view: today's tasks auto-generated from patient pipeline
   - Task types: "Confirm appointment," "Follow up on scheduling," "Check treatment progress"
   - Tasks auto-create based on configurable timers (e.g., 48hrs after doctor receives patient, 2-3 weeks after last visit)
   - Tasks stay open until manually closed (same behavior Hansel likes about Zoho)
   - Aging indicators: yellow at 24hrs overdue, red at 48hrs
   - Filter by doctor, attorney, task type, urgency

3. **Doctor Portal (basic)**
   - Incoming patient queue with pre-formatted patient info (replaces Melanie manually reformatting messages)
   - Input appointment date/time → auto-notifies attorney and admin
   - Post-appointment prompt: "Did patient show up?" → Yes/No
   - Simple treatment update form: visit count, procedures done, next steps

4. **Attorney Portal (basic)**
   - Submit new patient: name, contact, accident date, claim number → generates patient link
   - Patient status dashboard: see where each patient is in the pipeline
   - Notification feed: all updates on their patients in one place (no more chasing Hansel via text)

5. **Notification System**
   - Email notifications for all status changes
   - SMS notifications via Twilio (appointment confirmations, missed appointments, treatment updates)
   - Configurable per user: choose what you want to be notified about

6. **User Management & Auth**
   - Role-based login: admin, attorney, doctor
   - Admin can invite/manage attorneys and doctors in the network
   - Each doctor office can have multiple staff users

**What Hansel gets:** Melanie opens the new dashboard instead of Zoho. Attorneys submit patients through a form instead of group chats. Doctor offices input appointments through a portal instead of WhatsApp. Notifications flow automatically. The patient picks their own doctor from the map. The entire intake-to-appointment flow is automated.

---

### Phase 2: Intelligence & Records ($6,000 - $8,000)
**What it replaces:** Power BI + manual bills & records chasing + gut-feel leverage conversations

**Deliverables:**

1. **Bills & Records Request System**
   - Attorney clicks "Request Bills & Records" on a patient
   - System identifies ALL providers that saw that patient (chiropractor, MRI center, orthopedic, pain management)
   - Sends a request to each provider simultaneously → appears as a task in their portal
   - Admin can monitor which providers have fulfilled and which are lagging
   - Task aging: flag providers who haven't responded in X days
   - Attorney notified when all records are in ("Case package ready")

2. **Treatment Gap Detection**
   - System monitors days since last visit for each active patient
   - If gap exceeds threshold (configurable per doctor type) → auto-alert to attorney AND admin
   - Example: "Patient J. Rodriguez hasn't been seen in 34 days -- last visit was 2/7 at Dr. Martinez"
   - This directly protects case value (Hansel's core selling point to attorneys)

3. **Analytics Dashboard**
   - **Referral ROI:** For each attorney -- patients sent, visits completed, MRIs generated at Hansel's centers, surgeries performed. The leverage data Hansel uses daily.
   - **Doctor performance:** Average scheduling speed, no-show rates, treatment compliance rates, average visits per patient
   - **Attorney scorecard:** Same data from the attorney side -- how active are their patients, how many cases are progressing vs stalled
   - **Volume trends:** Monthly new patients, active cases, cases settled, cases by area
   - **Geographic heat map:** Which zip codes/areas generate the most patients (informs future pricing and rep territory decisions)

4. **Reciprocity Tracker**
   - Patients sent TO an attorney vs MRIs received FROM that attorney
   - Red/yellow/green indicators for each attorney relationship
   - Gives Hansel's reps data-backed talking points for weekly doctor visits
   - Example: "You've received 12 patients from us this quarter, but we've only gotten 3 MRIs back. What's going on?"

5. **Communication Audit Trail**
   - Every notification, status change, task completion -- timestamped and tied to the user
   - Searchable: "Show me everything related to Patient X" or "Show me all notifications sent to Attorney Y"
   - Replaces the WhatsApp screenshot defense ("I told her five times") with system-generated proof

**What Hansel gets:** He walks into a doctor's office with a tablet showing real data. He can see exactly which attorneys are reciprocating and which aren't. Attorneys get treatment gap alerts that protect case value. Bills & records requests go from weeks of phone tag to one click. Everything is logged and defensible.

---

### Phase 3: Automation & Scaling ($5,000 - $7,000)
**What it adds:** The features that let Hansel scale beyond Miami and handle the new MRI center's volume without hiring

**Deliverables:**

1. **WhatsApp Business API Integration**
   - For doctor offices that won't log into a portal (reality: some won't)
   - Doctor receives a WhatsApp message: "New patient: John Smith, Claim #12345. Please schedule and reply with appointment date/time"
   - Doctor replies via WhatsApp → system parses the response and updates the portal automatically
   - Same for appointment confirmations: "Did John Smith show up today?" → Doctor replies "Yes" → system updates everything
   - This is critical for adoption -- meets people where they already are

2. **Automated Escalation Engine**
   - Configurable escalation rules: "If doctor hasn't scheduled patient in 48hrs, send reminder. If 72hrs, flag for Melanie. If 5 days, alert Hansel."
   - Auto-reminders to patients who haven't selected a doctor from the map link
   - Auto-reminders to attorneys who haven't submitted claim numbers
   - Reduces the 20% of work that currently flows up to Hansel ("Hey, take a look at this chat, there's an issue")

3. **Rep Visit Toolkit**
   - Pre-built account summaries for Hansel's reps before weekly doctor visits
   - "Dr. Martinez: 8 patients active, 2 MRIs this month (down from 5 last month), 1 patient with 30-day treatment gap"
   - Talking points auto-generated from data
   - Visit logging: rep marks "visited Dr. Martinez on 3/15, discussed volume drop"

4. **Multi-Location / Network Expansion Tools**
   - Onboarding flow for new doctors: invite link → profile setup → appear on map
   - Onboarding flow for new attorneys: invite link → portal access → can submit patients immediately
   - Bulk import for the new MRI center's 10-20 attorneys and 30 doctors
   - Territory management: assign doctors/attorneys to specific reps

5. **Subscription & Billing (Stripe)**
   - Doctor monthly subscription to be listed in the network
   - Attorney premium tier (optional) for advanced features
   - Stripe integration: auto-billing, invoicing, payment tracking
   - Admin can set pricing per doctor (geographic tiers, specialty tiers)

**What Hansel gets:** The new MRI center's attorneys and doctors can be onboarded in a day instead of weeks of relationship-building group chats. Doctor offices that refuse to use a portal can still participate via WhatsApp. Reps walk into meetings prepared with data. The platform starts generating subscription revenue. Escalations handle themselves instead of flowing to Hansel.

---

### Phase 4: AI & Future (Scope & Price TBD)
**Only discussed after Phases 1-3 are live and generating revenue**

- AI-powered medical records summarization (upload records → get summary)
- AI-assisted demand letter drafting (Hansel mentioned attorneys already using this)
- Predictive case value estimation based on treatment patterns, doctor, injury type
- Patient portal: patients can see their own treatment timeline and upcoming appointments
- Integration with doctor EMR systems (pull treatment data automatically instead of manual updates)

---

## What's Needed from Christian (Due Monday 3/16)

To finalize scope and pricing, we need:

1. **Step-by-step workflow document** -- a "day in the life of Melanie" with screenshots
2. **Zoho screenshots** -- what the task board looks like, what data fields matter
3. **Sample patient template** -- the formatted message Melanie sends to doctor offices
4. **Group chat examples** -- redacted screenshots showing the info flow between attorney → Hansel → doctor
5. **Power BI screenshots** -- what metrics Hansel looks at daily
6. **Doctor/attorney counts** -- how many of each in the current network
7. **Competitor screenshots** -- the photos Hansel took of the other platform
