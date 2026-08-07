# How to prepare for a Google technical interview

<a href="https://www.youtube.com/watch?v=we7ba0slWrc" target="_blank" rel="noopener noreferrer"><img src="https://img.youtube.com/vi/we7ba0slWrc/hqdefault.jpg" alt="Watch: How to prepare for Google’s technical interview questions"></a>

Watch first: <a href="https://www.youtube.com/watch?v=we7ba0slWrc" target="_blank" rel="noopener noreferrer">How to prepare for Google’s technical interview questions</a>.

This guide turns the video transcript into a practical plan for a software-engineering interview. It is not a question bank and it does not guarantee an outcome. Your recruiter can tell you which areas matter most for your role and seniority.

## What interviewers need to see

They are looking for more than the final answer. Make your thinking visible:

1. Listen, then ask clarifying questions.
2. State assumptions and give a small example.
3. Explain a simple solution before choosing a better one.
4. Write clean code in your chosen language.
5. Test it with normal, edge, and invalid inputs.
6. Explain [time and space complexity](https://www.bigocheatsheet.com/) and trade-offs.

An **edge case** is an unusual but valid input, such as an empty array, one item, duplicates, or a very large value. A **trade-off** is what you gain and give up when choosing one solution over another—for example, faster lookup may use more memory.

## Core topics, in simple language

Start with the first three sections. Add later sections when they match your role.

| Topic | What it means | Learn it |
| --- | --- | --- |
| [Data structures](https://en.wikipedia.org/wiki/Data_structure) | Ways to organise data so you can use it efficiently. | [arrays, linked lists, stacks, queues, trees, hash tables, and graphs](https://www.techinterviewhandbook.org/algorithms/study-cheatsheet/) |
| [Algorithms](https://en.wikipedia.org/wiki/Algorithm) | Step-by-step methods for solving a problem. | [coding interview algorithms](https://www.techinterviewhandbook.org/algorithms/algorithms/) |
| [Big O notation](https://en.wikipedia.org/wiki/Big_O_notation) | A shorthand for how runtime or memory grows as input grows. | [Big-O cheat sheet](https://www.bigocheatsheet.com/) |
| [Graphs](https://en.wikipedia.org/wiki/Graph_(abstract_data_type)) | Data made of connected items, such as people and friendships. | [BFS and DFS](https://cp-algorithms.com/graph/breadth-first-search.html) |
| [Recursion](https://en.wikipedia.org/wiki/Recursion_(computer_science)) | A function solves a problem by calling itself on a smaller version. | [recursion practice](https://www.techinterviewhandbook.org/algorithms/recursion/) |
| [Dynamic programming](https://en.wikipedia.org/wiki/Dynamic_programming) | Solve overlapping smaller problems once, then reuse their answers. | [dynamic-programming patterns](https://www.techinterviewhandbook.org/algorithms/dynamic-programming/) |
| [Probability and combinatorics](https://en.wikipedia.org/wiki/Combinatorics) | Counting possible outcomes and reasoning about chance. | [Khan Academy probability](https://www.khanacademy.org/math/statistics-probability/probability-library) |
| [System design](https://github.com/donnemartin/system-design-primer) | Planning how parts of a real service work together and cope with scale or failure. | [System Design Primer](https://github.com/donnemartin/system-design-primer) |

For experienced candidates or roles that require it, also revise [operating-system concurrency](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-intro.pdf): processes, threads, locks, race conditions, deadlocks, and how to avoid them. Learn an [API](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Server-side/First_steps/Introduction#what_are_apis) as the agreement that lets software components communicate.

## A four-week starter plan

Adjust the pace to your current level. Consistency matters more than trying to finish hundreds of questions.

| Week | Focus | Proof that you learned |
| --- | --- | --- |
| 1 | Arrays, strings, hash tables, Big O | Solve 8–12 problems; write why each solution works. |
| 2 | Linked lists, stacks, queues, trees, recursion | Implement each structure once without copying. |
| 3 | Graphs, sorting, binary search, dynamic programming | Explain BFS, DFS, and one DP problem aloud. |
| 4 | Mixed timed problems, testing, mock interviews | Complete two realistic mocks and review mistakes. |

Use one structured resource, such as the [Tech Interview Handbook](https://www.techinterviewhandbook.org/) or [Coding Interview University](https://github.com/jwasham/coding-interview-university), as your checklist. Do not try to consume every resource at once.

## Practice the interview, not only the problem

Many interviews use a shared document or whiteboard-style environment rather than your usual editor. Once or twice each week, practise with a plain document, paper, or a basic editor without autocomplete, a debugger, or a compiler doing the thinking for you.

For every problem, say this out loud:

> “First I want to confirm the input and expected output. Here is a small example. My first idea is ___. It costs ___. I can improve it by ___. I will test empty input, one item, duplicates, and a typical case.”

Then trace the code manually. Check indexes, loops, null or empty inputs, duplicate values, and overflow limits relevant to your language.

## During the interview

- Ask questions when the prompt is vague; ambiguity is often intentional.
- Keep talking through your choices. Silence hides useful reasoning.
- Do not rush to code the first brute-force idea. Compare alternatives first.
- If you get stuck, state what you have tried and return to a smaller example.
- Treat feedback as collaboration: revise the solution and explain the effect of the change.

## Technical setup and accessibility

Most interviews may be virtual. Read the scheduling email, test your computer, webcam, audio, internet connection, and the requested shared coding or design tool ahead of time. Keep a phone available as a backup. Ask your recruiter about role-specific expectations, the format, and any accommodation you need.

## Ready-for-a-mock checklist

- [ ] I can explain the common data structures and their trade-offs.
- [ ] I can estimate time and memory cost before coding.
- [ ] I write readable code in one language without depending on autocomplete.
- [ ] I test edge cases and explain the tests.
- [ ] I have completed at least two spoken mock interviews and reviewed the feedback.

Next: [How to apply for a job at Google](01_How_to_apply_for_a_job_at_Google.md) · [Google career path index](00_index.md)
