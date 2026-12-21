<!-- markdownlint-disable MD033 MD041 -->
<div align="center">
  <h1>Contributing to Tech Archive</h1>
  <p><strong>A community-driven library for learning computer science and software engineering.</strong></p>
  <p>Thank you for helping make Tech Archive a useful, reliable, and welcoming technical knowledge base for students, developers, educators, and practitioners.</p>
</div>

<hr>
<!-- markdownlint-enable MD033 -->

Tech Archive welcomes original study notes, coding solutions, curated resources, diagrams, cheat sheets, documentation fixes, and automation improvements.

**Quick Links:** [Repository README](../README.md) | [Issue Template](https://github.com/ananya-in-tech/tech-archive/issues/new/choose) | [Contribution Board](https://github.com/users/ananya-in-tech/projects/4/views/1) | [GitHub Discussions](https://github.com/ananya-in-tech/tech-archive/discussions) | [Discord Community](https://discord.gg/k34jbtruWB)

---

## What Makes a Good Contribution

- **Useful:** Helps a learner understand a concept or take a clear next step.
- **Intuition first:** Explains *why* a concept or solution works before jumping into code.
- **Credible:** Cites authoritative sources or notes the author's context and experience.
- **Clear and well-scoped:** Includes concise descriptions, prerequisites, complexity analysis (where relevant), and readable comments in code.
- **Maintained:** Marks time-sensitive resources and guides with a version, publication date, or last-checked date (`YYYY-MM`).
- **Accessible:** Uses plain-text headings (no emoji clutter), semantic heading hierarchy, explicit language tags on code blocks, and descriptive alt text on visuals (see [ACCESSIBILITY.md](ACCESSIBILITY.md)).
- **Responsible:** Never includes copyrighted books, paid course material, private data, secrets, credentials, or malicious payloads.

---

## Where Content Goes

Tech Archive runs across two complementary spaces:

1. **The Learning Library (Repository):** Structured topic notes, cheat sheets, code examples, curated references, and roadmaps.
2. **The Community Forum (Discussions & Discord):** Long-form Q&A, problem study threads (LeetCode, Codeforces, AtCoder Arenas), contest strategy chats, and live debugging.

Use the canonical directory for each subject. If a resource applies to more than one domain, link to the canonical copy rather than duplicating it.

| Contribution Domain | Directory |
| --- | --- |
| Mathematics, discrete math, probability, and learning fundamentals | `01-foundations/` |
| Programming languages, paradigms, and fundamentals | `02-programming/` |
| DSA and core CS subjects (OS, CN, DBMS, OOP, COA, Compiler Design, TOC) | `03-computer-science/` |
| Web, mobile, desktop, game, and API development | `04-software-development/` |
| AI, ML, data science, cybersecurity, blockchain, and cloud | `05-emerging-technologies/` |
| System design, architecture, testing, and DevOps | `06-engineering-practices/` |
| Coding and technical interview preparation | `07-interview-preparation/` |
| Resumes, internships, job search, and outreach | `08-career-resources/` |
| Project ideas, case studies, and practical exercises | `09-projects-and-practice/` |
| Open-source guides, maintainer practices, and fellowship handbooks | `10-open-source/` |
| Curated learning sequences and career roadmaps | `11-learning-roadmaps/` |

Keep repository-wide infrastructure (`branding/`, `scripts/`, and `.github/`) at the root. Do not commit unstructured study files to the root directory.

---

## Directory & Naming Standards (Option B)

Multi-topic subjects use **flat topic files** paired with optional parallel companion directories. This keeps every topic one click away on GitHub, keeps search results clear, and avoids empty-folder clutter.

```text
<pillar-or-subject>/
├── assets/                  # Optional — diagrams/SVGs grouped by topic slug
│   └── <nn>-<topic-slug>/
│       └── diagram-name.svg
├── cheatsheets/             # Optional — one-page revision sheets (flat .md files)
│   └── <nn>-<topic-slug>.md
├── examples/                # Optional — standalone runnable code demos
│   └── <nn>-<topic-slug>/
│       └── demo-name.<ext>
├── solutions/               # Optional (DSA) — platform-wise OJ problem submissions
│   ├── atcoder/
│   ├── codeforces/
│   └── leetcode/
├── 01-<topic-slug>.md       # Complete study notes for topic 01 (single source of truth)
├── 02-<topic-slug>.md       # Complete study notes for topic 02
├── README.md                # Section overview and clickable topic index
└── ROADMAP.md               # Learning sequence and shared cross-topic references
```

When a subject collects broader external curation, optional folders such as `courses/`, `books/`, `research-papers/`, `practice/`, `interview-questions/`, and `references/` may also be used.

### Naming & Structure Rules

- **Lowercase kebab-case everywhere:** Name all files and directories in lowercase kebab-case.
- **Numeric prefixes:** Prefix ordered sibling categories and topics with two digits (`01-`, `02-`). For ordered directories expected to reach 100 or more entries, use three digits (`001-`, `002-`) from the start.
- **Identical slugs across companion paths:** Every companion file or directory must reuse the exact numeric prefix and slug of its topic note:
  - Notes: `13-linked-lists.md`
  - Cheat sheet: `cheatsheets/13-linked-lists.md`
  - Code examples: `examples/13-linked-lists/`
  - Diagrams: `assets/13-linked-lists/`
- **One complete file per topic:** Do not split notes into `part-1.md`, `notes-2.md`, or `summary.md`. Expand deeper subtopics inside the existing `<nn>-<topic-slug>.md` file using `##` headings and a clickable table of contents.
- **Create files lazily:** Never commit empty placeholder `.md` files or empty folders. Create `assets/`, `cheatsheets/`, `examples/`, `solutions/`, or other optional directories only when real content is ready.
- **No dead links:** Only link to `Cheatsheet`, `Examples`, `Previous`, or `Next` once the target file actually exists in the repository.

### Concept Examples vs. Problem Solutions

- **`examples/<nn>-<topic-slug>/`** stores short, self-contained demonstrations of a concept or data structure (for example, a clean dynamic array or singly linked list implementation).
- **`solutions/<platform>/<language>/`** stores competitive programming and interview problem submissions (LeetCode, Codeforces, AtCoder, and others). Keep online-judge submissions out of topic note files.

---

## Ways You Can Contribute

Select the matching [Issue Template](https://github.com/ananya-in-tech/tech-archive/issues/new/choose) (blank issues are disabled to keep triage organized):

| Contribution Type | Where to Start | Notes |
| --- | --- | --- |
| Topic notes, cheat sheets, examples, or diagrams | **Add Notes or Resources** (`.github/ISSUE_TEMPLATE/notes-or-resource.yml`) | Check existing topics and open issues first to avoid duplicates. |
| Coding problem solutions | **Share a Coding Solution** (`.github/ISSUE_TEMPLATE/solution-contribution.yml`) | Include platform link, topic tags, complexity, intuition, clean comments, and edge cases. |
| Typos, broken links, or outdated dates | **Fix a Typo or Broken Link** (`.github/ISSUE_TEMPLATE/docs-or-link-fix.yml`) | Good first contribution for new contributors. |
| New domains or folder reorganizations | **Suggest a New Topic** (`.github/ISSUE_TEMPLATE/new-topic-proposal.yml`) | Align with maintainers before opening a large structural PR. |
| Script, workflow, or template bugs | **Report a Bug** (`.github/ISSUE_TEMPLATE/bug-report.yml`) | Link the failed GitHub Actions run URL for `.github/workflows/` bugs. |
| Feature or automation ideas | **Suggest a Feature** (`.github/ISSUE_TEMPLATE/feature-request.yml`) | Describe the problem, proposed approach, and alternatives considered. |
| Repo chores, branding, or README cleanup | **Repo Maintenance Task** (`.github/ISSUE_TEMPLATE/repo-task.yml`) | Tracks non-bug maintenance work. |
| General doubts, arena discussions, and live chat | [GitHub Discussions](https://github.com/ananya-in-tech/tech-archive/discussions) / [Discord](https://discord.gg/k34jbtruWB) | Do not open an issue for general study doubts or debugging help. |

---

## Documentation & Code Standards

### Topic Note Structure (`<nn>-<topic-slug>.md`)

Synthesize concepts in your own words by cross-checking authoritative references. Do not copy textbook passages, paid course transcripts, or unreviewed generated text. Lead with language-agnostic intuition, dry-run tables, or pseudocode before adding specific language implementations (use collapsible `<details>` blocks when adding extra languages inside notes).

- **First pass (v1):** Keep notes focused, clear, and scannable (~100–150 lines is a good baseline for foundational topics):
  1. **Header & Navigation Bar** (topic title, short summary, prerequisites, and existing `Previous / Index / Roadmap / Next` links)
  2. **Contents** (clickable anchor links)
  3. **Intuition & Core Concepts** (what it is, real-world mental model, and when not to use it)
  4. **Mechanics & Visual Walkthrough** (step-by-step explanation, small dry-run, ASCII/Mermaid diagram, or SVG from `assets/<nn>-<topic-slug>/`)
  5. **Operations, Templates & Complexity** (pseudocode, Time and Auxiliary Space complexity table, common pitfalls and edge cases)
  6. **Resources & References** (3–6 vetted links)
- **Follow-up passes (v2):** Expand iteratively with **Common Patterns & Variants**, **Practice Progression**, and **Quick Revision & Self-Check**.

### Code Quality

- Keep code clean, modular, and readable with comments explaining non-obvious steps.
- Always state explicit **Time Complexity** and **Auxiliary Space Complexity** (for example, Time: `O(n)`, Auxiliary Space: `O(1)`).
- Always specify the language tag on fenced code blocks (for example, `cpp`, `python`, `java`, `go`, `ts`, `rust`).
- Call out boundary and edge cases (empty input, single element, duplicates, negative values, integer overflow).

---

## Resources, References & Licensing

Prefer free-first, authoritative sources: official documentation, specs and RFCs, university courses, open textbooks, peer-reviewed papers, interactive visualizers, and established community references.

- **Limit topic-level lists to 3–6 high-signal links.** Avoid dumping long, uncurated lists of blogs or playlists.
- **Avoid repeating cross-topic references:** Put broad, section-wide references (for example, core textbooks or general docs) once in the section `ROADMAP.md` or `README.md`, not inside every topic file.
- **Label access clearly:** Mark each link as `Free`, `Freemium`, or `Paid`.
- **Balance secondary sources:** Sites such as GeeksforGeeks can be a helpful starting point for accessible DSA and CS interview overviews, though depth and freshness vary and some offerings are paid. Pair secondary tutorials with primary or official references whenever available.
- **Interview reports and outcomes:** Mark company-specific interview experiences as community-reported and potentially outdated. Do not claim that any resource guarantees a job or interview outcome.

### Standard Table Format (Inside Topic Notes)

```markdown
| Resource | Category | Access | Best For |
| :--- | :--- | :--- | :--- |
| [Resource Title](https://example.com) | Official Docs / Textbook / Article / Video / Visualizer / Practice | Free / Freemium / Paid | One-line reason to use it |
```

### Extended Format (Optional, for Subject `README.md` or `references/`)

When curating standalone resources inside a subject index or `references/` directory, include:

```markdown
### Resource Title

- **Category:** Course / Documentation / Book / Article / Tool / Paper
- **Source type:** Official / Academic / Tutorial / Practice / Community
- **Level:** Beginner / Intermediate / Advanced / All levels
- **Access:** Free / Freemium / Paid
- **Link:** [Open resource](https://example.com)
- **Why it is useful:** One or two sentences describing its value.
- **Prerequisites:** Concepts a learner should know first, if any.
- **Last checked:** YYYY-MM
```

---

## PDFs, Diagrams & Binary Files

- Prefer Markdown, Mermaid, or ASCII diagrams for explainers so content stays searchable, accessible, and easy to review in diffs.
- Add supporting images, SVGs, and permitted datasets under `assets/<nn>-<topic-slug>/` with descriptive lowercase kebab-case filenames (for example, `pointer-reversal.svg`).
- Upload PDFs only if you created them or hold explicit redistribution rights, and document the source and license in the subject `README.md`. Otherwise, link directly to the official source.
- Avoid committing generated artifacts, executables, archives, or large binary files (such as heavy PDFs or slide decks) directly into topic directories. Host approved large archives externally or attach them to GitHub Releases.

---

## Pull Request Workflow

Never commit directly to `main`. Every change goes through a pull request:

1. **Find or open an issue:** Check the [Contribution Board](https://github.com/users/ananya-in-tech/projects/4/views/1) (especially **Good First Issues**) or open an issue using an [Issue Template](https://github.com/ananya-in-tech/tech-archive/issues/new/choose). Comment on the issue to request assignment before writing a full topic or large PR.
2. **Fork and branch:** Fork the repository and create a focused branch from `main`, using a descriptive prefix (for example, `docs/dsa-complexity-notes`, `fix/roadmap-links`, or `feat/lc-fetcher-fix`).
3. **Make focused changes:** Keep one PR scoped to one topic, fix, or feature following the Option B layout and naming rules.
4. **Verify locally:** Check relative links, spelling, Markdown formatting, code block language tags, and accessibility.
5. **Open a pull request:** Complete [pull_request_template.md](pull_request_template.md) and include a closing keyword so the linked issue closes automatically upon merge:
   ```text
   Closes #<issue-number>
   ```
   *(Accepted keywords: `Closes`, `Fixes`, or `Resolves`.)*
6. **Respond to review:** Items move through `Inbox` -> `Under Review` -> (`Needs Revision`) -> `Approved` -> `Done` on the Contribution Board. Address feedback constructively and push updates to the same branch.

---

## Pre-PR Checklist

Before opening a pull request, confirm:

- [ ] Linked to an existing issue (`Closes #<issue-number>`), or clearly scoped for small typo/link fixes.
- [ ] Files sit in the canonical pillar/subject directory using lowercase kebab-case and matching `<nn>-<topic-slug>` names.
- [ ] No empty placeholder files, empty directories, or unnecessary large binaries were added.
- [ ] Relative and external links resolve properly, with no broken paths.
- [ ] Sources and authors are credited, access levels are labeled, and copyright/licensing permissions are respected.
- [ ] Headings are plain text and hierarchical, code blocks specify languages, and visuals include alt text.
- [ ] No secrets, credentials, private data, or harmful payloads are included.
- [ ] The relevant subject `README.md
