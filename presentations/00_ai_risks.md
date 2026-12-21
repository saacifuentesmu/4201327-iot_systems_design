---
marp: true
---

<!--
theme: course
paginate: true
title: AI tools, the risks
style: |
  section { --course: #1d4ed8; }
-->

<!-- _class: lead -->
<!-- _paginate: false -->

# AI tools: what can go wrong

**Session 0** · 10 minutes

You may use AI tools in this course. You are still the engineer who answers for the result.

<!--
0:00–0:30. Ten minutes, before the main talk or after it. AI tools are allowed here,
as they are in industry. The course grades what you can measure and explain.
-->

---

<!-- _class: s1 -->
<!-- _header: The risks -->

## Four ways an AI tool fails an engineer

- **It invents.** An API, a register name or a number that looks right
- **It agrees.** Your wrong idea comes back well written
- **It leaks.** What you paste leaves your computer
- **It replaces practice.** You merge code that you cannot explain

<!--
0:30–3:00. One real example for each, told live. Invents: a Zephyr function that
does not exist in the pinned version. Agrees: ask it to confirm a wrong priority
assignment and it will. Leaks: a prompt can be stored by the provider. Practice:
the defense is without AI, and so is the first week of any job interview.
-->

---

<!-- _class: s1 question -->
<!-- _header: The risks -->

## An agent writes: "the battery lasts 94 days". What is that number?

1. A measurement
2. A guess to test on your board
3. Evidence for the DDR
4. A guarantee from the vendor

<!--
3:00–5:00. Vote, pairs, vote. Answer: 2. The agent has no board and no instrument.
The number can start a prediction column, never an evidence column. Ask: what
would you connect, and where, to test it?
-->

---

<!-- _class: s2 -->
<!-- _header: The rule -->

## What never goes into a prompt

- Passwords, keys and tokens
- Other people's data: names, grades, client files
- Code or documents that you promised to keep private
- At work, ask first which tools the company allows

<!--
5:00–6:30. A public repository is not a reason to paste a secret that sits next
to it. Companies keep a list of allowed tools and of data that may go into them;
breaking it is a contract problem, not a style problem.
-->

---

<!-- _class: s2 -->
<!-- _header: The rule -->

## The course rule, in four lines

- **Declare** the tool and what it did, in every pull request and in the DDR
- **Explain** every line you merge
- **Measure** every number on your own hardware
- **Review**: an AI review comes before the human review, never in its place

<!--
6:30–8:30. The full rule has eight points (docs/process.md, AI rule). Work without the
declaration is returned. In a gate, one member picked at random answers for five
minutes without AI.
-->

---

<!-- _class: s2 -->
<!-- _header: The rule -->

## You will catch the agent, on purpose

- An agent builds one part of your product from your spec: a dashboard panel, a host tool or a log parser
- In Lab 7 an agent estimates your battery life, and you measure it
- The DDR shows where the agent met the spec, and which measurement found where it did not

<!--
8:30–9:30. The skill is not prompting. It is writing a spec that a test can fail,
and then running the test.
-->

---

<!-- _class: takeaway -->

## The one thing to remember

> The tool writes a draft. You measure, you decide, and you answer for the result.

<!--
9:30–10:00.
-->
