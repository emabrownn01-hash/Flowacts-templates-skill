# Competitor Analysis — Structure

**Canvas type**: Table / Grid
**Rows**: Variable — one row per competitor (typically 4–6)
**Columns**: 6

This is the live structure Flowacts generates today. Each row is one competitor read left to right: who they are → what type of threat → how they play → where we stand → the evidence → what we do about it.

The live canvas uses bilingual labels (English + 中文). This spec documents both so cross-regional teams can read either. The column values (roles, position tags, action tags) are the same regardless of label language.

---

## How This Canvas Is Laid Out

```
┌────────────┬───────────────┬──────────────────┬─────────────────┬──────────────────┬──────────────────┐
│ COMPETITOR │ A · Role      │ B · Core Play    │ C · Our Position│ D · Evidence     │ E · Action       │
│            │ 竞争角色       │ 对方核心打法       │ 我方相对位置      │ 关键依据/影响      │ 建议动作          │
├────────────┼───────────────┼──────────────────┼─────────────────┼──────────────────┼──────────────────┤
│ Notion AI  │ ● Direct      │ • Ecosystem lock │ [有差距]         │ • 100M+ MAU      │ [Defend]         │
│ (subtitle) │   Competitor  │ • Template dist. │ • bullet        │ • bullet         │ [Close Gap]      │
│            │               │ • Low-price push │ • bullet        │ • our-impact     │ [Monitor]        │
└────────────┴───────────────┴──────────────────┴─────────────────┴──────────────────┴──────────────────┘
```

Every cell except Role/Position/Action is **multi-bullet** — each bullet leads with a bold keyword, then a short explanation. This is denser than a one-line-per-cell table; expect 2–4 bullets per cell.

---

## Column Specifications

### Column 1: Competitor
- **Type**: Free text with subtitle
- **Purpose**: Name the competitor, plus a one-line descriptor of what they are
- **Format**: Bold name on top, muted subtitle below
- **Examples**:
  - **Notion AI** — "All-in-one AI workspace · docs/tables/calendar"
  - **Gamma** — "AI decks & web pages · lightweight creation tool"
  - **MindManager** — "Legacy mind-mapping suite · perpetual desktop license"

---

### Column 2: A · Role (竞争角色)
- **Type**: Enum with colored indicator dot
- **Purpose**: Classify the competitor's strategic relation to your brand

**Allowed values**:

| Value | 中文 | Dot | Meaning |
|---|---|---|---|
| **Direct Competitor** | 直接对手 | Blue ● | Head-to-head rival, same category and customer |
| **Emerging Challenger** | 新兴挑战者 | Amber ● | Fast-growing new entrant disrupting the category |
| **Legacy Player** | 存量玩家 | Purple ● | Established incumbent with stagnating growth |
| **Indirect Alternative** | 间接替代 | Teal ● | Different format solving the same customer need |
| **Future Threat** | 未来威胁 | Amber ● | Adjacent player or tech that could disrupt long-term |

---

### Column 3: B · Core Play (对方核心打法)
- **Type**: Guided free text, **multi-bullet** (2–4 bullets)
- **Purpose**: Break down how the competitor actually wins — their strategic moves
- **Format**: Each bullet leads with a **bold keyword**, then a short explanation
- **What to include**: ecosystem/distribution moves, pricing plays, growth loops, moats

**Example** (Notion AI, translated):
- **Ecosystem lock-in** — AI embedded in existing doc workflow; no migration needed, captures demand via the all-in-one suite
- **Template distribution** — 30k+ official + community templates cover long-tail use cases; ~40% of new users arrive via organic search
- **Low-price wedge** — $8/mo AI add-on bundled with the main subscription; near-zero decision cost

---

### Column 4: C · Our Position (我方相对位置)
- **Type**: Colored status tag + multi-bullet supporting detail (2–3 bullets)
- **Purpose**: Where you stand relative to this competitor across the dimensions that matter
- **Format**: Top-line tag (color-coded), then bullets explaining the nuance

**Allowed position tags**:

| Tag | 中文 | Color | When to use |
|---|---|---|---|
| **Leading** | 领先 | Green | You hold a clear competitive advantage in key domains |
| **Gap / Lagging** | 有差距 | Amber | They're ahead; you need to close specific deficits |
| **Potential Risk** | 有潜在风险 | Amber | Emerging threat; impact unclear but worth monitoring |
| **Partial Substitution Risk** | 局部替代风险 | Amber | Different format, but overlaps in use cases or customer jobs |
| **Ongoing Watch** | 持续观察 | Gray | Low immediate threat; track for long-term shifts |

**Example** (Notion AI, translated):
- Tag: **Gap / Lagging** (amber)
- **Template ecosystem** — behind; founder-led curation can't scale vs. 30k+ community templates
- **Brand perception** — enterprise/Fortune 500 customers associate "AI workspace" with Notion first, ~85%+
- **Our positioning** — AI product suite differentiated via structured canvas + multi-agent workflows, but "why not Notion?" is a top objection in Q3 sales calls

---

### Column 5: D · Evidence / Impact (关键依据/影响)
- **Type**: Multi-bullet guided text (2–4 bullets)
- **Purpose**: Quantifiable proof and strategic implications — what you know, what it means for you
- **Format**: Each bullet = one fact or one impact statement, with bold lead-in

**What to include**:
- **Metrics** — MAU, revenue estimates, market share, funding, growth rate
- **Market moves** — product launches, partnerships, pricing changes, geographic expansion
- **Impact on us** — how their actions constrain your options, force roadmap changes, or open windows

**Example** (Notion AI, translated):
- **Scale** — 100M+ MAU globally; enterprise penetration >85% in Fortune 500 tech sector
- **Template distribution** — long-tail organic search captures demand; drives ~40% new user acquisition
- **Three-channel lock-in** — docs, tables, calendar all interconnected; switching cost is high once embedded
- **Customer education cost** — "Why not just use Notion?" objection increases our pre-sale cycle by ~40% (Q3 2026 data)

---

### Column 6: E · Action (建议动作)
- **Type**: Multiple action tags (color-coded)
- **Purpose**: Strategic or tactical response to the competitive dynamic
- **Format**: One to three action tags per competitor, sometimes stacked

**Allowed action tags**:

| Tag | 中文 | Color | When to use |
|---|---|---|---|
| **Defend** | 防御 | Green | Protect a current strength; active investment to hold position |
| **Close Gap** | 缩短差距 | Amber | Behind in a critical area; prioritize catching up |
| **Monitor** | 监控 | Gray | Track their moves; no immediate resource allocation |
| **Validate** | 有潜在风险 | Amber | Threat unconfirmed; run small experiments before committing |
| **Experiment** | 验证 | Amber | Test hypotheses about the competitive dynamic |
| **Maintain** | 维持 | Green | Already strong or differentiated; sustain current effort |
| **Deprioritize** | 优先级降低 | Gray | Weak competitor or low overlap; shift resources elsewhere |
| **Differentiate** | 差异化 | Blue | Head-to-head won't work; pivot to a distinct value prop |
| **Watchlist** | 持续观察 | Gray | Long-term or indirect threat; passive monitoring only |

**Decision guide**:
- Use **Defend** + **Close Gap** + **Monitor** when facing a strong direct competitor where you're behind in specific areas but differentiated overall
- Use **Validate** + **Experiment** for emerging challengers whose impact is still uncertain
- Use **Maintain** + **Deprioritize** for legacy players you've already outpaced
- Use **Differentiate** for indirect alternatives where head-to-head comparison doesn't apply
- Use **Watchlist** for future threats with no immediate market overlap

---

## Example Row (Notion AI)

| Column | Content |
|---|---|
| **Competitor** | **Notion AI**<br>All-in-one AI workspace · docs/tables/calendar/team wiki |
| **A · Role** | ● Direct Competitor (直接对手) |
| **B · Core Play** | • **Ecosystem lock-in** — AI embedded in doc workflow; no migration, captures all-in-one demand<br>• **Template distribution** — 30k+ templates; ~40% new users via organic search<br>• **Low-price wedge** — $8/mo add-on; near-zero decision friction |
| **C · Our Position** | **Gap / Lagging** (有差距, amber)<br>• Template ecosystem behind; founder curation can't match 30k+ scale<br>• Enterprise brand perception favors Notion (~85%)<br>• "Why not Notion?" is #1 objection in sales (Q3 data) |
| **D · Evidence** | • 100M+ MAU; Fortune 500 tech penetration >85%<br>• Template-driven long-tail SEO; captures 40% new signups<br>• Three-channel lock-in (docs/tables/calendar) = high switching cost<br>• Our sales cycle +40% longer addressing "why not Notion" |
| **E · Action** | **Defend** · **Close Gap** · **Monitor** |

---

## Color Semantics

Flowacts uses color consistently across all tags:

- **Green** — strength, maintain, defend (positive position or action)
- **Amber** — caution, gap, validate (attention needed, uncertain threat)
- **Blue** — differentiate (strategic pivot, not a strength/weakness binary)
- **Purple** — legacy (established but declining relevance)
- **Teal** — indirect (different category, substitution threat)
- **Gray** — low priority, monitor, watch (passive tracking)

Use these colors as semantic cues when filling the canvas — they guide prioritization at a glance.

---

## When to Use This Template

Run a competitor analysis when:
- Entering a new market or segment and need to map the field
- Planning annual strategy and need to anchor positioning decisions
- Facing a new competitive threat and need structured assessment
- Investor or board asks "who do you compete with and how do you win?"

Refresh quarterly for fast-moving markets, annually for stable ones.
