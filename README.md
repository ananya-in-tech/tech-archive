<!-- markdownlint-disable MD033 MD041 -->
<div align="right">
  <img src="https://visitor-badge.laobi.icu/badge?page_id=ananya-in-tech.tech-archive&left_color=%230D0D0D&right_color=%234B6973" alt="Visitors">
</div>

<div align="center">
  <a href="https://github.com/ananya-in-tech/tech-archive">
    <img src="https://img.shields.io/github/repo-size/ananya-in-tech/tech-archive?style=for-the-badge&color=4B6973&labelColor=0D0D0D" alt="Repository size">
  </a>
  <a href="https://github.com/ananya-in-tech/tech-archive/blob/main/CONTRIBUTING.md">
    <img src="https://img.shields.io/badge/Contributions-Welcome-4B6973?style=for-the-badge&labelColor=0D0D0D" alt="Contributions welcome">
  </a>
  <a href="https://github.com/ananya-in-tech/tech-archive/discussions">
    <img src="https://img.shields.io/github/discussions/ananya-in-tech/tech-archive?style=for-the-badge&color=4B6973&labelColor=0D0D0D" alt="Discussions">
  </a>
  <a href="https://discord.gg/k34jbtruWB">
    <img src="https://img.shields.io/discord/1538220808084914336?style=for-the-badge&logo=discord&logoColor=white&label=Discord&color=4B6973&labelColor=0D0D0D" alt="Discord community">
  </a>
</div>
<hr>
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="branding/banner-animated-ink.svg">
    <source media="(prefers-color-scheme: light)" srcset="branding/banner-animated-paper.svg">
    <img src="branding/banner-animated-paper.svg" alt="Tech Archive — Learn, Discuss, Create." width="100%">
  </picture>
  <hr>
  <p><strong>LEARN. DISCUSS. CREATE.</strong></p>
  <p>A community-driven library of technical knowledge, learning resources, and engineering references.</p>
</div>
<hr>
<!-- markdownlint-enable MD033 -->

## About Tech Archive

Tech Archive is an open, community-maintained knowledge library for engineering students and developers. It brings together structured notes, trusted learning resources, documentation, practice material, and career guidance across computer science and modern technology.

The goal is to help learners build strong fundamentals, explore technologies, become better engineers, and prepare for internships and software engineering roles across the industry.

## Explore the library

| Category | What you'll find |
| --- | --- |
| [01 · Foundations](01-foundations/README.md) | Mathematics, discrete mathematics, probability, statistics, and computational thinking |
| [02 · Programming](02-programming/README.md) | Programming languages, programming paradigms, and language fundamentals |
| [03 · Computer Science](03-computer-science/README.md) | DSA, operating systems, networks, databases, OOP, and core CS subjects |
| [04 · Software Development](04-software-development/README.md) | Web, mobile, desktop, game, and API development |
| [05 · Emerging Technologies](05-emerging-technologies/README.md) | Artificial intelligence, machine learning, data science, cybersecurity, blockchain, and cloud |
| [06 · Engineering Practices](06-engineering-practices/README.md) | System design, architecture, distributed systems, testing, DevOps, and engineering quality |
| [07 · Interview Preparation](07-interview-preparation/README.md) | Coding interviews, technical rounds, machine coding, and interview experiences |
| [08 · Career Resources](08-career-resources/README.md) | Resumes, internships, job search, and professional communication |
| [09 · Projects & Practice](09-projects-and-practice/README.md) | Project ideas, guided practice, case studies, and hands-on exercises |
| [10 · Open Source](10-open-source/README.md) | Getting started, maintainer practices, and programs and fellowships |
| [11 · Learning Roadmaps](11-learning-roadmaps/README.md) | Curated learning sequences for engineering domains and career goals |

## How resources are organized

Every subject owns its content using a **flat topic-file layout** with optional companion directories:

| Path | Purpose |
| --- | --- |
| `<nn>-<topic-slug>.md` | Complete study notes for a topic (one Markdown file directly inside the subject directory) |
| `cheatsheets/` | One-page quick-revision sheets (`cheatsheets/<nn>-<topic-slug>.md`) |
| `examples/` | Standalone runnable code demos (`examples/<nn>-<topic-slug>/`) |
| `solutions/` | Platform-wise coding problem submissions (for example, `solutions/leetcode/`, `solutions/codeforces/`, `solutions/atcoder/`) |
| `assets/` | Supporting diagrams, SVGs, images, datasets, and attachments (`assets/<nn>-<topic-slug>/`) |
| `ROADMAP.md` | Recommended learning order and shared cross-topic references |

When a subject also collects broader external curation, optional folders such as `courses/`, `books/`, `research-papers/`, `practice/`, `interview-questions/`, and `references/` may be added.

All companion paths reuse the exact `<nn>-<topic-slug>` name of their topic note. Create files and folders only when real content is ready—do not add empty placeholder directories or commit heavy binaries directly into topic folders.

## Repository map

```text
tech-archive/
├── 01-foundations/
├── 02-programming/
├── 03-computer-science/
│   ├── 01-data-structures-and-algorithms/
│   │   ├── assets/              # Optional — diagrams by topic slug
│   │   ├── cheatsheets/         # Optional — one-page revision sheets
│   │   ├── examples/            # Optional — standalone code demos
│   │   ├── solutions/           # Optional — platform-wise OJ solutions
│   │   ├── 01-introduction.md
│   │   ├── 02-time-and-space-complexity.md
│   │   ├── 03-mathematics-for-dsa.md
│   │   ├── ... (ordered topic .md files)
│   │   ├── README.md
│   │   └── ROADMAP.md
│   ├── 02-operating-systems/
│   ├── 03-computer-networks/
│   ├── 04-database-management-systems/
│   ├── 05-object-oriented-programming/
│   ├── 06-computer-organization-and-architecture/
│   ├── 07-compiler-design/
│   └── 08-theory-of-computation/
├── 04-software-development/
├── 05-emerging-technologies/
│   ├── 01-artificial-intelligence/
│   ├── 02-machine-learning/
│   ├── 03-data-science/
│   ├── 04-cybersecurity/
│   ├── 05-blockchain/
│   └── 06-cloud-computing/
├── 06-engineering-practices/
│   └── 01-system-design/
├── 07-interview-preparation/
├── 08-career-resources/
├── 09-projects-and-practice/
├── 10-open-source/
│   ├── 01-getting-started/
│   ├── 02-maintainer-guide/
│   └── 03-programs-and-fellowships/
├── 11-learning-roadmaps/
├── branding/                    # Project identity and visual assets
├── scripts/                     # Repository automation
├── .github/                     # Workflows, templates, and policies
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

Repository automation, GitHub configuration, and branding remain at the root because they support the project itself rather than one learning domain.

## Learning and interview preparation

Tech Archive is designed to support multiple learning goals:

- Build fundamentals in programming, mathematics, and computer science.
- Explore application development and emerging technology domains.
- Learn engineering practices such as testing, architecture, and system design.
- Practice data structures, algorithms, and technical interview questions.
- Prepare for internships and software engineering roles through technical and career resources.
- Learn collaboratively through community discussions and contributions.

The library is company-agnostic. It focuses on transferable engineering skills rather than claiming that any single resource guarantees a particular job or interview outcome.

## Community and discussions

Questions, suggestions, and study discussions are welcome in [GitHub Discussions](https://github.com/ananya-in-tech/tech-archive/discussions). The community spaces include:

- **Doubt Box:** Ask questions and get help understanding concepts or debugging solutions.
- **LeetCode Arena:** Discuss coding interview problems and approaches.
- **Codeforces Arena:** Share competitive programming editorials and strategies.
- **AtCoder Arena:** Discuss contest problems and solution approaches.
- **Tips & Tricks:** Share useful techniques, tools, and learning advice.
- **Showcase your Achievements:** Celebrate learning milestones and community contributions.

You can also join the [Tech Archive Discord community](https://discord.gg/k34jbtruWB).

## Contributing

Contributions are welcome, whether you are adding a structured `<nn>-<topic-slug>.md` note, creating a cheat sheet or diagram, submitting a coding solution, curating a high-signal resource, improving a roadmap, or fixing a broken link.

- Read the [Contributing Guide](CONTRIBUTING.md) before opening a pull request.
- Submit tasks, notes, solutions, or fixes through the [Issue Chooser](https://github.com/ananya-in-tech/tech-archive/issues/new/choose).
- Track open work and beginner tasks on the [Contribution Board](https://github.com/users/ananya-in-tech/projects/4/views/1).

Prefer authoritative resources, describe why a resource is useful, credit original authors, and respect copyright and redistribution permissions.

## Project policies

- [Code of Conduct](.github/CODE_OF_CONDUCT.md)
- [Security Policy](.github/SECURITY.md)
- [Accessibility Statement](.github/ACCESSIBILITY.md)

---

<!-- markdownlint-disable MD033 -->
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="branding/icon-paper-512.png">
    <source media="(prefers-color-scheme: light)" srcset="branding/icon-ink-512.png">
    <img src="branding/icon-ink-512.png" alt="Tech Archive icon" width="80">
  </picture>
  <p><em>Open knowledge. Shared progress. Better engineers, together.</em></p>
</div>
<!-- markdownlint-enable MD033 -->
