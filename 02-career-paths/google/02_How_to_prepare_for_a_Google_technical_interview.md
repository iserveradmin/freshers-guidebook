# A fresher’s path to preparing for a Google technical interview

<a href="https://www.youtube.com/watch?v=we7ba0slWrc" target="_blank" rel="noopener noreferrer"><img src="https://img.youtube.com/vi/we7ba0slWrc/hqdefault.jpg" alt="Watch: How to prepare for Google’s technical interview questions"></a>

Watch: <a href="https://www.youtube.com/watch?v=we7ba0slWrc" target="_blank" rel="noopener noreferrer">How to prepare for Google’s technical interview questions</a>.

This page turns the video into a study path you can follow. It is written for a student or fresher applying for a software-engineering role. You do **not** need to know every advanced computer-science topic before you begin. Start with the first step, practise regularly, and add the later topics only when you are ready.

> Your interview email and recruiter are the final answer for your exact interview format, tools, role, and schedule. This page tells you how to prepare; it cannot promise an interview or an offer.

## The journey at a glance

| Step | Your goal | Do this before moving on |
| --- | --- | --- |
| 1. Know the interview | Remove surprises about format and tools. | Read the confirmation email and ask the recruiter focused questions. |
| 2. Build the basics | Write simple, correct code in one language. | Practise arrays, strings, hash maps, functions, and Big O. |
| 3. Learn problem solving | Turn a vague question into a clear plan. | Explain your approach aloud, code it, and test it. |
| 4. Grow your toolkit | Recognise common problem types. | Study trees, graphs, recursion, and dynamic programming. |
| 5. Practise like the real thing | Be comfortable thinking and speaking under time pressure. | Complete two spoken mock interviews. |

## Step 1: First, find out what *your* interview is like

Google interviews are not identical for every job. A new-grad software engineer usually needs strong programming and problem-solving fundamentals. An SRE, ML, Android, security, or experienced-engineer role may also include role-specific or system-design discussion.

Send your recruiter these questions. They are normal questions, not a sign that you are unprepared.

- Which interview rounds should I expect: coding, system design, or role-specific questions?
- Which programming languages and shared tools are allowed?
- Will I write code in a shared document/editor, or in another tool?
- Is there anything I should practise or set up before the interview?

### Will I be allowed to use an IDE?

Do not assume you will have your normal IDE. An IDE is an app such as VS Code or IntelliJ that can autocomplete code, show errors, run tests, and debug. In a virtual interview, Google may instead ask you to work in a shared document or another shared tool. Google’s current candidate guides describe Google Meet and, for some design questions, Google Drawings; they also say the confirmation email tells you which tools apply. [Technical virtual-interview guide (PDF)](https://services.google.com/fh/files/misc/technical_virtual_interviews_candidate_resource.pdf) · [General virtual-interview guide (PDF)](https://services.google.com/fh/files/misc/general_virtual_interviews_candidate_resource.pdf)

So prepare for this safe assumption:

- You may be able to type code, but may not be able to run it, use autocomplete, or use a debugger.
- You should write clear code slowly enough to catch syntax mistakes yourself.
- Talk through a small example and test cases instead of relying on a Run button.
- Use only the tools your interviewer permits. Do **not** use AI, copied answers, or outside help during the interview; Google says this can disqualify a candidate.

Practise in a plain text editor or shared document once or twice a week. This is not to make you memorise everything. It teaches you to explain what you are doing and to notice mistakes without tool assistance.

### Set up your interview space

Before interview day, test your computer/laptop, webcam, microphone, internet, and Meet link. Keep a charged phone nearby as a backup. Use a quiet place, close unrelated tabs, and keep paper and a dark pen/marker nearby if your confirmation permits it. For a drawing or design round, a laptop with a mouse or trackpad is much easier than a phone.

If you need extra time, breaks, assistive technology, or another accommodation, tell the recruiter or recruiting coordinator early. They can arrange support; you do not need to explain personal medical details to an interviewer.

## Step 2: Choose one language and become comfortable with it

Choose the language you already know best unless the job specifically requires another one. Python, Java, C++, JavaScript, and Go can all be good choices when they are allowed. Changing languages just before an interview usually makes learning harder.

Your first goal is not clever code. It is code you can explain.

Make sure you can use these without searching every line:

| Learn this | In simple words | Why it helps |
| --- | --- | --- |
| Arrays/lists and strings | Ordered collections of values or characters. | They appear in many beginner interview questions. |
| Hash map / dictionary | A key points to a value, like a name pointing to a phone number. | Helps with counting, fast lookup, and duplicates. |
| Loops, functions, and conditionals | The basic building blocks of a program. | Lets you turn your plan into readable code. |
| Sorting | Put values into an order. | Often makes a difficult problem easier. |
| Stack and queue | A stack removes the newest item first; a queue removes the oldest first. | Useful for matching, scheduling, and graph problems. |
| Big O | A way to describe how work or extra memory grows as input grows. | Helps you compare two possible solutions. |

For Big O, begin with three ideas:

- **O(1):** roughly constant work, such as looking up a value in a hash map on average.
- **O(n):** look at each of `n` items once.
- **O(n²):** compare every item with every other item; this can become slow quickly.

Always say both the time used and extra memory used. For example: “This solution checks the list once, so time is O(n). The hash map can store up to `n` values, so extra space is O(n).”

## Step 3: Use the same flow for every coding question

Interviewers are evaluating your thinking, not only the final code. Follow this order even when you feel nervous:

1. **Restate the question.** “We need to return… given…” This catches misunderstandings early.
2. **Ask about the rules.** What is the input size? Can values repeat? What should happen for empty input? Is there a memory limit?
3. **Use a tiny example.** Take 3–5 values and walk through what the answer should be.
4. **Give a simple solution first.** It is fine if it is slow; show that it is correct.
5. **Improve it if needed.** Choose a better data structure or algorithm, and explain the trade-off.
6. **Write readable code.** Use meaningful names. Say what each important part does.
7. **Test before you finish.** Trace your code with the small example, then test unusual inputs.

Here is how that sounds:

> “A simple method compares every pair, which takes O(n²) time. If the list can be large, I will store values I have already seen in a hash map. That uses O(n) extra memory but reduces time to O(n). Before coding, I want to confirm what we return when the list has duplicates.”

That is a strong answer because it is clear, not because it uses difficult words.

### Test your own code

After writing code, do not only say “it works.” Check these cases aloud:

- A normal example.
- Empty input.
- One item.
- Duplicate values.
- The smallest or largest allowed input/value.
- Invalid input, if the question says invalid input is possible.

A **unit test** checks one small piece of code with a known input and expected output. You may also mention broader checks when relevant: integration testing checks components together, load testing checks large traffic, and security testing checks misuse. For a fresher coding round, explaining good unit-test cases is the most important place to start.

## Step 4: Add topics in the right order

Do not try to learn every topic simultaneously. Study in this order.

### First: common data structures

Know what each is for—not only its definition.

| Structure | Think of it as | Use it when |
| --- | --- | --- |
| Linked list | A chain where each item points to the next. | You already have a node and need an insertion/removal. |
| Tree | A parent-child hierarchy. | You are searching or organising nested data. |
| Graph | Things (nodes) connected by relationships (edges). | The problem involves routes, networks, dependencies, or connections. |
| Priority queue / heap | A collection that gives you the most important item next. | You repeatedly need the smallest/largest/best next item. |

### Next: trees, graphs, and recursion

A **recursion** is a function calling itself on a smaller version of the problem. It must have a **base case** that stops it. Trees are often naturally recursive.

For graphs, learn these two searches:

- **BFS (breadth-first search):** explore nearby nodes first, using a queue. Good for the fewest steps in an unweighted graph.
- **DFS (depth-first search):** follow one path deeply before coming back, using recursion or a stack. Good for exploring components and detecting cycles.

Practise BFS and DFS until you can write a basic version with a `visited` set and explain why the set prevents revisiting nodes forever.

### Last: dynamic programming and role-specific topics

**Dynamic programming (DP)** is useful when a problem repeats the same smaller calculation. Save the answer to each smaller problem and reuse it instead of solving it again. Begin only after you are comfortable with recursion.

If your role needs system design, ask your recruiter first. Then practise a simple structure: clarify users and traffic, list the main components, explain how data moves, and discuss failures and trade-offs. You do not need to memorise a giant architecture diagram.

For experienced or specialised roles, add the relevant domain knowledge—for example, reliability for SRE or models/data for ML—after the core coding skills above.

## Step 5: Practise with a realistic weekly plan

Use this four-week plan as a starting point. If you have more time, repeat weeks 3 and 4 instead of rushing into harder topics.

| Week | Focus | A useful finish line |
| --- | --- | --- |
| 1 | One language, arrays, strings, hash maps, Big O, and tests. | Solve 8–12 easy problems; explain the tests and complexity for each. |
| 2 | Linked lists, stacks, queues, sorting, trees, and recursion. | Implement each basic structure once and say when you would choose it. |
| 3 | Graphs, BFS, DFS, and beginner DP. | Write BFS and DFS from memory; explain one DP solution. |
| 4 | Mixed timed practice, role-specific topics, and mock interviews. | Finish two spoken mocks and write down the mistakes you fixed. |

For every problem you practise, keep four short notes:

1. What was the main idea?
2. What was the time and space complexity?
3. Which edge case did I miss?
4. What will I recognise faster next time?

This small review habit is more valuable than solving many problems and immediately forgetting them.

### Do mock interviews, not only practice problems

Ask a friend, mentor, or peer to give you an unfamiliar public practice problem. Set a timer. Think aloud from the first minute. Ask them to interrupt with one clarification or hint, just as an interviewer might.

Afterward, ask: Was my explanation clear? Did I ask useful questions? Did I test edge cases? Did I get stuck on syntax? Did I manage time well? Fix one or two patterns in the next mock.

Keep actual interview questions, documents, and materials confidential. Use public practice questions or new prompts for mocks.

## The day-before and interview-day checklist

- [ ] I know the interview time, format, link, language choice, and permitted tools.
- [ ] I have tested my laptop, camera, microphone, internet, and phone backup.
- [ ] I can solve and explain basic array/hash-map problems without an IDE.
- [ ] I can state time and space complexity and name a few edge cases.
- [ ] I can use the seven-step answer flow: clarify, example, plan, code, test, complexity.
- [ ] I have completed at least two spoken mock interviews.
- [ ] I will join a few minutes early, use only allowed tools, and ask for clarification when needed.

## Good places to continue learning

- [Tech Interview Handbook](https://www.techinterviewhandbook.org/) — structured practice topics and patterns.
- [Coding Interview University](https://github.com/jwasham/coding-interview-university) — a broad study roadmap; use it as a menu, not a checklist to finish all at once.
- [How to apply for a job at Google](01_How_to_apply_for_a_job_at_Google.md) — the application and broader hiring-process guide.
- [Google Careers](https://www.google.com/about/careers/) — current job listings and career information.

Next: [How to apply for a job at Google](01_How_to_apply_for_a_job_at_Google.md) · [Google career path index](00_index.md)
