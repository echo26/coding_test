# coding_test

Coding test preparation in Java: a one-year plan for DSA and Java, about 5 hours a week, starting January 4, 2027.

- [Quick start](#quick-start)
- [Weekly routine](#weekly-routine)
- [Daily DSA session](#daily-dsa-session-60-min)
- [Grading and review](#grading-and-review)
- [Solution format](#solution-format)
- [Complexity analysis](#complexity-analysis)
- [Yearly roadmap](#yearly-roadmap)
- [Q1 schedule](#q1-schedule)
- [Adjusting the plan](#adjusting-the-plan)

## Quick start

1. Find the current topic in the [Q1 schedule](#q1-schedule).
2. Check `review.csv` for problems due today.
3. Follow the [daily session](#daily-dsa-session-60-min), or the [weekly routine](#weekly-routine) on Sunday.
4. Save the solution with its header comment, update `review.csv`, and commit.

**Busy day?** The minimum is one review problem, 15 minutes.

### Tools

| Tool | Use it for |
|---|---|
| LeetCode | Solving problems. Turn autocomplete off and verify by hand before running. |
| Local IDE | Debugging wrong answers and Java experiments. IntelliJ recommended; Eclipse also works. |
| This repo (private) | The only place for notes. Do not duplicate them in Notion. |

### Repo layout

```text
dsa/<topic>/LC0424.java          # one file per problem, one folder per topic
review.csv                       # problem, grade, next review date
weekly.md                        # weekly retrospective, 5 lines
```

Start each file with its folder name as the package, such as `package sliding_window;`. Run it with `java dsa/sliding_window/LC0424.java`.

## Weekly routine

Three weekday sessions and one Sunday session, 5 hours in total.

| Day | Do | Output |
|---|---|---|
| Mon, Wed, Fri (60 min each) | 1 new problem + 1 review | 1 solution file, committed |
| Sun (120 min) | Java, mock, review, retrospective | Java code, 1 mock solution, `weekly.md` entry |

**Missed a weekday?** Move it to Tuesday or Thursday of the same week. If that does not work, drop it. Do not carry it over to Sunday or the next week.

### Sunday session (120 min)

| Minutes | Do |
|---|---|
| 0–45 | Mock: 1 unseen problem from a topic already covered. 35 min to solve, 10 min to grade and record |
| 45–95 | Java: study or build the current topic in the schedule. Larger builds can span several Sundays |
| 95–105 | Review 1 due problem, or a random grade A problem if none is due |
| 105–120 | Retrospective: 5 lines in `weekly.md` |

## Daily DSA session (60 min)

| Minutes | Do |
|---|---|
| 0–10 | Review problem: reproduce the approach, key code, and complexity from memory |
| 10–15 | New problem: work through the examples; write down the brute force and expected complexity |
| 15–35 | Code, dry run by hand, then submit |
| 35–45 | Compare with the editorial. If unsolved, read it, close it, and rewrite from scratch |
| 45–55 | Write the solution header |
| 55–60 | Explain the solution out loud in English for 90 seconds, then commit |

**Stop at minute 35.** If the problem is not solved by then, read the editorial. Understanding an editorial is not solving the problem, so it is graded C.

## Grading and review

| Grade | Meaning | Review |
|---|---|---|
| A | Solved alone within the time limit | Random pick on Sundays |
| B | Solved, but slowly or with bugs | After 7 days |
| C | Looked at the editorial | After 3 days and again after 21 days |

- Review a problem in the first session on or after its due date, oldest first.
- Keep one row per problem in `review.csv` and update `next_review` after each review. Leave it blank when no review is scheduled.
- If more than 5 reviews are overdue, use the next weekday session for reviews instead of a new problem.

## Solution format

Put this header at the top of every solution file:

```java
/*
 * LC 424 | Medium | Sliding Window | Grade: C
 * Signal    : contiguous range + max length + at most k changes
 * Brute     : check every range, O(n^2)
 * Invariant : window length - count of most frequent char <= k
 * Time      : expected O(n^2) -> actual O(n), left and right each move at most n times
 * Space     : O(1), fixed array of size 26
 * Mistake   : did not decrement the count when moving left
 * Follow-up : why is it safe not to decrease maxFreq?
 */
```

- The most important lines are **Signal**, **Invariant**, and **Mistake**.
- Do not copy the problem statement or the editorial.

## Complexity analysis

- Estimate before coding, then compare with the actual complexity afterward.
- Explain how many times each element is processed. "Two for loops, so O(n²)" is not an explanation.
- Check for hidden costs in Java:
  - `substring` and `list.remove(0)` on an `ArrayList` are O(n).
  - String `+=` inside a loop can grow to O(n²).
  - Recursion uses stack space.

## Yearly roadmap

Problem counts are weekday targets at 3 new problems per week, based on NeetCode 150. They add up to about 132; use Sunday mocks to work through the remaining 18 or so.

| Quarter | DSA (problems) | Java | Build |
|---|---|---|---|
| Q1 | Arrays & hashing, two pointers, sliding window, stack, binary search, linked list (36) | Core | `MyArrayList`, `MyHashMap`, `LRUCache` |
| Q2 | Trees, tries, heap, backtracking (34) | Spring | Mini DI container; reproduce the `@Transactional` self-invocation problem |
| Q3 | Graphs, greedy, intervals, 1D DP (36) | Concurrency | Blocking queue, thread pool; reproduce a race condition |
| Q4 | 2D DP, bits, math (26) + mixed mocks | JVM | GC log and heap dump analysis, connected to Flink memory |

### Quarter exit test

**Pass:** solve 3 of 4 unseen Medium problems within 30 minutes each, and justify the complexity of each solution. Four problems fit in one 120-minute Sunday session.

**Fail:** for the first 2 weeks of the next quarter, do 1 new problem per week and use the other two weekday sessions for weak spots.

### Not covered here

System design and behavioral interviews are not in this plan, so it is not complete L5 preparation. Set aside separate time for them by Q3 at the latest.

## Q1 schedule

| Weeks | Starts (Mon) | DSA (Mon, Wed, Fri) | New problems | Java Core (Sun) |
|---|---|---|---|---|
| 1–2 | Jan 4 | Arrays & hashing | 6 | `equals`/`hashCode`, String immutability |
| 3 | Jan 18 | Two pointers | 3 | Generics, boxing |
| 4–5 | Jan 25 | Sliding window | 6 | Build `MyArrayList`, array resizing |
| 6–7 | Feb 8 | Stack | 6 | `ArrayDeque`, iterators, fail-fast behavior |
| 8–9 | Feb 22 | Binary search | 6 | `Comparator`, sorting |
| 10–12 | Mar 8 | Linked list | 9 | Build `MyHashMap` with resizing, then `LRUCache` |
| 13 | Mar 29 | Weak spots | 0 | Quarter exit test instead of the usual Sunday session |

## Adjusting the plan

Use the Sunday retrospective to check what was completed and what got in the way.

| Problem | Change |
|---|---|
| Not enough time | Cut new problems from 3 to 2 per week and use the third weekday session for reviews, or skip it |
| Forgetting solved problems | Spend a larger share of the time on review |
