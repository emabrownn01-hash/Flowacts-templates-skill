# Gap Analysis — Structure v1 (Current Live)

**Version**: v1 (live in Flowacts today)
**Canvas type**: Table / Grid
**Columns**: 5 (Dimension, Current State, Future State, Gap, Action)
**Rows**: Variable — one row per dimension being assessed

---

## How This Canvas Is Laid Out

This canvas is a **table**. The first column names the dimension being assessed; the next four columns describe that dimension's present state, target state, gap, and action. Reading left to right along a single row tells one complete story for one dimension: what it is → where you are now → where you want to be → what's missing → what to do about it.

```
┌──────────────┬─────────────────┬─────────────────┬─────────────────┬─────────────────┐
│  Dimension   │  Current State  │  Future State   │      Gap        │     Action      │
├──────────────┼─────────────────┼─────────────────┼─────────────────┼─────────────────┤
│ Team         │ 5 engineers,    │ 20 engineers    │ 15 hires; no    │ Hire eng lead + │
│              │ founder-led     │ + PM + design   │ PM or design    │ recruiter in Q1 │
├──────────────┼─────────────────┼─────────────────┼─────────────────┼─────────────────┤
│ Product      │ Single-tenant   │ Multi-tenant    │ No SSO,         │ Build enterprise│
│              │ MVP             │ SaaS platform   │ billing, RBAC   │ tier roadmap    │
├──────────────┼─────────────────┼─────────────────┼─────────────────┼─────────────────┤
│ Go-to-market │ Founder sells   │ Dedicated sales │ No repeatable   │ Hire 3 AEs,     │
│              │ direct          │ team + partners │ sales motion    │ define playbook │
└──────────────┴─────────────────┴─────────────────┴─────────────────┴─────────────────┘
```

**The dimensions (Team, Product, Go-to-market above) are examples.** Flowacts picks the dimensions that fit your business — common ones are Team, Product, Technology / AI, Operations, Go-to-market, Customers, Revenue Model, and Capabilities.

---

## Column Specifications

### Column 1: Dimension
- **Type**: Free text (row label)
- **Purpose**: Name the area of the business being assessed on this row
- **Format**: Short label, left-aligned
- **Examples**: "Team", "Product", "Technology / AI", "Go-to-market", "Revenue Model"

---

### Column 2: Current State
- **Type**: Free text
- **Purpose**: Describe where the business stands today for this dimension
- **Format**: Short phrase or 1-2 sentences, plain text
- **What to include**:
  - The present model, capability, or metric (e.g., "Single-tenant MVP", "5 engineers, founder-led", "Founder sells directly")
  - Be factual and specific — this is the honest baseline, not aspiration

**Examples**:
- "Manual onboarding handled by founders"
- "Single-region deployment on one cloud provider"
- "Consulting-led revenue (founder's client work)"

---

### Column 3: Future State
- **Type**: Free text
- **Purpose**: Describe the desired target state for this dimension
- **Format**: Short phrase or 1-2 sentences, plain text
- **What to include**:
  - The target model, capability, or metric you're transitioning toward (e.g., "Multi-tenant SaaS platform", "20-person team including dedicated PM, design, and sales roles")
  - Keep it concrete and outcome-oriented so the gap is measurable

**Examples**:
- "Self-serve onboarding with in-product guides"
- "Multi-region, multi-cloud with 99.9% uptime SLA"
- "Recurring subscription revenue with annual contracts"

---

### Column 4: Gap
- **Type**: Free text
- **Purpose**: Name what's missing or must change to move from current to future for this dimension
- **Format**: Short phrase or 1-2 sentences, plain text
- **What to include**:
  - The concrete delta — missing capabilities, resources, skills, or systems (e.g., "No billing or RBAC system", "15 hires needed; no PM or design function")
  - Focus on the difference, not the solution (the solution belongs in Action)

**Examples**:
- "No self-serve flow; everything is manual"
- "No infrastructure automation or multi-region tooling"
- "No subscription billing system, no pricing page, no enterprise sales process"

---

### Column 5: Action
- **Type**: Free text
- **Purpose**: Define the concrete step(s) to close the gap for this dimension
- **Format**: Action-oriented phrase or 1-2 sentences, plain text
- **What to include**:
  - A specific, ideally time-boxed action (e.g., "Hire eng lead + recruiter in Q1", "Build enterprise tier roadmap; ship SSO + billing next two quarters")
  - Make it something an owner could pick up and execute

**Examples**:
- "Ship a self-serve signup flow by end of Q2"
- "Adopt infrastructure-as-code and add a second region"
- "Integrate Stripe Billing by Q1 2027; publish transparent pricing by Q4 2026"

---

## Reading a Single Row

Each row is one dimension read left to right:

**Dimension: Product**
- **Current State**: Single-tenant MVP
- **Future State**: Multi-tenant SaaS platform
- **Gap**: No SSO, usage-based billing, or role-based access control
- **Action**: Build an enterprise-tier roadmap and prioritize SSO + billing for next two quarters

**Interpretation**: The product must evolve from a single-customer MVP into a true multi-tenant platform. The missing enterprise features (SSO, billing, RBAC) are the gap, and the action sequences them into the roadmap.

---

## Usage Notes

1. **All five columns per row**: Every dimension should have an entry in all five columns. A dimension with a Current and Future state but no Gap or Action reads as incomplete.
2. **Pick 3–7 dimensions**: Too few misses important areas; too many dilutes focus. Common sets: Team, Product, Technology/AI, Operations, Go-to-market, Revenue Model.
3. **Keep entries scannable**: This is a planning canvas, not a document. Short phrases beat paragraphs — detail can live in linked notes or chat.
4. **Gap ≠ Action**: The Gap names the deficit ("no billing system"); the Action names the move ("integrate Stripe Billing in Q2"). Keep them distinct.
5. **Revisit as you execute**: As actions complete, update the Current State so the gap shrinks over time.

---

## Verification Checklist

When you generate this template, verify:
- [ ] 5 columns appear: Dimension, Current State, Future State, Gap, Action
- [ ] Each row is one dimension with entries across all five columns
- [ ] Dimension labels are concise (Team, Product, Go-to-market, etc.)
- [ ] Current/Future States are factual and concrete
- [ ] Gap entries name what's missing (not the solution)
- [ ] Action entries are concrete and executable

If the structure doesn't match, refine the prompt with clearer current/future descriptions and explicit dimension names.
