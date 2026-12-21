# How the project runs

The project runs like a small client engagement in a product company: a brief, a
proposal, gates with evidence, and a repository a stranger can audit. Tracks and
the checklist: [projects.md](projects.md).

## Teams

Teams of four, formed in the first week, each made of two pairs. Labs 1–6 are done
in pairs; the project, Labs 7–8 and the final are done as the team. The instructor
settles odd numbers in week 1. No other team size.

## Stages and gates

The final project is 30 % of the course: the **working system** (15 %), graded at
four gates in class, and the **Business Case and pitch** (15 %,
[final_project.md](final_project.md)).

| Gate | Session | Passes if | % of course |
|---|---|---|---|
| Kickoff: kit check | 1 | Track approved; [proposal](templates/proposal.md) in the repo; boards, sensor and actuator on the bench and passing a smoke test | 2 |
| Requirements and design review | 4 | Your real sensor and actuator answer over CoAP; requirements and ADRs so far in the DDR; `AGENTS.md` in the repo | 3 |
| Verification | 7 | The battery node's budget measured with the INA219; the dashboard shows your data; the agent-built part measured against its spec | 4 |
| Release and acceptance | Final | The live demo passes the acceptance tests of [final_project.md](final_project.md) | 6 |

A gate ends in one of three results:

- **Pass.**
- **Pass with actions:** the listed actions are closed before the next gate.
- **Not yet:** the team fixes the listed gaps and presents again the next week.

Rules for every gate:

- The gate is a tagged release of the team repository (`gate-1` … `gate-4`).
- One member, picked at random, answers for five minutes without AI. Every
  member can explain every part.
- Roles rotate at each gate: **lead** (the plan and the gate), **verification**
  (the test records), **integrator** (the main branch and the tag), **product**
  (the client, the Business Case).
- After the design review the client changes one requirement. The team answers
  with the impact on time, cost and risk before it changes any code.

## The team repository

The **DDR** ([template](ddr_template.md)) is the record of the product:
requirements, ADRs, measurements, ISO/IEC 30141 mapping, parts and cost. Next to
it:

| File | What it is |
|---|---|
| `proposal.md` | One page: your answer to the client brief ([template](templates/proposal.md)) |
| `AGENTS.md` | How an AI agent must work in this repository ([template](templates/AGENTS.md)) |
| `spec/` | The spec of the agent-built part |
| `business_case.md` | The Business Case of the final project. A required file |
| `.github/pull_request_template.md` | Copy of [templates/pull_request.md](templates/pull_request.md) |

## Workflow

- Every task has acceptance lines before work starts: what a test will show.
- One branch per task. The pull request says what changed and why, which
  requirement it serves, how it was tested and how AI was used.
- A teammate reviews and merges. Nobody merges their own pull request.
- The firmware builds on every pull request. Tests that need no board run there
  too.
- The DDR changes in the same pull request as the code it describes. Each lab
  ends by adding its ADR to the DDR in class.

## AI rule

1. AI tools are allowed in all work except quizzes and defenses.
2. Declare it in every pull request and in the DDR: the tool and what it did.
   Work handed in without the declaration is returned.
3. No passwords, keys or other people's data go into a prompt.
4. You can explain every line you merge. "The AI wrote it" is not an answer.
5. A number an AI wrote is never evidence. Measured values come from your
   hardware.
6. `AGENTS.md` tells any agent how to work in your repository. It is graded at
   the design review.
7. One part of your product is built by an agent from your spec: a dashboard
   panel, a host tool or a log parser. The DDR shows by measurement where it met
   the spec and where it did not.
8. An AI review of a pull request is welcome before the human review. It does not
   replace it.
