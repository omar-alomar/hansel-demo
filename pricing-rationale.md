# Pricing Rationale (Internal -- DO NOT share with client)

## Hansel's Budget Psychology

- Reference point: Paid $5K initial + incremented to $10-15K total for Zoho customization with a dev in India
- Hired Melanie in Mexico to save on US labor costs (probably paying her $1,500-2,500/mo)
- Called tech "alien world" -- has no concept of what software costs
- No stated budget
- Frugal operator, but has real money (multiple MRI centers, marketing reps, Heat game entertainment)

## What Hansel Can Afford

- Owns multiple MRI centers in South Florida (PI-focused)
- ~100 new patients/month, many needing MRIs at HIS centers
- PI MRIs bill at $3,000-5,000 each
- Even 30-40 MRIs/month at his centers = $90K-200K/month in MRI revenue
- Has salaried marketing reps (plural) + entertainment budgets
- Just acquired another MRI center
- Estimated gross revenue: $2-4M+/year

He CAN pay $23K. The question is whether he WILL.

## Why $10K for Phase 1 (not $5K, not $20K)

- $5K would match his Zoho reference but would undervalue the work and set a bad precedent for future phases
- $20K would give sticker shock -- it's more than his entire Zoho investment
- $10K is 2x his initial Zoho cost, which feels proportional to "this replaces Zoho entirely plus adds 3 more portals and a maps integration"
- $10K is a round number that's easy to say yes to
- At 50% upfront ($5K), the commitment is exactly what he paid to start the Zoho build -- psychologically familiar

## What It Actually Costs Us to Build

Phase 1 (realistic build time with AI tools): 2-3 weeks
- Next.js app with 4 role-based portals
- Google Maps integration
- PostgreSQL database
- Twilio SMS + SendGrid email
- Auth system (NextAuth or Clerk)
- Deploy on Vercel + AWS RDS

Phase 2: 1.5-2 weeks
Phase 3: 1.5-2 weeks

Monthly costs to us:
- AWS RDS: ~$15-30/mo
- Twilio SMS: ~$50-100/mo (depends on volume)
- SendGrid: ~$20/mo
- Google Maps API: ~$50-100/mo
- Vercel hosting: $20/mo
- Total: ~$150-250/mo

We charge $600/mo. Margin on the monthly fee: ~$350-450/mo.

## The Revenue Share Option

Included as an alternative in case he pushes back on the fixed pricing.

- Reduced build cost: $14K total (vs $23.5K)
- We give up $9.5K upfront
- We get 12% of subscription revenue in perpetuity
- Break-even scenario: if platform generates $6,600/mo in subscriptions, our 12% = $792/mo, and we recoup the $9.5K discount in 12 months
- Upside scenario: 100 doctors at $200/mo = $20K/mo revenue, our 12% = $2,400/mo = $28.8K/year passive income

The revenue share is the better long-term play IF the platform actually generates subscription revenue. But that depends on Hansel actually selling subscriptions, which is uncertain.

## Negotiation Notes

- If he tries to get Phase 1 below $8K, push back. Explain the 4 portals, maps integration, notification system. "This isn't a website, it's a business operations platform."
- If he wants to start even smaller (just the map + admin dashboard, no doctor/attorney portals), you could do a "Phase 0.5" for $5-6K, but the value prop is weaker without the portals
- The monthly fee is non-negotiable. Twilio and AWS cost real money, and you need recurring revenue.
- Don't mention your actual build timeline. If he knows it's 2-3 weeks, $10K feels expensive. Frame it as 4-6 weeks (which includes design, feedback loops, revisions, testing).
- Phase 4 (AI) is deliberately unpriced. Once he's invested $23K+ and dependent on the platform, AI features become premium upsells at whatever price the market bears.
