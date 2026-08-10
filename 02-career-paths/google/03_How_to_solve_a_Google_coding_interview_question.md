# How to solve a Google coding interview question: a beginner’s walkthrough

<a href="https://www.youtube.com/watch?v=Ti5vfu9arXQ" target="_blank" rel="noopener noreferrer"><img src="https://img.youtube.com/vi/Ti5vfu9arXQ/hqdefault.jpg" alt="Watch: How to solve a Google coding interview question"></a>

Watch: <a href="https://www.youtube.com/watch?v=Ti5vfu9arXQ" target="_blank" rel="noopener noreferrer">How to solve a Google coding interview question</a>.

This video is a mock interview: a Google engineer plays the candidate and another engineer plays the interviewer. The exact puzzle is only an example. The useful lesson is the method: make the question clear, explain a simple answer, improve it step by step, then test your code.

> You are not expected to produce a perfect answer immediately. Interviewers need to see how you think. It is better to say what you are checking than to silently guess.

## The method to use for almost every coding question

Use this flow until it becomes natural:

| Step | What to do | A useful sentence to say |
| --- | --- | --- |
| 1. Read | Take a moment to understand the prompt and example. | “May I take a minute to read the question and then ask a few questions?” |
| 2. Clarify | Ask about unclear rules and the expected output. | “Should I return the area, or the side length?” |
| 3. Make a small example | Work through a tiny input before writing code. | “Let me check my understanding with a 2-by-2 example.” |
| 4. Give a simple answer | Describe a correct first attempt, even if it is slow. | “A direct solution would be… Its time cost is…” |
| 5. Find the pattern | Look for repeated work or information you can reuse. | “This calculation is repeated, so I can save it.” |
| 6. Code and narrate | Write readable code while explaining important choices. | “This value stores the best answer ending at this cell.” |
| 7. Test and finish | Trace the code, check edge cases, and state time and memory use. | “Let me test an empty input, one cell, and a rectangular input.” |

You do not have to use these exact words. Their purpose is to help an interviewer follow your reasoning.

## The practice question from the video

A farmer has a grid of land:

- `1` means good land.
- `0` means bad land.
- Find the **area** of the largest square made only from good land.

For example, this grid contains a 3-by-3 square of `1`s, so the answer is `9`:

```text
1 1 1 0
1 1 1 1
1 1 1 1
0 1 1 1
```

The largest square has side length `3`. Its area is `3 × 3 = 9`.

### First, clarify the rules

The candidate in the video correctly asks whether the farmer needs a square or a rectangle. That small question changes the whole solution.

For this problem, ask:

- Must the shape be a square, not a rectangle?
- Should the function return the side length or the area?
- Can the input have different numbers of rows and columns? For example, can it be 3-by-5?
- Can the grid be empty?
- Are the values always `0` and `1`?

Do not invent a hidden answer when a rule is unclear. Ask. If an interviewer says, “Use your best assumption,” state that assumption before continuing.

## Start with a simple solution

A beginner-friendly first idea is:

1. Treat every cell as the possible top-left corner of a square.
2. Try a 1-by-1 square, then 2-by-2, then 3-by-3, and so on.
3. Check that every cell in the proposed square is `1`.
4. Remember the biggest valid square found.

This is called a **brute-force** approach: try the possibilities directly. It is useful because it proves that you understand the task. For a grid with `n` rows and `n` columns, a very direct version can take about **O(n⁴)** time, which becomes slow as `n` grows.

In an interview, do not hide a slow idea. Say why it is correct, then say why you want to improve it:

> “I can check every possible square, but that repeats a lot of work. I would like to reuse the result from nearby cells instead.”

## The key idea: reuse nearby answers

This is where the video moves to **dynamic programming (DP)**. That name sounds advanced, but the idea is simple: save answers to smaller versions of the problem so you do not calculate them again.

Create a second grid, called `dp`, with the same number of rows and columns as the input grid.

**Meaning of `dp[row][column]`:** the side length of the largest all-good square that **ends** at this cell.

If the current input cell is `0`, no good square can end there:

```text
dp[row][column] = 0
```

If the current input cell is `1`, look at three already-calculated neighbours:

```text
top       = dp[row - 1][column]
left      = dp[row][column - 1]
diagonal  = dp[row - 1][column - 1]
```

Then use this rule:

```text
dp[row][column] = 1 + minimum(top, left, diagonal)
```

### Why do we use the minimum?

Imagine the cell you are looking at is good land. To make a larger square ending at this cell, the square above, the square to the left, and the square diagonally above-left must all be large enough.

The smallest of those three values is the limit. If the top can support a 3-by-3 square, the left can support a 2-by-2 square, and the diagonal can support a 3-by-3 square, you can only extend to a 3-by-3 square here: `1 + minimum(3, 2, 3) = 3`.

Here is a small example. For an all-good 3-by-3 grid, `dp` becomes:

```text
input:             dp (side lengths):
1 1 1              1 1 1
1 1 1              1 2 2
1 1 1              1 2 3
```

The `3` at the bottom-right means that a 3-by-3 square ends there. Keep track of the largest number in `dp`; that is the largest **side length**. Return its square to get the **area**.

## Turn the idea into code

This Python example handles a rectangular grid, not only a square grid. Read the comments before trying to memorise it.

```python
def largest_good_square_area(land):
    # Decide this behaviour with the interviewer if it was not specified.
    if not land or not land[0]:
        return 0

    rows = len(land)
    columns = len(land[0])
    dp = [[0] * columns for _ in range(rows)]
    largest_side = 0

    for row in range(rows):
        for column in range(columns):
            if land[row][column] == 0:
                continue

            # At an edge, a missing neighbour acts like a zero.
            top = dp[row - 1][column] if row > 0 else 0
            left = dp[row][column - 1] if column > 0 else 0
            diagonal = dp[row - 1][column - 1] if row > 0 and column > 0 else 0

            dp[row][column] = 1 + min(top, left, diagonal)
            largest_side = max(largest_side, dp[row][column])

    return largest_side * largest_side
```

### Explain the code while writing it

You do not need to explain every punctuation mark. Explain the decisions that prove the code is correct:

- `dp` starts with zeroes because no square has been found yet.
- A bad-land cell stays `0`.
- A good-land cell uses the smallest of its three neighbours, then adds `1` for itself.
- `largest_side` avoids scanning the whole `dp` grid again at the end.
- The function returns `largest_side * largest_side` because the question asks for area, not side length.

The video also shows that it is fine to make a small syntax mistake or forget the exact name of a method. State what you mean and continue. The important thing is that the algorithm and its reasoning are clear.

## Check the solution before you stop

Talk through tests like these:

| Input | Expected area | What it checks |
| --- | ---: | --- |
| `[]` | `0` | Empty input. |
| `[[0]]` | `0` | One bad cell. |
| `[[1]]` | `1` | One good cell. |
| `[[1, 1, 1]]` | `1` | A row is not a 3-by-3 square. |
| `[[1, 1], [1, 1]]` | `4` | A full 2-by-2 square. |
| `[[1, 1, 1], [1, 0, 1], [1, 1, 1]]` | `1` | A zero in the middle prevents a larger square. |
| A 3-by-5 grid | Depends on values | The input may be rectangular. |

This solution visits each cell once, so its time complexity is **O(rows × columns)**. The `dp` grid also uses **O(rows × columns)** extra memory.

There is a later optimisation that stores only one row of DP values, reducing extra memory to O(columns). Mention it only after the clear version is working. A correct, explainable solution is more valuable than an optimisation you cannot explain.

## What to learn from the interviewer’s hints

The mock interviewer asks questions and gives hints. That is normal. A hint is not a failure. Respond by restating what you learned and updating your plan:

> “Thank you. I now see that the grid can be rectangular, so I will keep separate `rows` and `columns` values.”

> “You are right: I do not need a special condition before taking the minimum. A zero neighbour naturally gives a 1-by-1 square.”

Avoid pretending to understand a hint when you do not. Say, “Let me test that with a small example,” then work through it aloud.

## Your practice routine

When practising another problem, use this short checklist:

- [ ] I asked about the input, output, rules, and constraints.
- [ ] I gave a small example before coding.
- [ ] I described a simple correct approach before optimising it.
- [ ] I explained what each important variable stores.
- [ ] I tested normal, empty, boundary, and unusual cases.
- [ ] I stated time and extra-memory complexity.
- [ ] I talked aloud throughout instead of revealing my reasoning only at the end.

For a real interview, follow the exact tool instructions in your confirmation email. The video recommends practising code in a plain document because you may not have your usual IDE or compiler. Google’s virtual-interview guide also says to confirm the tools that apply with the interview email or recruiter. [Google virtual-interview candidate guide (PDF)](https://services.google.com/fh/files/misc/general_virtual_interviews_candidate_resource.pdf)

## Appendix: technical words from this page

| Word or short form | Simple meaning |
| --- | --- |
| **Algorithm** | A clear set of steps for solving a problem. |
| **Area** | The space inside a shape. A square with side length 3 has area `3 × 3 = 9`. |
| **Brute force** | A direct method that tries many possibilities instead of using a shortcut. |
| **Cell** | One small position in a grid. |
| **Compiler** | A program that translates code so a computer can run it. |
| **Complexity** | How the work or memory needed changes as the input gets bigger. |
| **Constraint** | A rule or limit, such as maximum input size or available memory. |
| **DP (dynamic programming)** | Save answers to smaller, repeated parts of a problem and reuse them. |
| **Edge case** | An unusual but valid input, such as an empty grid or one cell. |
| **Function** | A named piece of code that receives input and produces a result. |
| **Grid / matrix / 2D array** | Rows and columns of values, like a spreadsheet. These terms are often used for the same idea here. |
| **IDE (integrated development environment)** | A coding app that may provide autocomplete, error checks, a compiler, and debugging tools. |
| **Index** | A position used to find an item; `row` and `column` are indexes in a grid. |
| **Input / output** | The data given to a function / the result it returns. |
| **Memoization** | A top-down way to save the result of a function call so it is not repeated. |
| **O( ) / Big O** | A shorthand for growth in work or memory. `O(rows × columns)` means work grows with the number of cells. |
| **Recursion** | A function solves a problem by calling itself on a smaller version; it needs a stopping rule. |
| **Side length** | The length of one side of a square. It is not the same as area. |
| **Space complexity** | How much extra memory an algorithm needs as the input grows. |
| **Syntax** | The spelling and punctuation rules of a programming language. |
| **Time complexity** | How the number of steps an algorithm takes grows as the input grows. |
| **Top-down / bottom-up** | Two ways to build DP: start from the main question and use saved smaller answers / start with small answers and build upward. |

## Appendix: a focused resource path

Do not try to finish every resource below. Use them in this order and move on when you can meet the goal. This covers the whole journey—fundamentals, coding practice, interview communication, and optional system design—without making you collect endless question lists.

| When you need it | Use this source | How to use it well |
| --- | --- | --- |
| Before the interview | [Google’s mock coding-interview video](https://www.youtube.com/watch?v=Ti5vfu9arXQ) and the [Google virtual-interview candidate guide (PDF)](https://services.google.com/fh/files/misc/general_virtual_interviews_candidate_resource.pdf) | Learn the expected interview behaviour and then follow the exact tool instructions in your own confirmation email. |
| You are new to algorithms | [Harvard CS50: algorithms, Big O, and recursion](https://cs50.harvard.edu/business/notes/1/) | Learn one idea at a time: algorithm, Big O, and recursion. Do the examples yourself before solving interview questions. |
| You want a deeper college-level reference | [MIT OpenCourseWare: Introduction to Algorithms problem-solving notes](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-fall-2011/resources/problem-solving-notes/) | Use only the notes for the topic you are currently studying, such as complexity, recursion, graphs, or dynamic programming. |
| You need a study order | [Tech Interview Handbook study plan](https://www.techinterviewhandbook.org/coding-interview-study-plan/) | Choose its plan based on your available time. Use it to decide *what* to study each week; do not add a second full roadmap. |
| You are ready to solve timed coding problems | [LeetCode practice guide](https://support.leetcode.com/hc/en-us/articles/360012016874-Start-your-Coding-Practice) | Select questions by the current topic in your study plan. After each one, write the pattern, complexity, and missed edge case—not just whether you got it accepted. |
| You need to practise speaking aloud | [Pramp / Exponent Practice](https://www.pramp.com/) | Book a peer mock interview. Practise clarifying, thinking aloud, coding in a shared editor, and receiving feedback. A friend or college peer can also run the same format. |
| System design is confirmed for your role | [System Design Primer](https://github.com/donnemartin/system-design-primer) | Start with its “How to approach a system design interview question” section. This is optional for most freshers; learn core coding first. |

### About company-specific question lists

[GitHub’s `google-interview` topic](https://github.com/topics/google-interview) is a useful directory of community repositories, including the one you suggested. It is **not** an official Google question bank, and repositories can be old, incomplete, or based on unverified claims. Use it only after you have a study plan:

1. Pick at most one recently maintained repository.
2. Use it to find extra practice by topic, not to memorise “Google questions.”
3. Solve the problem yourself before reading a solution.
4. Keep actual interview questions and materials confidential.

### A simple weekly rhythm

- **Two sessions:** learn one topic with CS50, MIT, or your chosen language documentation.
- **Three sessions:** solve 2–3 problems from your Tech Interview Handbook plan on LeetCode.
- **One session:** redo one old problem without notes and explain it aloud.
- **Every one or two weeks:** do one peer mock interview.

For Python-specific syntax and built-in collections, use the [official Python data-structures tutorial](https://docs.python.org/3/tutorial/datastructures.html). For another language, use that language’s official documentation instead.

Next: [How to prepare for a Google technical interview](02_How_to_prepare_for_a_Google_technical_interview.md) · [Google career path index](00_index.md)
