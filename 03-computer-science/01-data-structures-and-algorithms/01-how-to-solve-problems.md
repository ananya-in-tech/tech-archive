# How to Approach & Solve Problems

> A practical guide to turning messy problem statements into clear, verified solutions—before worrying about speed tricks or advanced formulas.
>
> **Prerequisites:** [Introduction to Data Structures and Algorithms](./introduction.md) and basic programming syntax in C++.
> **Next up:** **Speed, Memory & Big-O Basics** — measuring how your solution scales as inputs grow.

---

## Contents

1. [A Repeatable 6-Step Workflow](#1-a-repeatable-6-step-workflow)
2. [Clarifying the Problem First](#2-clarifying-the-problem-first)
3. [Turning Story Problems Into Simple Shapes](#3-turning-story-problems-into-simple-shapes)
4. [Algorithm vs. Heuristic (and Why Intuition Lies)](#4-algorithm-vs-heuristic-and-why-intuition-lies)
5. [How to Break Your Own Idea: Finding Counterexamples](#5-how-to-break-your-own-idea-finding-counterexamples)
6. [Proving Your Solution Works (The Simple Way)](#6-proving-your-solution-works-the-simple-way)
7. [Pre-Coding Checklist and Interview Habits](#7-pre-coding-checklist-and-interview-habits)
8. [Key Takeaways from Core References](#8-key-takeaways-from-core-references)

---

## 1. A Repeatable 6-Step Workflow

Jumping straight into code is the fastest way to get stuck halfway through a bug. Follow this sequence on every problem—whether practicing solo or working through a technical interview:

| Step | Goal | What You Actually Do |
| --- | --- | --- |
| **1. Understand & Clarify** | Remove ambiguity | Restate the problem in your own words; confirm inputs, outputs, and rules |
| **2. Work Small Examples** | Spot how the task behaves | Solve 1 normal case and 1 tricky edge case by hand |
| **3. Start Simple** | Guarantee a working baseline | Outline the most straightforward solution first, even if it is slow |
| **4. Try to Break It** | Catch hidden flaws early | Test your idea against tiny, tied, and extreme inputs before coding |
| **5. Write Clean Code** | Translate logic accurately | Use clear variable names and handle boundary checks up front |
| **6. Dry-Run & Verify** | Prove it runs as intended | Trace your written code line by line on both normal and edge inputs |

**Why start with a simple solution first?** A working baseline confirms you actually understand the problem and gives you something concrete to compare faster ideas against later.

---

## 2. Clarifying the Problem First

Real prompts—and coding interviews—often leave small details unspoken. Never guess quietly when a single question removes ambiguity:

- **Input shape:** Can the input be empty? Contain a single item? Include negative numbers, zero, or floating-point values?
- **Duplicates and ties:** Are values unique, or can duplicates appear? If two answers tie, which one should be returned (any valid one, the first, or the smallest)?
- **Ordering:** Is the input already sorted? Does output order matter?
- **Boundary rules:** Are endpoints inclusive or exclusive? (For example, do two meetings `[1, 5]` and `[5, 8]` count as overlapping or allowed back-to-back?)
- **Mutations and errors:** Are you allowed to modify the input directly? What should happen on an invalid or unsolvable input (return `-1`, an empty vector, or throw an exception)?
- **Scale:** Roughly how large can the input get? (Large sizes hint that a very slow approach will need improving later.)

---

## 3. Turning Story Problems Into Simple Shapes

Problem statements often disguise familiar patterns behind everyday stories (movies, flights, tasks, messages, cities). Strip away the story and look at the underlying shape:

| Clue in the Prompt | Underlying Shape | Useful First Question |
| --- | --- | --- |
| "Arrange, rank, schedule, or visit in order" | **Order / Sequence** | Does sorting or checking adjacent pairs reveal structure? |
| "Pick a team, combination, or subset" | **Selection** | For each item, what happens if we include it vs. skip it? |
| "Start and end times, durations, windows" | **Intervals / Ranges** | What happens when two ranges overlap or sit side by side? |
| "Prerequisites, folders, org charts" | **Hierarchy / Dependencies** | What has to happen first before anything else can proceed? |
| "Routes, friendships, grid moves, swaps" | **Connections / Network** | What are the items, and what counts as a valid step between them? |
| "Count how many / check if one exists" | **Search / Counting** | What is the exact condition a valid answer must satisfy? |

> **Tip:** Once you remove the story, write down the input and output types in plain form—for example: *"Given a list of `[start, end]` integer pairs, return the maximum count of non-overlapping pairs."*

---

## 4. Algorithm vs. Heuristic (and Why Intuition Lies)

- An **algorithm** is a procedure guaranteed to produce the correct answer for **every** valid input.
- A **heuristic** is a reasonable shortcut or rule of thumb that often works well, but can still fail on specific valid inputs.

Most beginners accidentally write a heuristic and assume it is an algorithm because it passed the first example.

### Example: Maximum Non-Overlapping Meetings

Suppose you are given a list of meeting times `[start, end]` and want to attend as many meetings as possible without any overlap. Two intuitive ideas pop up immediately:

1. **Intuition A:** *"Always pick the meeting that starts earliest."*
   - **Test it on:** `[[9, 17], [10, 12], [13, 15]]`
   - Picking `[9, 17]` first blocks both shorter meetings, leaving only **1** meeting.
   - Skipping it and taking `[10, 12]` and `[13, 15]` gives **2** meetings. **Broken.**

2. **Intuition B:** *"Always pick the shortest meeting first."*
   - **Test it on:** `[[1, 5], [4, 7], [6, 10]]` (lengths `4`, `3`, and `4`)
   - Picking `[4, 7]` first blocks both `[1, 5]` and `[6, 10]`, leaving only **1** meeting.
   - Taking `[1, 5]` and `[6, 10]` gives **2** meetings. **Broken.**

3. **Working rule:** *"Always pick the non-overlapping meeting that finishes earliest."*
   - On `[[9, 17], [10, 12], [13, 15]]`: pick `[10, 12]`, then `[13, 15]` (**2** meetings).
   - On `[[1, 5], [4, 7], [6, 10]]`: pick `[1, 5]`, skip `[4, 7]`, pick `[6, 10]` (**2** meetings).

**Why this one actually holds:** If a best possible schedule chose some other first meeting $A$ instead of the earliest-finishing meeting $E$, we know $e_E \le e_A$ (where $e$ is the end time). Replacing $A$ with $E$ cannot bump into any later meeting in that schedule and keeps the total count the same. So finishing as early as possible never traps you into a worse outcome.

*(Remember Section 2: clarify beforehand whether touching endpoints like `[1, 5]` and `[5, 8]` count as overlapping or allowed.)*

---

## 5. How to Break Your Own Idea: Finding Counterexamples

One counterexample is all it takes to disprove a flawed idea. Whenever a shortcut feels "obvious," spend two minutes attacking it with these inputs:

- **Minimal cases:** Test size `0`, `1`, `2`, and `3`. If a rule fails, it almost always fails on a tiny input where you can spot it immediately.
- **Ties and duplicates:** All elements equal, repeated values, or meetings with the exact same start/end time.
- **Extreme mismatches:** One giant item spanning many tiny ones, one huge outlier next to tiny values, or already sorted / reverse-sorted order.
- **Negatives and zeros:** Rules that work for positive numbers often break when `0` or negative values appear (for example, multiplying numbers or finding maximum sums).
- **Disconnected or impossible cases:** No valid pair exists, all choices conflict, or the target is missing completely.

**Rule of thumb:** If your idea passes your first three *friendly* examples, actively invent one *hostile* example designed to ruin it.

---

## 6. Proving Your Solution Works (The Simple Way)

You do not need textbook-length proofs to be confident your code is right. Two lightweight mental checks cover almost everything you will write.

### A. For Loops: Track What Stays True (*Loop Invariant*)

Pick one clear sentence that describes what your loop has accomplished so far, then verify three moments:

1. **Before the loop starts** (*initialization*): the sentence is already true.
2. **After each iteration** (*maintenance*): if it was true before this step, your update keeps it true.
3. **When the loop stops** (*termination*): that sentence guarantees you have the right answer.

```cpp
#include <vector>

int findMax(const std::vector<int>& nums) {
    // Precondition: nums is non-empty
    int best = nums[0];
    for (int i = 1; i < static_cast<int>(nums.size()); ++i) {
        if (nums[i] > best) {
            best = nums[i];
        }
    }
    return best;
}
```

- **Statement:** Before iteration `i`, `best` holds the largest value among `nums[0]` through `nums[i - 1]`.
- **Start:** With `i = 1`, `best` is `nums[0]`, the only item seen so far. True.
- **Each step:** Comparing `nums[i]` against `best` updates `best` to the maximum up through index `i`. True.
- **End:** After the loop finishes, `i` has covered the entire vector, so `best` holds the overall maximum. (And checking `if (nums.empty())` up front protects the empty-vector case.)

### B. For Recursion: Trust Smaller Inputs (*Induction*)

Whenever a function calls itself on a smaller problem, verify three things:

1. **Smallest case** (*base case*): the simplest valid input returns the right answer directly without recursing.
2. **Progress:** every recursive call receives a strictly smaller input, so the function cannot run forever.
3. **Combine step:** assuming the smaller call returns the right answer, the current step builds the right answer from it.

```cpp
#include <vector>

int sumFirst(const std::vector<int>& nums, int k) {
    if (k == 0) {
        return 0;
    }
    return sumFirst(nums, k - 1) + nums[k - 1];
}
```

- **Base case:** When `k == 0`, the sum of $0$ elements is $0$. Correct.
- **Progress:** `k` decreases by `1` on each call toward `0` (assuming $k \ge 0$). Guaranteed to stop.
- **Combine step:** Assuming `sumFirst(nums, k - 1)` returns $\sum_{j=0}^{k-2} \text{nums}[j]$, adding `nums[k - 1]` gives $\sum_{j=0}^{k-1} \text{nums}[j]$. Correct.

---

## 7. Pre-Coding Checklist and Interview Habits

Public coding-interview guides (including Google's Tech Dev Guide) consistently highlight the same habit: interviewers evaluate **how you think, test, and communicate**, not just whether code eventually passes.

Before declaring any solution finished, run through this short checklist:

- [ ] **Restated assumptions clearly:** Explained what you assumed about empty inputs, duplicates, ties, and boundaries.
- [ ] **Checked a counterexample:** Tried at least one input meant to break your logic.
- [ ] **Off-by-one safety:** Double-checked `<` vs. `<=`, loop start/end indices, and `0`-based vs. `1`-based indexing.
- [ ] **No accidental mutation:** Confirmed you are not modifying a collection while iterating over it in an unsafe way.
- [ ] **Real dry run:** Traced your *actual written lines* on paper (not what you *meant* to write) using both a normal example and an edge case.
- [ ] **Clean explanation:** Can summarize *what* your solution does and *why* it works in two or three plain sentences.

---

## 8. Key Takeaways from Core References

Everything needed for this topic is covered above. These foundational principles come from well-known open and reference guides:

- **Question your first instinct** (*Algorithms*, Jeff Erickson; free textbook): Treat every clever shortcut with skepticism until you can explain clearly why no counterexample exists.
- **Separate specification from proof** (*Introduction to Algorithms*, Cormen, Leiserson, Rivest, and Stein; paid textbook): Define exact input/output guarantees first, then rely on invariants and induction to confirm your code holds for all valid inputs.
- **Break problems down systematically** (*Competitive Programmer's Handbook*, Antti Laaksonen via CSES; free): Start with small examples and constraints before optimizing, and keep logic readable so edge cases stand out.
- **Think out loud and verify** (*Google Tech Dev Guide*; free): Clarify ambiguity early, talk through trade-offs before coding, and trace your final code carefully instead of stopping the moment you finish typing.

**Optional links:**

- Jeff Erickson's *Algorithms*: [https://jeffe.cs.illinois.edu/teaching/algorithms/](https://jeffe.cs.illinois.edu/teaching/algorithms/)
- CSES & *Competitive Programmer's Handbook*: [https://cses.fi/](https://cses.fi/)
- Google Tech Dev Guide: [https://techdevguide.withgoogle.com/](https://techdevguide.withgoogle.com/)
- CP-Algorithms: [https://cp-algorithms.com/](https://cp-algorithms.com/)
- VisuAlgo: [https://visualgo.net/](https://visualgo.net/)

---

| Previous | Next |
| :--- | ---: |
| [← Introduction to DSA](./introduction.md) | [Speed, Memory & Big-O Basics →](./02-speed-memory-and-big-o.md) |
