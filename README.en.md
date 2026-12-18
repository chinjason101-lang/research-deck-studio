# Research Deck Studio (研讲工坊)

[简体中文](README.md) | **English**

> **Current Release: v0.3 Preview (`v0.3.0-preview.1`)** · License: [MIT](LICENSE) · Format: Lightweight Standard Agent Skill

**Research Deck Studio** is a free, open-source Agent Skill designed to help researchers and presenters collaborate with AI on high-quality scientific and technical presentations—from restructuring the narrative and vetting figures/claims to co-creating real slides module by module.

Born from real research presentation practice, the project aims to freely share practical, field-tested collaboration habits rather than pursue commercialization, hype, or inflated version numbers.

**Quick Links**: [Host Capabilities & Language](#host-capabilities--language-scope) · [Installation](#installation) · [Install Self-Check](#installation-integrity--troubleshooting) · [Example Prompts](#explicit-invocation-in-codex) · [Feedback](#feedback--contributing)

---

## Why Use Research Deck Studio?

Many underwhelming research talks do not struggle because the slide template looks plain—often the underlying issues are:

- Slides mirror the paper's writing order, leaving the audience wondering why the work matters until halfway through;
- Dense multi-panel figures, missing controls, or overstated titles prevent the audience from forming their own judgment from the visuals;
- For evidence-heavy talks that require checking experimental conditions, splitting multi-panel figures, and calibrating claims carefully, one-shot full-deck generation often does not align with a presenter's scientific judgment on the first pass and can require substantial slide-by-slide rework afterward.

We believe **real scientific work deserves presentation worthy of its value**, and **a lightweight engineering structure does not conflict with deep domain methodology**. Without adding custom scripts, extra runtime dependencies, or heavy frameworks, Research Deck Studio organizes practical standards for scientific storytelling, visual reasoning, evidence verification, and modular co-creation into a structured skill designed to help you present until **you can explain it clearly and your audience can judge it fairly**.

---

## Who & What Is It For?

Its methodology comes from hands-on research presentation practice, with primary focus on:

- **STEM research presentations**
- **Single-paper deep dives and literature reviews**
- **Lab group meetings and progress updates**
- **Research proposal and experimental design discussions**
- **Academic conferences, thesis defenses, and technical talks**

**There is no restriction on discipline or profession.** Presenters in the humanities, social sciences, interdisciplinary fields, and any evidence-driven professional setting are warmly welcome to try, adapt, and help improve it. To be completely transparent: the current methodology and examples stem primarily from STEM research practice, and real-world effectiveness in other disciplines has not yet been systematically validated.

---

## Four Core Capabilities

1. **Scientific Narrative Restructuring**  
   Moves beyond the abstract and paper section order to organize the story around how the audience understands problems and evaluates evidence. Looks beyond the abstract for decisive controls, broken trade-offs, and key bottlenecks, and trims intentionally for time limits.
2. **Scientific Visual Argumentation**  
   Starts from *"What should the audience see in this figure?"* before choosing titles, layouts, crops, and callouts. **Prioritizes authentic, reliable research figures**; custom scientific diagrams are created only when they genuinely clarify structure, comparison, or mechanism—never for decorative flair alone.
3. **Scientific Evidence & Claim Vetting**  
   Traces strong claims, headline numbers, and causal arrows back to original figures, captions, methods, and conditions. Checks controls, denominators, units, replicates, and uncertainty; clearly separates direct observations, author interpretations, reasoned presenter inferences, and untested hypotheses—protecting rigor without underselling real contributions.
4. **Modular Human-AI Co-Creation**  
   Works in meaningful argumentative modules rather than generating an entire deck in one uncontrolled pass. Discusses key direction before building when choices are open, and iterates on real representative slides once direction is agreed. **AI acts proactively on checking, proposing, drafting, and visual review, while the human retains control over direction, critical trade-offs, and final adoption.** Never substitutes outlines, build checklists, or generation code for an agreed slide deliverable, and never forces a specific slide tool.

---

## How Research Deck Studio Differs from One-Click Generation Workflows

Both approaches serve different presentation needs and make deliberate trade-offs:

| Aspect | One-Click Generation Workflows | Research Deck Studio |
|---|---|---|
| Design goal | Prioritize speed, rapid drafting, and quick template styling with minimal upfront setup | Help presenters clarify research value, structure scientific arguments, vet figures, and refine slides under human control |
| Best-fit scenarios | Time-constrained general decks, quick early drafts, or simpler narrative structures | Evidence-heavy paper dives, lab progress updates, proposal discussions, and academic defenses |
| Collaboration trade-off | Produces a full draft in a single pass; fast to start, harder to steer mid-way on fine scientific details | Advances module by module with real representative slides; takes more upfront alignment in exchange for tighter control |
| Figures & visuals | Emphasize uniform layouts, visual polish, and rapid graphic assembly | Prioritize authentic source figures, purposeful multi-panel splitting, editable callouts, and understanding-driven diagrams |
| Evidence checking | Typically focus on summarizing and organizing user-provided text | Actively prompt tracing sources, controls, and denominators, separating observations, interpretations, inferences, and hypotheses |
| Tool relationship | Usually bundled inside a specific online builder or dedicated generator | **Tool-agnostic**—works with the presentation tools available in your host environment and prioritizes protecting manual edits |

---

## What Is an Agent Skill?

If you are a researcher new to CLI tools or Agent Skills, think of a skill as **a specialized field manual placed inside your AI assistant's toolbox**:

- It is not standalone software and requires no complex runtime environment—just a lightweight folder containing Markdown instructions and its license (`SKILL.md`, three reference guides, and `LICENSE`).
- It uses **progressive disclosure and on-demand reading**: the host typically lists available skills for discovery first (whether full descriptions are included in the initial listing varies by host and version), loads the core instructions (`SKILL.md`) when selected or explicitly invoked, and consults individual reference guides only when specific challenges arise (such as splitting a multi-panel figure, checking denominators, or reconciling manual edits), helping reduce unnecessary context overhead.
- This repository consists purely of plain-text Markdown files—**no executable scripts and no external runtime dependencies**.

## Host Capabilities & Language Scope

- **Not a standalone slide-generation engine**: Research Deck Studio is an Agent Skill providing methodology for scientific storytelling, visual argumentation, figure/claim vetting, and modular co-creation. Actual slide creation, editing, rendering, and export depend on your AI host, model, available tools, and permissions. Having zero extra runtime dependencies **does not mean every general chat client automatically gains PPT creation capabilities**.
- **Authoring language vs. collaboration language**: The core skill (`SKILL.md`) and all three reference guides are currently **written in Chinese**. You can collaborate in your preferred presentation language (such as Chinese or English), though real-world effectiveness in English or other non-Chinese presentation workflows has not yet been systematically verified.

---

## Repository Layout

```text
research-deck-studio/                  # Repository root
├── README.md                          # Chinese README (default)
├── README.en.md                       # English README
├── AGENTS.md                          # Recognition & installation guide for AI Agents
├── LICENSE                            # MIT License
├── CONTRIBUTING.md                    # Contribution guide
├── CHANGELOG.md                       # Changelog
└── research-deck-studio/              # Installable Skill folder (contains SKILL.md)
    ├── SKILL.md                       # Core entry instructions
    ├── LICENSE                        # MIT License bundled with the installable skill
    └── references/                    # On-demand methodology references
        ├── narrative-and-visual-craft.md   # Narrative & visual argumentation
        ├── evidence-and-claims.md          # Evidence & claim calibration
        └── delivery-and-revision.md        # Delivery, manual-edit safety & revision
```

> **Important note**: When installing or copying, place only the **inner** `research-deck-studio/` directory (keeping `SKILL.md`, `references/`, and `LICENSE` intact) into your skills folder—not the outer repository root.

---

## Installation

The guide below puts **AI-assisted installation first** for researchers who prefer not to deal with CLI paths, followed by **manual installation as a fallback**, while clearly separating official documentation paths, locally verified paths, and unverified areas.

### Option 1 (Recommended): Ask Your AI Agent to Install It

Instead of manually learning CLI commands, `CODEX_HOME`, or directory structures, hand this repository URL to your AI Agent and ask it to read [AGENTS.md](AGENTS.md) first, check what your client actually supports, and install or guide you accordingly.

**Copy-paste prompt example:**

```text
Please help me install Research Deck Studio from this GitHub repository: https://github.com/chinjason101-lang/research-deck-studio . Read the repository's AGENTS.md first, check whether your current AI client supports Agent Skills, and install and verify it using the supported method. If this environment cannot install it directly, please tell me why and give me the simplest alternative.
```

> **Important caveat**: Whether an Agent can complete installation automatically depends on your client's repository access, local file permissions, and Agent Skill support. We **do not promise** that any AI client can install the skill from a project name alone, nor can we guarantee that every Agent will automatically discover and read `AGENTS.md`. Also note that if an Agent runs in a remote workspace or container, **installing successfully there does not mean the skill is installed in your local client**.

### Option 2 (Fallback): Manual Installation in Codex-Supported Directories

If your client cannot install the skill for you, or you prefer manual setup, click `Code` → `Download ZIP` on GitHub, extract the archive, copy the **inner** `research-deck-studio/` directory (`SKILL.md`, `references/`, and `LICENSE`) into **one** appropriate Codex-supported path below, and restart or refresh Codex:

> **Choosing a scope & avoiding duplicates**:
> - **Pick one scope per visible host environment**: If you only need the skill in one project, use **project scope** and open Codex from that project root. If you want it across multiple projects, choose one appropriate **user-scope** path. Installing separately in independent projects is fine, but keep only **one** copy of `research-deck-studio` within the same host's visible scope—having both a project-scope and user-scope copy with the same skill name can silently prevent the skill body from loading.
> - **Conflicts follow `SKILL.md`'s `name`, not just folder names**: Check for existing or older copies first and do not overwrite or merge without verifying. Keep old backups **outside** scanned skill directories—renaming a backup folder (for example, adding `-old`) may not eliminate a name conflict because the host still reads `name: research-deck-studio` inside `SKILL.md` (other skills with a different `name` do not automatically conflict).

1. **`.agents/skills` (Current Official Codex Recommended Paths)**
   - **Project scope**: `<project-root>/.agents/skills/research-deck-studio` (verified locally in an isolated environment for discovery and single-copy explicit loading; when using project scope, open Codex from the corresponding project root, as launching from a plain subdirectory may not discover the project-level skill in some local setups);
   - **User scope**: `~/.agents/skills/research-deck-studio` (documented official Codex path; not yet independently confirmed locally).
2. **`$CODEX_HOME/skills` (Locally Verified Compatible User-Scope Path)**
   - **macOS / Linux**: `~/.codex/skills/research-deck-studio` (or `$CODEX_HOME/skills/research-deck-studio` if `CODEX_HOME` is customized);
   - **Windows**: `%USERPROFILE%\.codex\skills\research-deck-studio` (or `%CODEX_HOME%\skills\research-deck-studio` if `CODEX_HOME` is customized);
   - **Basis**: Verified locally for discovery and single-copy explicit loading; well suited when you want to reuse the skill across multiple projects.
3. **Codex Built-In `$skill-installer` (Officially Supported — Not Yet End-to-End Tested)**
   - Codex users can also try installing by subdirectory via the built-in installer:
     ```text
     $skill-installer https://github.com/chinjason101-lang/research-deck-studio/tree/main/research-deck-studio
     ```
   - This is an officially supported Codex mechanism, not yet end-to-end tested against this public repository.

### Installation Integrity & Troubleshooting

If the skill does not appear or behaves as if it were not loaded, walk through this quick checklist first—**avoid copying the skill repeatedly into multiple directories** (duplicate copies can cause silent loading failures):

1. **Inner folder only**: Confirm you copied the inner `research-deck-studio/` directory, not the outer repository root.
2. **All 5 files intact**: Confirm `SKILL.md`, `LICENSE`, and all three files under `references/` are present.
3. **No duplicate `name` in visible scope**: Check user scope, project scope, and any backups left inside scanned skill directories so only one copy with `name: research-deck-studio` is visible; move backups outside scanned directories.
4. **Project root**: For project-scope installation, confirm you opened Codex from that project's root directory.
5. **Restart or refresh**: Restart Codex or refresh your session after copying or cleaning up files.
6. **Single enabled entry**: Where your host allows checking installed skills (e.g., `/skills` or typing `$` in Codex CLI), confirm there is **exactly one** enabled `research-deck-studio` entry (if your host cannot inspect discovery status, you can confirm file integrity only while discovery/loading remains unconfirmed).

> **Important**: Seeing the skill listed as "enabled" **does not guarantee** that the full instructions and all three reference guides loaded properly (for example, missing reference files or duplicate copies that silently skip body loading can still appear as enabled entries). If issues persist after checking the items above, please share a report via [Feedback & Contributing](#feedback--contributing).

### Other Agent Host Platforms (Not Yet Verified)

While this skill follows the open Agent Skills directory and `SKILL.md` structure, **only local Codex validation has been performed so far (structure, discovery, single-copy explicit loading, and a lightweight CLI explicit invocation check)**. We **do not claim** verified out-of-the-box compatibility across all ChatGPT clients or other agent host platforms. If you test it in another host, please share your findings in Issues or Discussions.

---

## Explicit Invocation in Codex

In a new Codex session after installation, invoke the skill explicitly using `$research-deck-studio` followed by your presentation request.

> Note: The public candidate (`research-deck-studio`) has been verified locally in an isolated environment for single-copy discovery and full `SKILL.md` request loading, as well as a single-turn, privacy-safe lightweight scientific Codex CLI online explicit invocation behavioral check (which did not trigger additional reads of `references/*.md`). Desktop skill-picker selection and automatic natural-language triggering have not been independently tested—explicit `$research-deck-studio` invocation is recommended for now.

### Example Prompts (Illustrative Only)

These examples show how to phrase natural requests; they do not imply pre-built sample decks or validated benchmark outputs:

**1. Single-Paper Reading Group Presentation**
```text
$research-deck-studio I'm presenting this paper (PDF attached) at next week's 15-minute lab seminar for graduate students in our group. Don't build the whole deck yet—help me identify the core scientific question, decisive controls, and narrative arc, and propose how to lay out the first representative slide.
```

**2. Lab Group Progress Update**
```text
$research-deck-studio Help me prepare a 10-minute progress update using my recent experiment summary and last month's slide deck. First clarify what changed relative to the previous baseline, where the bottleneck is, and which points are measured results versus next-step hypotheses. Once we align, let's build module by module.
```

**3. Research Proposal Discussion**
```text
$research-deck-studio I'm discussing our next-stage experimental plan with my advisor and collaborators (draft notes and two preliminary plots attached). Help me align the variables to change, factors to control, candidate mechanisms, and expected readouts—making sure hypotheses are clearly separated from existing data.
```

**4. Targeted Revision of an Existing Deck**
```text
$research-deck-studio This is my manually edited PPTX. I only want to improve the multi-panel figure layout and captions on slides 5 and 6 without altering other slides or my slide master. Please review the reading order and labeling on those two slides first and suggest a focused revision plan.
```

---

## How Modular Human-AI Co-Creation Works

A smooth workflow with Research Deck Studio looks like this:

1. **Share context and real materials**: State your audience, time budget, goal, and delivery format, and provide the paper, clean figures, data tables, or existing slides.
2. **Align on the arc, then test with a representative slide**: Discuss open framing choices briefly first. Once direction is settled and you authorize slide creation, the AI can draft a reversible representative slide so you evaluate reading order and visual rhythm on a real page.
3. **Iterate module by module with clear boundaries**: The AI advances by substantive argumentative modules and pauses after each module with real rendered/openable slides for your feedback—never running ahead to build an entire deck without permission.
   - Saying *"The outline looks good"* approves the narrative only; *"You decide the layout"* grants layout discretion only—neither implies permission to generate the whole deck uninterrupted.
   - If you do want continuous drafting across several sections (e.g., *"Go ahead and draft the three methods slides together before showing me"*), simply state that scope explicitly.
4. **Protect manual edits and wrap up on your terms**: When you edit slides yourself, subsequent updates work on copies and preserve your adjustments. Near completion, the AI can proactively suggest speaking notes, transitions, or Q&A rehearsal aligned to the final slide order—always letting you decide whether to use them.

---

## v0.3 Preview Status & Verification Boundaries

We are releasing this first public version as **v0.3 Preview** (rather than v1.0) so researchers can try the methodology in real work and help shape future iterations based on honest feedback.

### Verified So Far (Distinguished by Test Artifact)

- **Internal release candidate (`research-deck-studio-v03`)**:
  - v0.3 candidate design and finalization review;
  - Local user-directory installation and structural validation;
  - Local Codex App Server discovery;
  - Explicit Codex CLI loading and basic behavioral check;
  - On-demand reading of a relevant reference file in a lightweight scientific scenario.
- **Public candidate (`research-deck-studio`)**:
  - Core instructions aligned with the finalized internal candidate, with normalized public naming, version metadata, dual bundled license, and published paper citations for reference cases;
  - Official `quick_validate.py` structural validation;
  - Isolated local ZIP-extract install, Codex App Server discovery, and single-copy explicit-loading request checks across user scope (`$CODEX_HOME/skills/research-deck-studio`), project scope (`.agents/skills/research-deck-studio`), and duplicate-conflict/recovery controls;
  - A single-turn, privacy-safe lightweight scientific Codex CLI online explicit invocation check (confirming instruction adherence, calibrated claim boundaries, and discussion-only scope; this single turn did not trigger extra `references/*.md` reads and is not a full slide-deck quality validation).

> **Boundary note**: The online explicit invocation check on the public candidate only covers basic behavior in a single-turn lightweight Q&A (without triggering on-demand reference reads) and does not substitute for multi-turn research presentation trials, full reference-reading coverage, or real slide-deck quality validation.

### Not Yet Verified

- Independent online verification of on-demand reading across all three `references/*.md` files under the renamed public package;
- End-to-end trials of v0.3 on complete, real-world research presentation tasks;
- Overall visual quality and collaboration efficiency in real long-horizon sessions;
- Full integration with presentation creation tools and fidelity of complex objects (editable charts, equations, animations, speaker notes, etc.);
- Independent testing of desktop skill-picker selection and automatic natural-language triggering;
- End-to-end `$skill-installer` installation from this public GitHub repository;
- Real-world compatibility on other Agent host platforms, as well as thorough testing in non-Chinese presentation languages and non-STEM disciplines.

---

## Feedback & Contributing

We welcome feedback, methodology discussions, interdisciplinary use cases, and improvements through GitHub (exact available tabs depend on current repository settings):

- **Issues**: Bug reports, installation friction, documentation gaps, or concrete suggestions. To help diagnose issues cleanly, please include your **host and version, installation scope (user/project), the step where the issue occurred, a sanitized minimal reproduction, and expected vs. actual behavior**.
- **Discussions**: Real-world experiences, scientific presentation craft, and cross-disciplinary exploration.
- **Pull Requests**: Direct improvements to skill instructions or documentation—please see [CONTRIBUTING.md](CONTRIBUTING.md).

This project is released under the standard [MIT License](LICENSE) with no CLA or DCO requirement. When reporting issues or participating, **full logs, prompt screenshots, and original slide decks are not requested**—and please **never upload unpublished manuscripts, private research materials or data, personal sensitive information, or unlicensed third-party materials**.
