# Introduction to Data Structures and Algorithms

> A quick, focused starting guide covering what data structures and algorithms are, why they matter, how to pick a language, how these notes are structured, and how to study consistently.
>
> **Prerequisites:** Basic programming syntax in any language (variables, conditionals, loops, functions, and simple input/output).
>
> **Next up:** **How to Approach & Solve Problems** — breaking down prompts, spotting edge cases, and checking your logic before coding.

---

## Contents

1. [What Are Data Structures and Algorithms?](#1-what-are-data-structures-and-algorithms)
2. [Why DSA Matters Beyond Interviews](#2-why-dsa-matters-beyond-interviews)
3. [Choosing a Primary Language](#3-choosing-a-primary-language)
4. [A Few Terms You'll See Early](#4-a-few-terms-youll-see-early)
5. [How to Read These Notes](#5-how-to-read-these-notes)
6. [Study Loop and Staying Consistent](#6-study-loop-and-staying-consistent)
7. [Core References](#7-core-references)

---

## 1. What Are Data Structures and Algorithms?

- A **Data Structure** is a way of storing and organizing data in memory so specific actions (reading, searching, inserting, deleting) can be done smoothly.
- An **Algorithm** is a finite, clear, step-by-step procedure that turns an input into a desired output.

**Mental model:** Think of a library. Shelving books alphabetically by title (or cataloging them by topic) is the **data structure**. Following a clear rule to find one book without checking every shelf is the **algorithm**.

The two work as a pair: an algorithm is only as smooth as the data layout beneath it. Finding a word in an alphabetized dictionary beats flipping through unsorted pages; an undo button naturally tracks only the most recent action so it can step backward easily.

**When to keep it simple:** If you are only handling a tiny, fixed list (say, 10 to 20 items), a plain, readable loop is usually better than reaching for a fancy structure.

---

## 2. Why DSA Matters Beyond Interviews

Technical interviews test DSA because it reveals how you think under real constraints, but the real payoff is day-to-day software engineering as data grows.

| Everyday Situation | Naive Approach | Structured Approach |
| --- | --- | --- |
| Finding a contact in a phone | Scrolling one by one from the top | Searching an indexed, ordered list |
| Matching records from two lists | Re-scanning the second list for every item in the first | Organizing one list for direct lookup by ID |
| Searching files on a laptop | Opening every folder manually | Querying a built-in search index |
| Handling a busy web service | Storing everything the same way regardless of usage | Picking structures that fit how data is read and updated |

Learning DSA helps you spot slow patterns early, understand what databases, caches, and search tools do under the hood, and choose sensible trade-offs between speed, memory, and readability.

---

## 3. Choosing a Primary Language

DSA ideas stay the same across languages. Pick **one** language you can write comfortably, learn its built-in tools well, and stick with it while building your foundations.

| Language | Key Standard Library Tools | Strengths | Trade-offs |
| --- | --- | --- | --- |
| **C++** | `vector`, `string`, `unordered_map`, `map`, `set`, `stack`, `queue`, `priority_queue`, `sort` | Fast execution; widely used in competitive programming | Steeper syntax and easy memory pitfalls for beginners |
| **Python** | `list`, `str`, `dict`, `set`, `collections.deque`, `heapq`, `bisect`, `sorted` | Clean syntax; quick to learn logic and prototype | Slower on very tight runtime limits; default recursion limit needs care |
| **Java** | `ArrayList`, `HashMap`, `TreeMap`, `HashSet`, `ArrayDeque`, `PriorityQueue`, `Arrays.sort` | Strongly typed; common in backend roles and interviews | More verbose boilerplate |
| **Go** | Slices, maps, `sort`, `container/heap` | Simple, readable, strong for backend systems | Fewer ready-made generic containers built in |
| **JavaScript / TypeScript** | Arrays, `Map`, `Set`, `Array.prototype.sort` | Natural fit if you already build web apps | No built-in priority queue; `sort()` compares as text unless given a comparator |

**Standard building blocks to get comfortable with first:** dynamic arrays, hash maps/dictionaries, hash sets, stacks/queues (or deques), priority queues, and sorting with a custom comparator.

---

## 4. A Few Terms You'll See Early

These plain terms show up from the very first topic onward (more technical terms are introduced only when needed):

- **Input & Output:** What a problem gives you and the exact result it expects back.
- **Constraints:** Stated rules on what valid inputs can look like (for example, how large a list may be, or whether negative values and duplicates can appear).
- **Edge case:** A valid boundary input that often breaks careless code—such as an empty list, a single item, or all identical values.
- **Trade-off:** Improving one property by giving up another (such as using a little extra memory to make lookups faster).

---

## 5. How to Read These Notes

This folder is kept intentionally flat and numbered in reading order so you can move straight forward without getting lost in subfolders.

- **One focused topic per file:** Each note isolates a single concept instead of mixing several future chapters together.
- **Consistent layout:** Expect the same rhythm across topic files—intuition first, step-by-step walkthrough, common mistakes and edge cases, clean implementation pattern, and short takeaways.
- **Built-in navigation:** Use the `← Previous` and `Next →` links at the bottom of every file to move directly to the next step. Check [`README.md`](./README.md) whenever you want the full roadmap and progress overview.
- **Skip selectively:** Jump ahead only if you can already explain the idea and code it cleanly from scratch without notes.

---

## 6. Study Loop and Staying Consistent

Reading notes passively rarely sticks. Run through this five-step loop for each topic:

1. **Read for intuition:** Understand *why* an idea exists and *when* it falls short before memorizing code.
2. **Trace by hand:** Walk through a small input (4 to 6 items) and one edge case on paper.
3. **Implement from scratch:** Write the basic version in your chosen language without peeking.
4. **Explain and test:** Talk through why your approach works, verify edge cases, and compare alternatives—a habit highlighted in public interview prep guides (including Google's Tech Dev Guide) because clear reasoning and verification matter as much as working code.
5. **Practice and revisit:** Solve a few targeted problems, note the clue that pointed you to the approach, and re-solve tricky ones a week later without hints.

**Ways to stay consistent:**

- **Short daily sessions beat marathons:** One focused concept plus 1 to 3 practice problems builds stronger recall than binge-reading several files in a single weekend.
- **Use the 20–30 minute stuck rule:** Work genuinely on paper first. If you make no progress after 20–30 minutes, check a small hint, finish the solution, and flag it to retry from scratch a few days later.
- **Settle for 80% on Pass 1:** You do not need to master every nuance before moving forward; ideas click faster once later topics reuse them.
- **Log mistakes, not just counts:** Keep a short note of *what tripped you up* (a missed edge case, wrong assumption, or forgotten standard-library quirk). Reviewing that list pays off faster than chasing high problem totals.

---

## 7. Core References

These notes are written independently, drawing on standard principles from well-known open and reference resources:

- **Algorithms** (*Algorithms*, Jeff Erickson; free textbook): Emphasizes building intuition and questioning why a solution works before memorizing recipes.
- **Constraint-first problem solving** (*Competitive Programmer's Handbook*, Antti Laaksonen via CSES; free): Encourages checking input constraints early and mastering simple built-in tools before exotic structures.
- **Clean, practical reference** (*CP-Algorithms*; free): Favors minimal, readable implementations with explicit edge cases.
- **Step-by-step visualization** (*VisuAlgo*; free): Helpful when tracking updates on paper still feels abstract.
- **Interview preparation mindset** (*Google Tech Dev Guide*; free): Useful general guidance on structured practice, explaining reasoning aloud, and testing solutions methodically.
- **Official language contracts** (*cppreference* and *Python Official Documentation*; free): Always check the official docs rather than guessing how a built-in container behaves.

**Optional links:**

- Jeff Erickson's *Algorithms*: [https://jeffe.cs.illinois.edu/teaching/algorithms/](https://jeffe.cs.illinois.edu/teaching/algorithms/)
- CSES & *Competitive Programmer's Handbook*: [https://cses.fi/](https://cses.fi/)
- CP-Algorithms: [https://cp-algorithms.com/](https://cp-algorithms.com/)
- VisuAlgo: [https://visualgo.net/](https://visualgo.net/)
- Google Tech Dev Guide: [https://techdevguide.withgoogle.com/](https://techdevguide.withgoogle.com/)
- cppreference: [https://en.cppreference.com/](https://en.cppreference.com/)
- Python Documentation: [https://docs.python.org/3/](https://docs.python.org/3/)

---

| Previous | Next |
| :--- | ---: |
| [← Back to DSA Home](./README.md) | [How to Approach & Solve Problems →](./01-how-to-solve-problems.md) |
