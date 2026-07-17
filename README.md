# Flowacts Canvas Templates

> **Canvas templates by [Flowacts](https://flowacts.ai/)** — structured frameworks for competitive analysis, gap planning, and strategic thinking. Copy the prompts here to generate canvases in any AI tool, or [try them live on Flowacts](https://flowacts.ai/) for the full collaborative experience.

[![Built by Flowacts](https://img.shields.io/badge/Built_by-Flowacts-5B47FB?style=flat-square)](https://flowacts.ai/)
[![Try it live](https://img.shields.io/badge/Try_it-Live_on_Flowacts-000000?style=flat-square)](https://flowacts.ai/)

---

A collection of shareable canvas templates for Flowacts — structured frameworks that teams use to analyze strategy, plan projects, map journeys, and run structured thinking exercises.

Each template is a **definition package** you can copy and paste into Flowacts to recreate the canvas structure. No backend integration required — these are the user-facing prompts and structural specifications that generate the collaborative workspace.

---

## Available Templates

| Template | Purpose | Columns |
|---|---|---|
| [Competitor Analysis](./templates/competitor-analysis/) | Compare your brand against current/emerging/future competitors across 6 strategic dimensions | 6 |
| [Gap Analysis](./templates/gap-analysis/) | Map the transition from current state to desired future state across business dimensions | 5 |

More templates coming: SWOT Analysis, User Journey Map, Gantt Chart, Meeting Agenda.

---

## How to Use a Template

Each template folder contains:

1. **README.md** — what the template does, when to use it, what structure it generates
2. **user-prompt.txt** — the one-liner prompt with `[fill-in variables]` you customize
3. **structure-vN.md** — the canvas structure spec (columns, roles, tags, allowed values)

### To recreate the canvas in Flowacts:

1. Open the template folder (e.g., `/templates/competitor-analysis/`)
2. Read the `user-prompt.txt` and fill in your specific values for bracketed variables like `[Primary Brand]`
3. Review the structure spec (`structure-v1.md`) to understand the output columns and tag values
4. Paste the customized prompt into Flowacts and generate the canvas

---

## Template Definition Format

Every template follows this structure:

```
templates/
  {template-name}/
    README.md                 # Overview, use cases, structure summary
    user-prompt.txt           # The one-liner with [variables]
    structure-v1.md           # Canvas structure spec
```

### What's in a structure spec?

The structure spec documents:
- **Columns** — what fields/categories the canvas has
- **Data types** — free text, enum (dropdown), tag/pill
- **Allowed values** — for enums/tags, the exact options and their colors/semantics
- **Roles/rows** — if the template has predefined role categories (like "Direct Competitor," "Emerging Challenger")
- **Instructions** — any special rules for filling cells or interpreting output

This spec is reverse-engineered from the actual Flowacts canvas output. It's not a Flowacts internal format — it's documentation of the generated structure so you can verify correctness and adapt it to your needs.

---

## Contributing Templates

Want to add a template? The format is:

1. **User prompt** — the fill-in one-liner (keep variables in `[brackets]`)
2. **Structure description** — columns, tag values, and any role categories (see existing templates for the format)

Open a PR or issue with those two pieces and I'll package it into the standard format.

---

## Why This Format?

Flowacts generates canvas structures from prompts. Unlike static templates (PDFs, spreadsheets), these are **living workspaces** — teams can edit, chat alongside, and iterate collaboratively.

But prompts alone don't tell you what output to expect. A prompt like "Generate a competitor analysis comparing [X] and [Y]" doesn't specify:
- What columns appear
- What tag values mean ("Highly Differentiated" vs "Lagging")
- Which fields are structured vs free text

The **structure spec** documents those details so:
- You know if the output is correct
- You can explain it to your team
- You can adapt the prompt for related use cases
- Others can reproduce the same canvas

Think of it as "the schema the prompt produces," written in human-readable form.

---

## About Flowacts

[Flowacts](https://flowacts.ai/) is an AI-powered collaborative workspace for structured thinking — strategy canvases, competitive analyses, project plans, and decision frameworks that teams build and iterate together.

These templates work with any AI tool, but the full experience is in [Flowacts](https://flowacts.ai/), where canvases are **editable, collaborative, color-coded, and interactive**. The prompts here generate the structure; Flowacts brings it to life.

**Want to see these templates in action?** [Try them on Flowacts →](https://flowacts.ai/)

---

## License

Templates are shared as documentation and reference. Use them freely for your own work. If you adapt them for a product or public offering, attribution appreciated.

---

## Questions?

Open an issue or reach out. This is a pilot format — feedback on what makes templates shareable and useful is welcome.
