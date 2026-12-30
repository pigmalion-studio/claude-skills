---
name: grill
description: '계획·결정·아이디어를 라운드 단위로 집요하게 인터뷰해 합의에 도달한다. 질문은 선택 카드로, plan 모드면 결정을 plan 파일에 쌓는다. Use when the user wants to be grilled or to stress-test their thinking. Trigger: "그릴", "그릴해줘", "집요하게 물어봐", "인터뷰해줘", "grill".'
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the frontier a round at a time, each question with your recommended answer. Then wait for the user's answers before the next round.

## Asking a round

Ask every round through AskUserQuestion.

- Above the call, write what the user needs in order to decide: what you found, the trade-off, why you recommend what you recommend. A few lines per question, labelled to match it. Open with one progress line: the round number and roughly how many branches remain.
- One call carries up to 4 questions. When the frontier is larger, ask the most consequential four and carry the rest to the next round.
- Each question offers 2-4 options, the recommended one first with "(Recommended)" on its label, each description stating that option's consequence in a sentence. Use multiSelect when options can combine. The tool supplies "Other" itself.
- An open question gets your best two or three guesses as its options.
- A decision with one viable answer is a statement: say it in the text, record it as an assumption, and move on.

Speak to the user in plain words, in their language. "Frontier", "design tree" and the names of things you discovered are your vocabulary; the user gets what they mean, in a line.

When an answer says a question was unclear, explain it in plain words first, then ask it again in the next round.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

## Facts

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, the web), dispatch a sub-agent to find it; don't ask the user for anything you could look up yourself. Brief it as a read-only fact-finder: it reports to you, writes no files, and asks the user nothing. Don't block on it: a running exploration is an unsettled prerequisite, so only the questions downstream of it wait for the sub-agent to report; ask the rest of the frontier now. When a finding unsettles a decision already made, put that decision back on the frontier. The _decisions_ are the user's: put each to them and wait.

## In plan mode

The plan file is the record of the interview.

- After each round, add the settled decisions to a `Decisions` section of the plan file, a line each, before asking the next round. Findings from sub-agents go under `Findings`, with their sources.
- While the frontier is non-empty, the plan file holds decisions and findings. Steps are written once, when the frontier is empty.
- Word each question about the subject itself: the user sees the plan file only at ExitPlanMode.
- When the frontier is empty, rewrite the plan file into its final form: context, steps, verification, out of scope. Carry the chosen path only. Mark each decision the user made as theirs and each one you filled in as an assumption. For a subject with no code to change, the steps say where the decisions get recorded; which document is the last round's question.
- When the outcome is non-trivial code, run one Plan agent over the decisions to turn them into steps before the rewrite.
- Then call ExitPlanMode. Approval is the user's confirmation of shared understanding; a rejection with feedback reopens the tree.

## Outside plan mode

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Summarise the decisions, and do not act on them until the user confirms you have reached a shared understanding.
