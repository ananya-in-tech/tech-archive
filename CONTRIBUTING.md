<!-- markdownlint-disable MD041 -->
<div align="center">
  <h1>🤝 Contributing to Tech Archive</h1>
  <p><b>A community-driven archive for learning computer science and software engineering.</b></p>

Thank you for helping make Tech Archive a useful, reliable, and welcoming technical knowledge library.

Tech Archive welcomes contributions from students, developers, educators, and practitioners. You can contribute original notes, curated links, course recommendations, practice material, diagrams, project references, and improvements to repository tooling.

## What makes a good contribution?

- **Useful:** It helps a learner understand a concept or take a meaningful next step.
- **Credible:** It links to an authoritative source or identifies the author's experience and context.
- **Clear:** It includes a concise description, prerequisites, and an appropriate difficulty level where relevant.
- **Maintained:** Time-sensitive resources include a version, publication date, or last-checked date where appropriate.
- **Accessible:** Notes use semantic Markdown headings; diagrams include alt text and a text explanation.
- **Responsible:** Do not upload copyrighted books, paid course material, private data, credentials, or malicious content.

## Where should content go?

This repository is built around a dual-pillar ecosystem:
1. **The Learning Library:** Topic-wise notes, curated resources, practice material, and learning paths across computer science and software engineering.
2. **The Forum (GitHub Discussions):** Real-time problem breakdowns, automated LeetCode, Codeforces & AtCoder briefings, contest strategy chats, and Q&A debugging.

| Contribution | Location |
| --- | --- |
| Mathematics and learning fundamentals | `01-foundations/` |
| Programming languages and paradigms | `02-programming/` |
| DSA and core CS subjects | `03-computer-science/` |
| Web, mobile, desktop, and API development | `04-software-development/` |
| AI, ML, data science, cybersecurity, blockchain, and cloud | `05-emerging-technologies/` |
| System design, architecture, testing, and DevOps | `06-engineering-practices/` |
| Coding and technical interview preparation | `07-interview-preparation/` |
| Resumes, internships, and job search | `08-career-resources/` |
| Project ideas, case studies, and practical exercises | `09-projects-and-practice/` |
| Open-source contribution guides and programs | `10-open-source/` |
| Learning sequences and roadmaps | `11-learning-roadmaps/` |

Keep a resource with its subject. If it is relevant in multiple places, link to the canonical copy rather than duplicating it.

## Recommended subject structure

Every contribution to **Tech Archive** should reflect our core values:

* **Structured Learning:** Avoid unstructured file dumps at the root directory. Everything has its designated home.
* **Intuition First:** Explain *why* a solution works before jumping into code.
* **Code Clarity & Quality:** Code should be clean, modular, and thoroughly commented so fellow learners can follow the algorithmic logic easily.
* **Complexity Awareness:** Always detail explicit Time Complexity and Auxiliary Space Complexity (e.g., Time: `O(N)`, Space: `O(1)`).
* **Inclusive & Supportive Collaboration:** Encourage peers, participate in code reviews constructively, and share knowledge generously.

---

## 🚀 Ways You Can Contribute

There are many ways to contribute to this ecosystem:

| Contribution Area | Description | Where it Happens |
| :--- | :--- | :--- |
| **📁 Code Solutions** | Add optimal or multi-approach solutions (C++, Java, Python, Go, JS/TS, Rust). | The relevant subject under `computer-science/`, `technology-domains/`, or `projects-and-practice/` |
| **📚 Topic Notes & Diagrams** | Improve original notes, add diagrams, or curate practice material. | The relevant subject directory |
| **🤖 Automated Discussions** | Start problem study threads in the LeetCode, Codeforces or AtCoder Arena using automated bots. | **The Forum** (Discussions tab) |
| **❓ Peer Debugging** | Help resolve failing test cases or edge cases in **The Doubt Box**. | **The Forum** (Discussions tab) |
| **🛠️ Automation & Tooling** | Improve GitHub Actions workflows (`.github/workflows/`) or issue blueprints. | Repository Root |
| **🐛 Bug Reports & Ideas** | Report broken links, incorrect complexity notes, or feature proposals. | GitHub Issues |

---

## 🛠️ Step-by-Step Contribution Workflow

Follow these steps to submit your contributions smoothly:

```text
subject-name/
├── README.md
├── notes/
├── courses/
├── books/
├── research-papers/
├── practice/
├── interview-questions/
├── references/
└── assets/
    ├── diagrams/
    ├── images/
    └── datasets/
```

Do not create empty folders just to match this example. A subject README should act as its index and explain what is available.

## Adding a curated external resource

Add entries to the relevant subject README using a consistent description:

```markdown
### Resource title

- **Type:** Course / Documentation / Book / Article / Tool / Paper
- **Level:** Beginner / Intermediate / Advanced / All levels
- **Cost:** Free / Freemium / Paid / Not specified
- **Link:** [Open resource](https://example.com)
- **Why it is useful:** One or two sentences describing its value.
- **Prerequisites:** Concepts a learner should know first, if any.
- **Last checked:** YYYY-MM (for resources likely to change)
```

### 3️⃣ Follow the Repository Directory Structure
Organize contributions by subject, not by file format. A topic can start with this small structure and grow only when its content needs it:

```text
computer-science/dsa/topics/arrays/
├── README.md                 # Original notes and concept overview
├── resources.md              # Curated external links, clearly labeled
├── practice/                 # Exercises or solutions, when useful
└── assets/                   # Diagrams and permitted supporting files
```

> [!IMPORTANT]
> **No Root Dumps:** Keep learning content in its canonical subject directory. Keep repository-wide `branding/`, `scripts/`, and `.github/` infrastructure at the root.

Learning paths should link to canonical subject pages rather than copy notes. Name directories in lowercase kebab-case. Prefix ordered top-level categories and ordered sibling subtopics with two digits (`01-`, `02-`). For ordered directories that can contain 100 or more entries, use three digits from the start (`001-`, `002-`) so the sort order remains consistent.

### Resource Curation and Licensing

Prefer free-first resources and identify the access level of each item as **Free**, **Freemium**, or **Paid**. GeeksforGeeks is a useful, prominent starting point for accessible DSA explanations, practice, CS interview topics, and interview preparation; its depth and freshness vary by article, and some offerings are paid. Pair it with primary or official references where available rather than treating any one publisher as authoritative.

For each entry in `resources.md`, record its title, URL, topic, format, level, access level, source type (`Official`, `Course`, `Tutorial`, `Practice`, or `Community`), and last-checked date. Mark company-specific interview reports as community-reported and potentially outdated. Do not imply that any resource guarantees employment.

Keep external links distinct from original notes. Place diagrams and other supporting files beside the topic they explain, under `assets/` when needed. Add PDFs only when redistribution is permitted, and document their source and license; otherwise link to the original source instead.

---

## 💻 Code & Documentation Standards

Prefer Markdown over screenshots or scanned documents. A useful note often includes:

```markdown
# Topic title

### Topic Documentation (`README.md`) Standards
When writing or improving a conceptual guide in any subject directory:
* Include an **Intuition & Real-world Motivation** section.
* Provide **Visual Diagrams** (using ASCII art or Mermaid diagrams).
* Highlight **Common Pitfalls & Edge Cases** (e.g., integer overflow, empty inputs, null pointers).
* Include **Complexity Analysis Tables**.

## Prerequisites
What the learner should know first.

## Core concepts
Explain the important ideas with examples.

## Practical examples
Show how the concepts are applied.

## Common mistakes
Highlight pitfalls and edge cases.

## Further reading
Link to authoritative sources.

## References
Credit sources used.
```

Keep each note focused. Use diagrams where they improve understanding and include descriptive alt text.

## Adding PDFs and other files

- Upload only files you created or are permitted to redistribute.
- Link to commercial books, paid courses, and copyrighted materials instead of committing copies.
- Use descriptive names such as `process-scheduling-notes.pdf`.
- Keep supporting images, diagrams, and datasets in the relevant subject's `assets/` directory.
- Avoid committing generated files, executables, archives, or very large datasets unless they are essential and approved.
- For binary files that are useful as standalone learning material, document their purpose and source in the subject README.

## Pull request workflow

1. Fork the repository.
2. Create a focused branch, for example `docs/os-process-management` or `feat/ai-learning-resources`.
3. Add content in the correct subject directory.
4. Check links, spelling, Markdown formatting, and file names.
5. Submit a pull request describing what changed, why it is useful, and the sources used.
6. Respond constructively to review feedback.

Never commit directly to `main`.

## Review checklist

Before opening a pull request, confirm:

- [ ] The content is in the correct subject directory.
- [ ] The title and filename are descriptive.
- [ ] External links work and point to the intended resource.
- [ ] Sources and authors are credited.
- [ ] Copyright and redistribution permissions are respected.
- [ ] No secrets, credentials, private data, or harmful payloads are included.
- [ ] The relevant subject README is updated.
- [ ] The change does not duplicate an existing resource.

## Community conduct

Be respectful, inclusive, patient, and constructive. Critique ideas and content, not people. Follow the repository [Code of Conduct](.github/CODE_OF_CONDUCT.md).

Thank you for sharing knowledge and helping others grow.
