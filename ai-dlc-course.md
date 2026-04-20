<!--
author:   AI-DLC Field Guide
email:    —
version:  1.0.0
language: en
narrator: US English Female
comment:  Interactive course distilling AWS's AI-Driven Development Life Cycle (AI-DLC) into a ~45-minute drill. Built for a practitioner with a spec-driven-dev background who needs to walk into an AWS meeting sounding fluent.
mode:     Presentation
edit:     false
logo:

icon:     https://github.com/awslabs.png

script:   https://d3js.org/d3.v7.min.js
-->

# AI-DLC Interactive Field Guide

> **Audience:** A Senior AI Engineer already fluent in spec-driven development who needs to internalize AWS's AI-Driven Development Life Cycle (AI-DLC) before an AWS meeting.
> **Method:** Seven modules. Four D3 visualizations. Quiz checkpoints. Roughly 45 minutes full, or a 10-minute speedrun.

**Speedrun path:** Sections 2 → 4 → 6 → 8. Do the quizzes. Skip the rest only if you really must.

**Full path:** Linear, all sections, all quizzes, including the TAM-question drill at the end.

                           --{{0}}--
Welcome. This course compresses the AWS AI-Driven Development Life Cycle into a tight, interactive drill. Take the pretest first to calibrate where you are.

## 1. Pretest — Where are you?

Answer these four questions honestly before starting. We'll revisit them at the end.

### 1.1 — What replaces the "sprint" in AI-DLC?

- [[ ]] Iteration
- [[X]] Bolt
- [[ ]] Cycle
- [[ ]] Burst

                            --{{0}}--
If you guessed "Bolt" — good. It's deliberately different from Agile vocabulary to signal a compressed, hours-to-days cadence rather than the two-week rhythm.

### 1.2 — Which phase of AI-DLC is explicitly a *placeholder* in the current open-source release?

- [[ ]] Inception
- [[ ]] Construction
- [[X]] Operations
- [[ ]] All three are fully specified

                            --{{0}}--
Operations. This matters for your meeting — if AWS's pitch leans on "full lifecycle," the Operations phase is vapor as of v0.1.7.

### 1.3 — The awslabs/aidlc-workflows repo is written primarily in which language?

- [[ ]] Python
- [[ ]] TypeScript
- [[X]] Markdown
- [[ ]] YAML

                            --{{0}}--
Markdown. The Python in the GitHub language stats is the optional evaluator tool — the methodology itself is prose rules.

### 1.4 — What's the activation phrase that triggers the AI-DLC workflow in a coding agent?

    [[ Using AI-DLC ]]

[[?]] Three words. Starts with "Using."

                            --{{0}}--
"Using AI-DLC, ..." — followed by your intent. Same phrase works in Kiro, Amazon Q, Claude Code, Cursor, Cline, Copilot.

### Pretest score

How did you do? Let's move on.

## 2. The Core Mental Model

AI-DLC sits in a quadrant with three neighbors. Knowing the differences is the single highest-leverage thing you can internalize before the meeting.

                            --{{0}}--
AI-DLC sits in a quadrant with three neighbors. Knowing the differences is the most important thing you can learn before the meeting.

### 2.1 — The two axes

AWS frames AI-DLC on two dimensions ([Raja SP, Jul 2025](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/)):

1. **AI-Powered Execution with Human Oversight** — the AI drives; humans gate.
2. **Dynamic Team Collaboration** — real-time Mob rituals replace async ceremonies.

                            {{1}}
Compare to the neighbors:

| Approach | Who initiates | Human gate | Process artifacts |
|---|---|---|---|
| AI-assisted (Copilot) | Human | Continuous (accept/reject) | None |
| AI-autonomous (Devin) | AI | None / end-of-task | Sparse |
| Vanilla Kiro SDD | Human prompts | Ad hoc | 3 files |
| **AI-DLC** | **AI drives** | **Per-stage, explicit** | **Full `aidlc-docs/` tree** |

### 2.2 — D3 comparison radar

Hover each polygon below. Six axes, four methodologies. The larger the area on a given axis, the more the methodology emphasizes that dimension.

<div id="radar-viz" style="width:100%;max-width:640px;margin:1em auto;"></div>
<style>
.radar-axis { stroke: #999; stroke-width: 0.5; }
.radar-label { font: 11px sans-serif; fill: #333; }
.radar-grid { fill: none; stroke: #ccc; stroke-dasharray: 2,2; }
.radar-poly { fill-opacity: 0.25; stroke-width: 2; cursor: pointer; transition: fill-opacity 0.2s; }
.radar-poly:hover { fill-opacity: 0.55; }
.radar-legend { font: 12px sans-serif; cursor: pointer; }
</style>
<script>
(function() {
  function draw() {
    if (typeof d3 === 'undefined') { setTimeout(draw, 200); return; }
    const el = document.getElementById('radar-viz');
    if (!el) return;
    el.innerHTML = '';
    const W = 560, H = 460, cx = W/2, cy = H/2 + 10, R = 150;
    const axes = ['Human Oversight','Audit Trail','Speed','Tool Lock-in','Process Weight','Compliance Gates'];
    const data = [
      {name:'AI-assisted (Copilot)', color:'#888', vals:[2,0,5,1,0,0]},
      {name:'AI-autonomous (Devin)', color:'#d33', vals:[0,1,5,2,1,0]},
      {name:'Kiro SDD (vanilla)',     color:'#39c', vals:[3,2,3,4,2,1]},
      {name:'AI-DLC',                 color:'#e97', vals:[4,5,4,0,4,5]}
    ];
    const MAX = 5;
    const svg = d3.select(el).append('svg').attr('viewBox', `0 0 ${W} ${H}`).attr('width','100%');
    // grid rings
    for (let r = 1; r <= MAX; r++) {
      const pts = axes.map((_,i) => {
        const a = (Math.PI*2*i/axes.length) - Math.PI/2;
        return [cx + Math.cos(a)*R*r/MAX, cy + Math.sin(a)*R*r/MAX];
      });
      svg.append('polygon').attr('class','radar-grid').attr('points', pts.map(p => p.join(',')).join(' '));
    }
    // axes + labels
    axes.forEach((ax,i) => {
      const a = (Math.PI*2*i/axes.length) - Math.PI/2;
      svg.append('line').attr('class','radar-axis')
        .attr('x1',cx).attr('y1',cy)
        .attr('x2',cx+Math.cos(a)*R).attr('y2',cy+Math.sin(a)*R);
      svg.append('text').attr('class','radar-label')
        .attr('x',cx+Math.cos(a)*(R+22))
        .attr('y',cy+Math.sin(a)*(R+22))
        .attr('text-anchor','middle').attr('dominant-baseline','middle')
        .text(ax);
    });
    // polygons
    data.forEach(d => {
      const pts = d.vals.map((v,i) => {
        const a = (Math.PI*2*i/axes.length) - Math.PI/2;
        return [cx + Math.cos(a)*R*v/MAX, cy + Math.sin(a)*R*v/MAX];
      });
      svg.append('polygon')
        .attr('class','radar-poly')
        .attr('points', pts.map(p => p.join(',')).join(' '))
        .attr('fill', d.color).attr('stroke', d.color)
        .append('title').text(d.name);
    });
    // legend
    data.forEach((d,i) => {
      const g = svg.append('g').attr('transform', `translate(10, ${20 + i*18})`);
      g.append('rect').attr('width',12).attr('height',12).attr('fill',d.color).attr('fill-opacity',0.4).attr('stroke',d.color);
      g.append('text').attr('class','radar-legend').attr('x',18).attr('y',10).text(d.name);
    });
  }
  draw();
})();
</script>

                            --{{0}}--
Look at the radar. AI-DLC wins on Human Oversight, Audit Trail, and Compliance Gates. It scores zero on Tool Lock-in because it's tool-agnostic Markdown. AI-assisted and AI-autonomous coding are fast and cheap but leave no paper trail.

### 2.3 — Quiz: placement

Which of the following most distinguishes AI-DLC from AI-autonomous coding (Devin-style)?

- [[ ]] AI-DLC uses more sophisticated models
- [[ ]] AI-DLC is faster
- [[X]] AI-DLC requires explicit human approval at per-stage gates
- [[ ]] AI-DLC cannot use agents

                            --{{0}}--
Correct. The Nov 2025 open-sourcing blog explicitly names "over-automation" as an anti-pattern. Every stage emits a plan that must be human-approved.

Which statement is **most accurate** about AI-DLC's relationship to Kiro?

- [[ ]] AI-DLC replaces Kiro
- [[ ]] Kiro replaces AI-DLC
- [[X]] Kiro is one possible execution host for AI-DLC; the methodology is tool-agnostic
- [[ ]] They are incompatible

                            --{{0}}--
Correct. The AI-DLC repo ships rules that install into Kiro, Amazon Q, Claude Code, Cursor, Cline, Copilot, and Antigravity. Kiro happens to be the native AWS IDE, but it's not required.

## 3. Glossary Drill

Twelve terms. Click-to-reveal definitions. Then a rapid-fire quiz.

### 3.1 — Flashcards

{{1}} **Bolt** — AI-DLC's replacement for the Agile sprint. A compressed work cycle measured in *hours to days*, not weeks. 10–26 human verification points per bolt per external analyses.

{{2}} **Mob Elaboration** — Inception-phase ritual: the team validates AI-generated requirements/stories/units together, synchronously, not async.

{{3}} **Mob Construction** — Construction-phase ritual: real-time clarification of architecture/code/tests with the agent.

{{4}} **Unit of Work** — Replaces the Agile epic. Decomposed in Inception under `aidlc-docs/units/`.

{{5}} **Steering Files / Rules** — Same thing, different tool names. Kiro: `.kiro/steering/`. Amazon Q: `.amazonq/rules/`. Cursor: `.cursor/rules/`. Claude Code: `CLAUDE.md`. Cline: `.clinerules/`. One Markdown contract; many installation targets.

{{6}} **Workflow Scaffolds** — AWS's umbrella term for those rule/steering customizations. "Transforms AI from a passive assistant into an adaptive decision engine."

{{7}} **Semantic Context Building** — Brownfield technique. Compress a large codebase into a high *semantics-per-token* representation (structure, data flow, APIs) before making changes. Happens in Inception's Reverse Engineering stage.

{{8}} **Core workflow + Rule details** — Two-tier loader: always-loaded `aws-aidlc-rules/core-workflow.md` + lazy-loaded `aws-aidlc-rule-details/{common,inception,construction,operations,extensions}/` for token efficiency.

{{9}} **Extensions** — Opt-in (or always-enforced) rule layers. Each has `<name>.md` + optional `<name>.opt-in.md`. Ships with `security/baseline` and `testing/property-based`. Rules act as **blocking constraints** at stage gates. IDs like `SECURITY-01`, `COMPLIANCE-01`.

{{10}} **`aidlc-docs/`** — The audit-grade artifact tree written into the user's repo. Contains `aidlc-state.md`, immutable `audit.md`, `execution-plan.md`, `requirements/`, `user-stories/`, `units/`, `functional-design/`, `nfr-design/`, `code/`, `tests/`.

{{11}} **`audit.md`** — Immutable append-only log. ISO-8601 timestamps. Raw user input captured verbatim, never paraphrased. This is your compliance artifact.

{{12}} **Principle 10 ("No hard-wired, opinionated SDLC workflows")** — The meta-principle. Agent recommends the plan depth per intent. No forced template.

{{13}} **AI-Native Builders Community** — Invite-curated AWS peer network, launched by Swami Sivasubramanian at AWS DevSphere Bengaluru (Aug 2025). No self-serve signup as of April 2026.

{{14}} **Unicorn Gym** — AWS engagement program announced at re:Invent 2025 DVT214 where AWS engineers co-build with customers using AI-DLC. Ask about this at your meeting.

### 3.2 — Rapid-fire quiz

**Q1.** The AI-DLC replacement for the Agile *epic* is the:

    [[ Unit of Work ]]

[[?]] Two words, starts with "Unit."

**Q2.** The two canonical Mob rituals are Mob ______ and Mob ______.

- [[X]] Elaboration / Construction
- [[ ]] Planning / Execution
- [[ ]] Design / Review
- [[ ]] Inception / Operations

**Q3.** Which of these is **always enforced** (not opt-in) if present in an Extension?

- [[X]] Rules without an `.opt-in.md` file
- [[ ]] All rules
- [[ ]] No rules — everything is opt-in
- [[ ]] Only security rules

                            --{{0}}--
Exactly. If there's no `.opt-in.md` file alongside the rule, it's mandatory. This is the hook you'll want to use for org-level compliance bundles.

**Q4.** The `audit.md` file is:

- [[ ]] Optional
- [[ ]] Regenerated each run
- [[X]] Immutable, append-only, with ISO-8601 timestamps and raw user input
- [[ ]] Only created for regulated industries

**Q5.** Principle 10 states that AI-DLC has:

- [[ ]] At most 10 rules
- [[ ]] Exactly 10 phases
- [[X]] No hard-wired, opinionated SDLC workflows — the agent adapts
- [[ ]] 10 steering file templates

## 4. The Three-Phase Workflow

**Inception** (what & why) → **Construction** (how) → **Operations** (deploy & run — placeholder).

                            --{{0}}--
Three phases. Inception is what and why. Construction is how. Operations is deploy and run — but it's a placeholder as of version 0.1.7.

### 4.1 — D3 phase flow

Click a stage to see its artifacts. Mandatory stages are solid; conditional stages are dashed; the placeholder Operations phase is grey.

<div id="phase-viz" style="width:100%;margin:1em auto;"></div>
<div id="phase-detail" style="min-height:80px;padding:0.6em 1em;margin:0.5em 0;border-left:3px solid #888;background:#fafafa;font:13px sans-serif;">
  Click a stage above.
</div>
<style>
.stage-box { cursor: pointer; transition: opacity 0.2s; }
.stage-box:hover { opacity: 0.75; }
.stage-label { font: 11px sans-serif; pointer-events: none; fill: #fff; }
.phase-label { font: bold 13px sans-serif; fill: #222; }
.gate { fill: #e97; stroke: #b53; }
.arrow { stroke: #666; stroke-width: 1.5; fill: none; marker-end: url(#arrow); }
</style>
<script>
(function() {
  function draw() {
    if (typeof d3 === 'undefined') { setTimeout(draw, 200); return; }
    const el = document.getElementById('phase-viz');
    if (!el) return;
    el.innerHTML = '';
    const W = 920, H = 380;
    const svg = d3.select(el).append('svg').attr('viewBox', `0 0 ${W} ${H}`).attr('width','100%');
    svg.append('defs').append('marker')
      .attr('id','arrow').attr('viewBox','0 -5 10 10').attr('refX',10).attr('refY',0)
      .attr('markerWidth',6).attr('markerHeight',6).attr('orient','auto')
      .append('path').attr('d','M0,-5L10,0L0,5').attr('fill','#666');

    const phases = [
      {
        name:'INCEPTION (what & why)', x:20, color:'#4a90e2',
        stages:[
          {n:'Workspace Detection', m:true, d:'Mandatory. Agent scans existing repo to set context.'},
          {n:'Requirements Analysis', m:true, d:'Mandatory. Extension opt-ins surfaced here as multiple-choice prompts. Produces requirements.md, personas.md.'},
          {n:'Workflow Planning', m:true, d:'Mandatory. Agent proposes which conditional stages will run. Produces execution-plan.md. Human approval gate.'},
          {n:'Reverse Engineering', m:false, d:'Conditional (brownfield only). Semantic-context build. Compresses codebase into high-signal representation.'},
          {n:'User Stories', m:false, d:'Conditional. Produces stories.md.'},
          {n:'Application Design', m:false, d:'Conditional. Produces components.md, services.md.'},
          {n:'Units Generation', m:false, d:'Conditional. Produces units/ decomposition.'}
        ]
      },
      {
        name:'CONSTRUCTION (how)', x:330, color:'#7c4ae2',
        stages:[
          {n:'Functional Design', m:false, d:'Conditional. Produces business-logic-model.md, business-rules.md, domain-entities.md.'},
          {n:'NFR Requirements', m:false, d:'Conditional. Non-functional requirements capture.'},
          {n:'NFR Design', m:false, d:'Conditional. Produces nfr-design-patterns.md.'},
          {n:'Infrastructure Design', m:false, d:'Conditional. Produces infrastructure-design.md.'},
          {n:'Code Generation', m:true, d:'Mandatory. Per-unit <unit>-code-generation-plan.md + code/.'},
          {n:'Build & Test', m:true, d:'Mandatory. Produces tests/, build-and-test-summary.md.'}
        ]
      },
      {
        name:'OPERATIONS (placeholder)', x:640, color:'#999',
        stages:[
          {n:'(Not yet specified)', m:false, d:'Placeholder as of v0.1.7. Deploy/monitor/incident-response live here in the roadmap, but are not implemented. Build/test currently live in Construction.'}
        ]
      }
    ];

    phases.forEach(p => {
      svg.append('text').attr('class','phase-label').attr('x', p.x + 120).attr('y', 28).attr('text-anchor','middle').text(p.name);
      p.stages.forEach((s,i) => {
        const y = 50 + i*40;
        const g = svg.append('g').attr('class','stage-box').on('click', () => {
          document.getElementById('phase-detail').innerHTML =
            `<b>${s.n}</b> &middot; ${s.m ? 'Mandatory' : 'Conditional'}<br>${s.d}`;
        });
        g.append('rect').attr('x', p.x).attr('y', y).attr('width', 240).attr('height', 32).attr('rx', 4)
          .attr('fill', p.color).attr('fill-opacity', s.m ? 0.9 : 0.5)
          .attr('stroke', p.color).attr('stroke-width', 1.5)
          .attr('stroke-dasharray', s.m ? 'none' : '4,3');
        g.append('text').attr('class','stage-label').attr('x', p.x + 120).attr('y', y + 20).attr('text-anchor','middle').text(s.n);
      });
    });

    // gates between phases
    svg.append('circle').attr('class','gate').attr('cx', 295).attr('cy', 60).attr('r', 10);
    svg.append('text').attr('x', 295).attr('y', 80).attr('text-anchor','middle').attr('font-size','10').attr('fill','#b53').text('GATE');
    svg.append('circle').attr('class','gate').attr('cx', 605).attr('cy', 60).attr('r', 10);
    svg.append('text').attr('x', 605).attr('y', 80).attr('text-anchor','middle').attr('font-size','10').attr('fill','#b53').text('GATE');

    svg.append('path').attr('class','arrow').attr('d', 'M265,66 L285,66');
    svg.append('path').attr('class','arrow').attr('d', 'M305,66 L325,66');
    svg.append('path').attr('class','arrow').attr('d', 'M575,66 L595,66');
    svg.append('path').attr('class','arrow').attr('d', 'M615,66 L635,66');
  }
  draw();
})();
</script>

                            --{{0}}--
Click each stage. Notice how most Inception stages are conditional — that's Principle 10 in action. Only three stages are truly mandatory in Inception. The gates between phases are explicit human approval checkpoints.

### 4.2 — Gate placement

Where does human approval sit? Three places:

1. **After the execution plan** (end of Workflow Planning). This is your "does this plan make sense?" gate.
2. **After each stage's generated artifacts.** Completion messages are standardized 2-option menus — the repo explicitly forbids "emergent 3-option menus" so gating stays auditable.
3. **Before any enabled Extension's verification passes.** Extensions are blocking; they run before a stage can complete.

### 4.3 — Quiz

**Q1.** Which stage is **mandatory** in Inception?

- [[ ]] Reverse Engineering
- [[ ]] Application Design
- [[X]] Requirements Analysis
- [[ ]] User Stories

**Q2.** Operations phase currently contains:

- [[ ]] Deploy + monitor + incident response
- [[ ]] A shortened bolt cycle
- [[X]] A placeholder — build/test live in Construction instead
- [[ ]] An AI-autonomous runtime

                            --{{0}}--
This matters. If AWS pitches you on "full SDLC coverage," the Operations phase is not there yet.

**Q3.** Completion messages at stage boundaries are:

- [[X]] Standardized 2-option menus
- [[ ]] Free-form agent output
- [[ ]] 3-option menus
- [[ ]] Just a confirmation button

                            --{{0}}--
Right. This is a deliberate design choice for audit clarity.

## 5. Rules & Steering Architecture

How the rules layer. The part most relevant to a multi-BU portfolio.

### 5.1 — D3 repo tree

Hover or click nodes. Notice how the extensions layer is isolated — that's your customization surface.

<div id="tree-viz" style="width:100%;margin:1em auto;"></div>
<style>
.node circle { fill: #4a90e2; stroke: #2558a0; stroke-width: 1.5; cursor: pointer; }
.node.extension circle { fill: #e97; stroke: #b53; }
.node.core circle { fill: #7c4ae2; stroke: #4e2a99; }
.node.placeholder circle { fill: #aaa; stroke: #777; }
.node text { font: 11px sans-serif; fill: #222; }
.link { fill: none; stroke: #888; stroke-width: 1.5; }
</style>
<script>
(function() {
  function draw() {
    if (typeof d3 === 'undefined') { setTimeout(draw, 200); return; }
    const el = document.getElementById('tree-viz');
    if (!el) return;
    el.innerHTML = '';
    const data = {
      name: 'aidlc-rules/',
      children: [
        { name: 'aws-aidlc-rules/', type:'core', children: [
          { name: 'core-workflow.md', type:'core' }
        ]},
        { name: 'aws-aidlc-rule-details/', children: [
          { name: 'common/', children: [] },
          { name: 'inception/', children: [] },
          { name: 'construction/', children: [] },
          { name: 'operations/', type:'placeholder', children: [] },
          { name: 'extensions/', type:'extension', children: [
            { name: 'security/', type:'extension', children: [
              { name: 'baseline/', type:'extension' }
            ]},
            { name: 'testing/', type:'extension', children: [
              { name: 'property-based/', type:'extension' }
            ]},
            { name: 'YOUR-ORG/', type:'extension', children: [
              { name: '(add your own)', type:'extension' }
            ]}
          ]}
        ]}
      ]
    };
    const W = 900, H = 520;
    const root = d3.hierarchy(data);
    const tree = d3.tree().size([H - 40, W - 260]);
    tree(root);
    const svg = d3.select(el).append('svg').attr('viewBox', `0 0 ${W} ${H}`).attr('width','100%');
    const g = svg.append('g').attr('transform','translate(140,20)');
    g.selectAll('.link').data(root.links()).join('path').attr('class','link')
      .attr('d', d3.linkHorizontal().x(d => d.y).y(d => d.x));
    const nodes = g.selectAll('.node').data(root.descendants()).join('g')
      .attr('class', d => 'node ' + (d.data.type || ''))
      .attr('transform', d => `translate(${d.y},${d.x})`);
    nodes.append('circle').attr('r', 5);
    nodes.append('text')
      .attr('dy', 4)
      .attr('x', d => d.children ? -8 : 8)
      .attr('text-anchor', d => d.children ? 'end' : 'start')
      .text(d => d.data.name);
  }
  draw();
})();
</script>

                            --{{0}}--
Purple is the single always-loaded orchestrator. Blue are the lazy-loaded rule details. Orange is your extension territory — where your security baselines, compliance regimes, and org-specific rules live. Grey is the Operations placeholder.

### 5.2 — The two-tier loader

One always-loaded file plus lazy-loaded details = token efficiency. The agent only pulls in `construction/code-generation.md` when it actually needs it, not on every turn.

    Claude Code:  CLAUDE.md                          (points to core-workflow.md)
    Kiro:         .kiro/steering/                    (same rules, different path)
    Amazon Q:     .amazonq/rules/                    (same rules, different path)
    Cursor:       .cursor/rules/                     (same rules, different path)
    Cline:        .clinerules/                       (same rules, different path)
    Copilot:      .github/copilot-instructions.md   (same rules, different path)
    Generic:      AGENTS.md                          (fallback)

### 5.3 — Extensions: the portfolio hook

This is where you spend your time if you're at Volaris. Each extension is two files:

```
extensions/
  <category>/
    <name>/
      <name>.md           ← the rule itself
      <name>.opt-in.md    ← multiple-choice prompt (omit to make mandatory)
```

**Key fact #1:** If you omit the `.opt-in.md`, the rule is **always enforced**.
**Key fact #2:** Rules are **blocking** at stage gates. Compliance verification runs before a stage can complete.
**Key fact #3:** AWS labels `security/baseline` as a *"directional reference"* — you're expected to build your own.

For a Constellation/Volaris-style portfolio, the leverage move is:
- One shared `aws-baseline/`
- Regime bundles: `soc2/`, `hipaa/`, `pci-dss/`, `gdpr/`, `pipeda-canada/`
- Per-BU overrides under `<bu-name>/`

Publish as internal Git submodule or packaged zip. Treat as first-class infrastructure.

### 5.4 — Quiz

**Q1.** A rule is *always enforced* (not opt-in) when:

- [[ ]] It's in the `extensions/` directory
- [[X]] It has no accompanying `.opt-in.md` file
- [[ ]] It has `required: true` in frontmatter
- [[ ]] It lives under `aws-aidlc-rules/`

**Q2.** The two extensions that ship with AWS's default ruleset are:

- [[X]] `security/baseline` and `testing/property-based`
- [[ ]] `security/soc2` and `compliance/hipaa`
- [[ ]] `audit/iso27001` and `testing/unit`
- [[ ]] There are no shipped extensions

**Q3.** The rules layer works across which tools?

- [[ ]] Only Kiro
- [[ ]] Only Kiro and Amazon Q
- [[X]] Kiro, Amazon Q, Claude Code, Cursor, Cline, Copilot, Antigravity, plus generic AGENTS.md
- [[ ]] Only tools AWS sells

## 6. What's Evolved Since July 2025

The methodology ships in waves. Here's the timeline.

### 6.1 — D3 evolution timeline

Hover each marker.

<div id="timeline-viz" style="width:100%;margin:1em auto;"></div>
<div id="timeline-detail" style="min-height:70px;padding:0.6em 1em;margin:0.5em 0;border-left:3px solid #e97;background:#fafafa;font:13px sans-serif;">
  Hover a marker.
</div>
<style>
.tl-axis { stroke: #666; stroke-width: 2; }
.tl-tick { stroke: #999; }
.tl-label { font: 11px sans-serif; fill: #444; }
.tl-marker { cursor: pointer; transition: r 0.2s; }
.tl-marker:hover { r: 12; }
.tl-marker-label { font: 10px sans-serif; fill: #222; pointer-events: none; }
.tl-original { fill: #4a90e2; stroke: #2558a0; }
.tl-new { fill: #e97; stroke: #b53; }
</style>
<script>
(function() {
  function draw() {
    if (typeof d3 === 'undefined') { setTimeout(draw, 200); return; }
    const el = document.getElementById('timeline-viz');
    if (!el) return;
    el.innerHTML = '';
    const W = 900, H = 240;
    const events = [
      {date:'2025-07-31', label:'Foundational blog', type:'original', detail:'<b>Original</b> — Raja SP publishes "AI-Driven Development Life Cycle: Reimagining Software Engineering" on AWS DevOps blog. Establishes two dimensions, three phases, Mob rituals, Bolts, Units of Work.'},
      {date:'2025-08-15', label:'DevSphere Bengaluru', type:'new', detail:'<b>New</b> — Swami Sivasubramanian launches AI-Native Builders Community at AWS DevSphere. Three pillars: builders / practices / organisations.'},
      {date:'2025-11-29', label:'Open-sourcing', type:'new', detail:'<b>New</b> — awslabs/aidlc-workflows repo ships (MIT-0). Introduces Extensions system, tool-agnostic installer, aidlc-docs/ artifact tree, Principle 10 ("No hard-wired workflows"), workflow scaffolds terminology. Authors: Matos, Jain, Jog, Raja SP.'},
      {date:'2025-12-04', label:'re:Invent DVT214', type:'new', detail:'<b>New</b> — Anupam Mishra + Raja SP present DVT214. Name the two anti-patterns (AI-Managed, AI-Assisted). Cite METR.org study (users felt +23% productive but measured -20%). Claim 10-15x gains at Wipro + Dhan. Announce Unicorn Gym co-build program.'},
      {date:'2026-03-10', label:'AI-DLC Handbook', type:'new', detail:'<b>New</b> — Bhuvana Subramani (AWS Hero) publishes "AI-DLC Handbook." Practitioner guide with patterns and governance framings.'},
      {date:'2026-04-19', label:'Today', type:'new', detail:'<b>Current state</b> — v0.1.7 on GitHub (~1.1k stars). Operations phase still a placeholder. Security baseline still "directional."'}
    ];
    const svg = d3.select(el).append('svg').attr('viewBox', `0 0 ${W} ${H}`).attr('width','100%');
    const pad = 60, yAxis = 150;
    const parse = d3.timeParse('%Y-%m-%d');
    const x = d3.scaleTime()
      .domain([parse('2025-07-01'), parse('2026-05-01')])
      .range([pad, W-pad]);
    svg.append('line').attr('class','tl-axis').attr('x1',pad).attr('y1',yAxis).attr('x2',W-pad).attr('y2',yAxis);
    // quarter ticks
    ['2025-07-01','2025-10-01','2026-01-01','2026-04-01'].forEach(d => {
      const xd = x(parse(d));
      svg.append('line').attr('class','tl-tick').attr('x1',xd).attr('y1',yAxis-4).attr('x2',xd).attr('y2',yAxis+4);
      svg.append('text').attr('class','tl-label').attr('x',xd).attr('y',yAxis+20).attr('text-anchor','middle').text(d.slice(0,7));
    });
    events.forEach((e,i) => {
      const xd = x(parse(e.date));
      const yd = (i % 2 === 0) ? yAxis - 50 : yAxis - 90;
      svg.append('line').attr('stroke','#ccc').attr('x1',xd).attr('y1',yAxis).attr('x2',xd).attr('y2',yd+8);
      svg.append('circle').attr('class', 'tl-marker ' + (e.type==='original'?'tl-original':'tl-new'))
        .attr('cx',xd).attr('cy',yd).attr('r',8)
        .on('mouseover', () => { document.getElementById('timeline-detail').innerHTML = e.detail; })
        .on('click', () => { document.getElementById('timeline-detail').innerHTML = e.detail; });
      svg.append('text').attr('class','tl-marker-label')
        .attr('x',xd).attr('y',yd-14).attr('text-anchor','middle').text(e.label);
    });
    // legend
    svg.append('circle').attr('class','tl-original').attr('cx',pad).attr('cy',25).attr('r',6);
    svg.append('text').attr('class','tl-label').attr('x',pad+12).attr('y',29).text('Original (July 2025)');
    svg.append('circle').attr('class','tl-new').attr('cx',pad+170).attr('cy',25).attr('r',6);
    svg.append('text').attr('class','tl-label').attr('x',pad+182).attr('y',29).text('New since open-sourcing');
  }
  draw();
})();
</script>

                            --{{0}}--
Blue is what was in the original July 2025 paper. Orange is everything new. The open-sourcing on November 29, 2025 is the watershed — that's when the methodology became a shipping artifact, not just a blog post.

### 6.2 — The case-study caveat

DVT214 claims 10–15× productivity gains at Wipro ("3 months in 20 hours") and Dhan ("48 hours to production"). These are **speaker-claimed, not corroborated** by published case studies. Meanwhile the [METR.org study](https://metr.org/) cited in the same talk showed AI users *felt* 23% more productive but were measured 20% *slower*.

Flag this distinction. When AWS quotes you the gains, ask for the methodology.

### 6.3 — Quiz

**Q1.** What shipped on November 29, 2025?

- [[ ]] Kiro IDE
- [[X]] The awslabs/aidlc-workflows repo (adaptive workflows open-sourcing)
- [[ ]] Amazon Q Developer
- [[ ]] The AI-Native Builders Community

**Q2.** Who presented DVT214 at re:Invent 2025?

- [[ ]] Werner Vogels + Deepak Singh
- [[X]] Anupam Mishra + Raja SP
- [[ ]] Swami Sivasubramanian + Matt Garman
- [[ ]] Clare Liguori + Raja SP

**Q3.** The METR.org productivity finding, as cited in DVT214, was:

- [[ ]] AI users were 10x faster
- [[ ]] AI users were 2x faster
- [[X]] AI users felt 23% faster but were measured 20% slower
- [[ ]] No measurable difference

                            --{{0}}--
This is a useful number to have in your pocket. It's in AWS's own deck.

## 7. AI-DLC vs Kiro SDD

These overlap. They aren't identical. The difference matters for procurement.

### 7.1 — Side by side

| Dimension | Kiro SDD (vanilla) | AI-DLC |
|---|---|---|
| **Scope** | Tool feature: 3 files (requirements / design / tasks) | Formal methodology + ruleset |
| **Who initiates** | Human prompts AI | AI initiates and drives |
| **Rituals** | None | Mob Elaboration / Mob Construction |
| **Cycle model** | Task list | Bolts + Units of Work |
| **Domain modelling** | Up to prompt | DDD by default |
| **Brownfield** | Ad hoc | Semantic-context build stage |
| **Audit/compliance** | None inherent | `audit.md` + blocking Extensions |
| **Host tooling** | Kiro IDE only | Any agent that reads Markdown rules |

### 7.2 — The practical collapse

Kiro has two modes: *Spec Mode* and *Vibe Mode*. You might assume AI-DLC runs in Kiro's Spec Mode. It doesn't — it runs in **Vibe Mode**, with the AI-DLC steering files acting as the plan-driver. This is spelled out in [`WORKING-WITH-AIDLC.md`](https://github.com/awslabs/aidlc-workflows/blob/main/docs/WORKING-WITH-AIDLC.md).

[Dirk Michel (March 2026)](https://medium.com/@micheldirk/on-kiro-and-the-ai-driven-development-lifecycle-3459c2c19751) offers the cleanest framing: Kiro is the **agentic engine**, AI-DLC is the **operating model**.

### 7.3 — When to use which

- **Vanilla Kiro SDD** → Throwaway POCs, personal tools, one-off scripts. Low ceremony, low audit cost.
- **AI-DLC** → Portfolio consistency, regulated domains, audit trail, cross-team reproducibility, brownfield modernization.
- **Both** → Use AI-DLC rules *inside* Kiro Vibe Mode for the best ergonomics when you're on AWS-native tooling.

### 7.4 — Quiz

**Q1.** Which statement is **true**?

- [[ ]] AI-DLC requires Kiro
- [[ ]] Kiro requires AI-DLC
- [[X]] AI-DLC runs in Kiro's Vibe Mode, not Spec Mode
- [[ ]] They cannot be combined

**Q2.** For a regulated multi-BU portfolio, the right choice is:

- [[ ]] Vanilla Kiro SDD — faster to adopt
- [[X]] AI-DLC — provides audit artifact + Extensions + tool-agnostic ruleset
- [[ ]] Neither — they don't solve portfolio problems
- [[ ]] Both are equivalent

## 8. Security-Focused TAM Questions (Synthesis)

The payoff. If you can ask these three questions, you'll sound like you've been tracking AI-DLC for six months.

### 8.1 — Question 1: Extension bundles for heterogeneous compliance

> "The `security/baseline` extension is explicitly labeled a 'directional reference.' For a Constellation/Volaris-style portfolio with 30+ BUs under heterogeneous regimes — SOC 2, HIPAA, PCI-DSS, GDPR, provincial Canadian privacy, CMMC in a few cases — what's AWS's recommended pattern for publishing **multiple org-level Extension bundles**, versioning them, and proving at audit time which bundle was enforced on a given bolt? Is there an AWS Organizations or Control Tower hook, or does this live purely in the `audit.md` artifact?"

                            --{{0}}--
Why this question lands: You're signaling three things at once. First, that you've read the repo and know the security extension is directional. Second, that you understand portfolio-scale deployment. Third, that you care about audit traceability — which is the exact gap AI-DLC is meant to fill.

**What you're probing:** Whether AWS has a governance story beyond "build your own." The honest answer today is that Extension catalogs live in your own Git; AWS does not ship an Organizations-level enforcement mechanism. That's either a gap or an opportunity.

### 8.2 — Question 2: Data-boundary + IP-segregation across BUs

> "How does AI-DLC interact with data-boundary and IP-segregation requirements when the same engineer rotates across BUs? Specifically: (a) the `audit.md` logs raw user input — what's the recommended pattern for preventing cross-tenant prompt leakage into another BU's repo? (b) when using Amazon Q Developer Pro with Q Business or Bedrock knowledge bases, how do we prove the semantic-context-building stage hasn't pulled context from the wrong codebase? (c) what's the supported path for air-gapped or region-pinned — e.g., Canadian data residency — deployments?"

                            --{{0}}--
Why this question lands: It exposes whether AWS has thought through the multi-tenant case. Most of the methodology assumes one repo, one team, one compliance regime. Your reality is dozens of each.

**What you're probing:** (a) prompt hygiene, (b) retrieval boundary enforcement, (c) sovereign-cloud / Canada-region deployment. All three matter for a portfolio.

### 8.3 — Question 3: Operations roadmap + productivity claim verifiability

> "Operations phase is a documented placeholder in v0.1.7. What's AWS's roadmap for the Operations stage, and in the interim, how do customers in regulated verticals handle the change-advisory-board / deploy-approval gap? Relatedly: the 10–15× productivity claims in DVT214 — Wipro and Dhan — is there a published, independently verifiable case study we can reference for internal business-case approval? And is **Unicorn Gym** available under standard Enterprise Support, or does it require a separate ProServe SOW?"

                            --{{0}}--
Why this question lands: Three respectful challenges in one. Operations phase is a placeholder. The productivity numbers are speaker-claimed. Unicorn Gym is a branded program whose commercial model is unclear. Asking all three signals you've read carefully and you're preparing a business case, not just playing at enthusiasm.

### 8.4 — Your turn: practice

Take a moment. Close this course. Walk away from your screen. Come back and try to say each question aloud without reading. The goal is fluency, not memorization.

                            --{{0}}--
Say them aloud. The goal is fluency, not memorization.

## 9. Post-test

Same format as the pretest. Should feel easier now.

### 9.1 — What replaces the sprint in AI-DLC?

- [[ ]] Iteration
- [[X]] Bolt
- [[ ]] Cycle
- [[ ]] Burst

### 9.2 — Which phase is a placeholder in v0.1.7?

- [[ ]] Inception
- [[ ]] Construction
- [[X]] Operations

### 9.3 — The repo is primarily written in:

- [[ ]] Python
- [[X]] Markdown
- [[ ]] YAML

### 9.4 — What's the activation phrase?

    [[ Using AI-DLC ]]

### 9.5 — One Extension makes a rule always-enforced by:

- [[X]] Omitting the `.opt-in.md` file
- [[ ]] Setting `required: true`
- [[ ]] Naming it `mandatory_*.md`
- [[ ]] Placing it in a reserved directory

### 9.6 — Kiro + AI-DLC: the right mental model is:

- [[ ]] Kiro *is* AI-DLC
- [[X]] Kiro is the agentic engine; AI-DLC is the operating model
- [[ ]] AI-DLC replaced Kiro
- [[ ]] They're competing products

## 10. Resources

**Primary sources:**

- [AWS DevOps blog: original AI-DLC post (Jul 31 2025)](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/)
- [AWS DevOps blog: open-sourcing adaptive workflows (Nov 29 2025)](https://aws.amazon.com/blogs/devops/open-sourcing-adaptive-workflows-for-ai-driven-development-life-cycle-ai-dlc/)
- [AWS DevOps blog: Building with AI-DLC using Amazon Q Developer](https://aws.amazon.com/blogs/devops/building-with-ai-dlc-using-amazon-q-developer/)
- [github.com/awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows)
- [core-workflow.md (the orchestrator rule)](https://github.com/awslabs/aidlc-workflows/blob/main/aidlc-rules/aws-aidlc-rules/core-workflow.md)
- [WORKING-WITH-AIDLC.md](https://github.com/awslabs/aidlc-workflows/blob/main/docs/WORKING-WITH-AIDLC.md)
- [re:Invent 2025 DVT214 recording](https://www.youtube.com/watch?v=1HNUH6j5t4A)

**Secondary:**

- [DeepWiki index for the repo](https://deepwiki.com/awslabs/aidlc-workflows)
- [ELEKS walkthrough](https://eleks.com/blog/aws-ai-dlc-explained/)
- [Dirk Michel — Kiro + AI-DLC (Mar 2026)](https://medium.com/@micheldirk/on-kiro-and-the-ai-driven-development-lifecycle-3459c2c19751)
- [Bhuvana Subramani — Why AI-DLC Exists (dev.to)](https://dev.to/aws-heroes/why-ai-dlc-exists-reimagining-software-development-in-an-ai-first-world-4f20)
- [dev.to DVT214 transcript/notes (Kazuya)](https://dev.to/kazuya_dev/aws-reinvent-2025-introducing-ai-driven-development-lifecycle-ai-dlc-dvt214-32b)

**Skeptical reads (worth having in your back pocket):**

- [Peter Tilsen — "A critical, yet hopeful view"](https://medium.com/data-science-collective/the-ai-driven-development-lifecycle-ai-dlc-a-critical-yet-hopeful-view-edc966173f2f)
- [Martin Fowler — "Exploring Gen AI: SDD Tools"](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)
- [Hacker News: "AI-DLC Solves the Wrong Bottleneck"](https://news.ycombinator.com/item?id=46980975)
- [StackHawk — AppSec perspective](https://www.stackhawk.com/blog/what-is-the-ai-dlc/)

## 11. Closing

**You came in knowing the July 2025 paper. You now know:**

- The vocabulary: Bolts, Mob Elaboration, Units of Work, Extensions, workflow scaffolds, `audit.md`, Principle 10, Unicorn Gym.
- The mental model: where AI-DLC sits relative to Copilot, Devin, and Kiro SDD.
- The phases and gates: Inception, Construction, Operations-as-placeholder.
- The rules architecture: two-tier loader, tool-agnostic paths, Extensions as your customization surface.
- What's new since open-sourcing: the repo, the Extensions system, DVT214 framings, the AI-Native Builders Community, Unicorn Gym.
- The three questions that signal you've tracked this.

**Walk in. Be helpful. Ask the questions. Then listen for what AWS wishes were true but isn't quite yet.**

                            --{{0}}--
That's it. Walk in. Be helpful. Ask the three questions. Then listen for what AWS wishes were true but isn't quite yet.

Good luck.
