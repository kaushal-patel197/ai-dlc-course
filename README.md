# AI-DLC Interactive Course — README

A LiaScript-flavored Markdown course with embedded D3 visualizations. 815 lines, 11 sections, 4 interactive D3 visualizations, ~20 quiz checkpoints.

## How to run it (three options, fastest first)

### Option 1 — LiaScript live viewer (zero setup)

If you host the `.md` file anywhere public (Gist, raw GitHub URL, S3 bucket), paste the URL after:

```
https://liascript.github.io/course/?<YOUR-URL>
```

Example:

```
https://liascript.github.io/course/?https://gist.githubusercontent.com/you/abc123/raw/ai-dlc-course.md
```

The live viewer handles LiaScript directives, executes the embedded D3, and gives you navigation + quiz feedback.

### Option 2 — Local preview via LiaScript editor

1. Go to <https://liascript.github.io/LiveEditor/>
1. Paste the file contents into the left pane
1. Preview renders on the right

No install required.

### Option 3 — Self-host

Clone [LiaScript-Devel](https://github.com/LiaScript/LiaScript) or use the CLI:

```bash
npm install -g @liascript/exporter
liaex --input ai-dlc-course.md --output ./build --format html
```

Produces a static HTML site you can serve anywhere.

## What’s inside

|Section|Content                                                  |Viz             |
|-------|---------------------------------------------------------|----------------|
|1      |Pretest (4 Qs)                                           |—               |
|2      |Core mental model: AI-DLC vs Copilot vs Devin vs Kiro SDD|D3 radar chart  |
|3      |Glossary drill (14 terms) + rapid-fire quiz              |—               |
|4      |Three-phase workflow with clickable stages               |D3 phase flow   |
|5      |Rules + Extensions architecture                          |D3 repo tree    |
|6      |Evolution since July 2025                                |D3 timeline     |
|7      |AI-DLC vs Kiro SDD                                       |Comparison table|
|8      |TAM security questions (3 verbatim) + practice prompt    |—               |
|9      |Post-test (6 Qs, mirrors pretest)                        |—               |
|10     |Primary + secondary + skeptical sources                  |—               |
|11     |Closing synthesis                                        |—               |

## Speedrun path

If you’ve got 10 minutes before your meeting, do only:

- **§2** (mental model)
- **§4** (three-phase workflow)
- **§6** (what’s new since July 2025)
- **§8** (TAM questions — say each one aloud)

Skip the rest. The D3 visualizations in these four sections carry most of the cognitive load anyway.

## Dependencies

- D3 v7 from CDN (loaded automatically via the LiaScript `script:` directive in the frontmatter)
- No other external assets

## File

- `ai-dlc-course.md` — 40 KB, single file, self-contained.

## License / usage

Personal briefing material. Inline citations throughout link to the primary sources (AWS DevOps blog, awslabs GitHub, re:Invent recordings, practitioner writing) so you can verify or deep-dive.
