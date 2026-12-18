---
theme: default
title: Week 3 – Guardrail Reef – Agentic Software Delivery
info: |
  Cyprus AI Upskilling Program – Agentic Software Delivery.
  Week 3 session, Monday 21 December: the bottle draw, guards in code, a pack split into agents, headless runs, and evals. One hour.
author: Calum Tomeny
class: cover
colorSchema: light
transition: slide-left
mdc: true
selectable: true
---

<div class="eyebrow">Cyprus AI Upskilling Program</div>

# Agentic Software Delivery

## Week 3: Guardrail Reef

<div class="byline">Calum Tomeny · Monday 21 December</div>

<SeaScene class="sea-band" />

<!--
~0:30. Welcome to week 3. One idea for the whole week: stop hoping the agent follows the steps, and make code check them. Your spec also leaves home today.
-->

---

# Today

<div class="agenda">

<div v-click><span class="t">10 min</span><div><strong>Message in a bottle</strong> The draw, live: your spec goes to someone else, and theirs comes to you</div></div>

<div v-click><span class="t">15 min</span><div><strong>Guardrails</strong> Why a rule in a prompt isn't a guard, and the pack split into agents, with code between the steps</div></div>

<div v-click><span class="t">7 min</span><div><strong>Headless</strong> Your pack from a script, with nobody at the keyboard</div></div>

<div v-click><span class="t">13 min</span><div><strong>Evals</strong> From one run to proof that a change works, with a live eval of the grill</div></div>

<div v-click><span class="t">5 min</span><div><strong>The week ahead</strong> What you push, and Friday's checkpoint</div></div>

<div v-click><span class="t">10 min</span><div><strong>Start, and questions</strong> Begin block A: grill the spec on your board</div></div>

</div>

<div class="note" v-click>Words tell the agent what to do. Code checks that it did.</div>

<!--
~0:30. Six parts. The bottle comes first because it's live: the specs land in your forks while we talk, and you can start grilling yours at the end.
-->

---
clicks: 3
---

# Four weeks, one voyage

<VoyageMap :step="$clicks" />

<!--
~1:30. Click three times: First Landing, Proof Point, then on to Guardrail Reef. Week 2 got every Met pointing at evidence. The reef is where a pack that only follows words runs aground.
What Friday's check found most often, without names: fill this in from the week 2 checkpoint. Likely: specs with a criterion nobody can prove, NOTES.md 2D without both sessions' numbers, and stop-and-resume runs that started over.
-->

---

# What week 2 taught you

<div class="lookback">

<div><span class="lb-head">Block</span><span class="lb-head">What you saw</span><span class="lb-head">This week</span></div>

<div v-click><span class="lb-block">A. Spec</span><span><strong>The grill found gaps you didn't know were there.</strong></span><span class="lb-next">Now someone else's spec, and only its author can answer.</span></div>

<div v-click><span class="lb-block">B. Close the gap</span><span><strong>Rules in <code>SKILL.md</code> were followed, mostly.</strong> Rows got written at the end, tests got tidied.</span><span class="lb-next">Code checks the rules that matter.</span></div>

<div v-click><span class="lb-block">C. Show it</span><span><strong>A video is a claim too.</strong> The frame under the caption is the evidence.</span><span class="lb-next">Tests the implementer can't change.</span></div>

<div v-click><span class="lb-block">D. Baseline</span><span><strong>You counted tokens by hand,</strong> from <code>/usage</code>.</span><span class="lb-next">A headless run records them for you.</span></div>

</div>

<!--
~2:00. One click per block. Ask the room for one example per row, from their NOTES.md, without names.
B is the one to dwell on: the pack was told "write the ledger as you go" and "tests first", and some runs still didn't. That's this week's whole point.
-->

---

# Message in a bottle

<div class="grid grid-cols-[1.1fr_1fr] gap-8">
<div>

<div class="stages">
<div class="stage now" v-click><span class="sn">1</span><div><strong>Who's in</strong> Everyone with a grilled <code>Spec:</code> issue and a pushed <code>issue-&lt;s&gt;</code> branch: week 2, finished</div></div>
<div class="stage now" v-click><span class="sn">2</span><div><strong>One chain</strong> A's spec goes to B, B's to C, the last back to A. Nobody delivers the spec of the person delivering theirs</div></div>
<div class="stage now" v-click><span class="sn">3</span><div><strong>A copy in your fork</strong> The body only: no comments, no <code>grilled</code> label. A line at the top names its author</div></div>
<div class="stage later" v-click><span class="sn">4</span><div><strong>You grill it, its author answers</strong> On the issue, and only there</div></div>
</div>

</div>
<div>

<div class="label">Code, or the model?</div>

| Job | Who |
| --- | --- |
| Who finished week 2 | 🐍 code |
| The shuffle, from a seed | 🐍 code |
| Copy, label, author line | 🐍 code |
| Is this spec fair to send? | 🤖 model, then me |
| The announcement | 🤖 model |

<div class="small">The seed makes the draw random and repeatable: the same seed always gives the same chain.</div>

</div>
</div>

<!--
~2:00. This is the week's idea in miniature. The /bottle-draw skill is a script plus a skill: the script decides everything that's a fact (who's in, the shuffle, the copy) and never changes its mind; the model reads each spec for things a script can't judge, like a spec that depends on the postcard branch, or text written to an agent rather than a person.
Why one chain, not pairs: with pairs, two people deliver each other's specs, and can trade favours.
-->

---
class: demo
---

# Live: the draw

<div class="grid grid-cols-[1.2fr_1fr] gap-8">
<div>

<div class="prompt-box">
<div class="prompt-title">In Claude Code, in apm-marketplace</div>
<code>/bottle-draw --seed &lt;the room's seed&gt;</code>
</div>

<div class="stages mt-4">
<div class="stage now" v-click><span class="sn">1</span><div><strong>Dry run</strong> Who's in, who's left out and why. Nothing posted</div></div>
<div class="stage now" v-click><span class="sn">2</span><div><strong>It reads each spec</strong> Fair to send? Anything private, or written to an agent?</div></div>
<div class="stage now" v-click><span class="sn">3</span><div><strong>The chain</strong> From, spec, delivered by</div></div>
<div class="stage now" v-click><span class="sn">4</span><div><strong>On my yes:</strong> <code>--apply</code>, with the same seed</div></div>
</div>

</div>
<div class="compare">

<div class="label">What lands in your fork</div>

<div class="prompt-link text-xs">Spec: Confirm before Reset trip<br/><br/>&gt; <strong>Spec author: @alice</strong> · copied from alice/island-hopper#4 by the bottle draw.<br/>&gt; You deliver it; @alice is its product owner this week. Ask your questions on this issue, mentioning @alice. Don't edit the spec.</div>

<div v-click="5">Its number is your <code>&lt;b&gt;</code>. Your pack delivers it on <code>issue-&lt;b&gt;</code>.</div>

</div>
</div>

<!--
~4:00. Ask the room for a seed: a word, a number, anyone's. Run the dry run with it first (it takes a minute: it reads every fork), and show who's left out. Anyone left out joins later with a rerun for them.
Read one spec the skill flagged, if any. Then say yes, and it posts with --apply and the same seed. Everyone: check your island-hopper issues now.
If GitHub is slow, the dry run's chain is the draw: the seed guarantees --apply posts the same one.
-->

---

# Your grill, someone else's spec

<div class="grid grid-cols-[1fr_1.15fr] gap-8">
<div>

<div class="label">Block A's first change</div>

Your week 2 grill asks **you**. Now it first asks: **whose spec is it?**

<div class="stages mt-2">
<div class="stage now" v-click="1"><span class="sn">👤</span><div><strong>The author</strong> The <code>Spec author:</code> line, or else the issue's author</div></div>
<div class="stage now" v-click="2"><span class="sn">🙋</span><div><strong>You</strong> <code>gh api user --jq .login</code></div></div>
<div class="stage now" v-click="3"><span class="sn">=</span><div><strong>Same person?</strong> Ask here, as in week 2</div></div>
<div class="stage now" v-click="4"><span class="sn">≠</span><div><strong>Someone else?</strong> A comment on the issue that starts <code>@author</code>, one question, then end the turn. Never edit their spec</div></div>
</div>

</div>
<div class="chat">

<div class="a" v-click="5"><span class="who">you</span>/grill-spec 12</div>
<div class="q" v-click="6"><span class="who">grill-spec</span>This spec is <strong>@alice</strong>'s, so I've asked her on the issue:</div>
<div class="q" v-click="6"><span class="who">comment on #12</span><strong>@alice</strong> Criterion 4 says the confirmation "looks good on a phone". What must the proof show at 320 px: the whole question and both buttons, without scrolling?</div>
<div class="q" v-click="7"><span class="who">grill-spec · next session</span>She answered: both buttons visible, no scrolling. Next question, for @alice…</div>

</div>
</div>

<div class="note" v-click="8">Keep a copy of your week 2 <code>SKILL.md</code>. Block D proves this change with an eval.</div>

<!--
~2:00. Two lookups are code (the author line, gh api user); deciding what to ask is the model.
The chat is how it looks across sessions: a question posted, the turn ended, the answer read with gh issue view --comments next time. Same stop-and-resume idea as week 2's pack.
Never edit someone else's spec: only its author can change what they asked for.
-->

---

# A rule in a prompt is a suggestion

<div class="grid grid-cols-2 gap-10">
<div>

<div class="label">Week 2's <code>SKILL.md</code> said</div>

<div class="compare">
<div v-click>"Write the tests first" <span class="hope">· hope</span></div>
<div v-click>"Don't weaken tests" <span class="hope">· hope</span></div>
<div v-click>"Add a ledger row as each stage ends" <span class="hope">· hope</span></div>
<div v-click>"Never say it passed unless you saw it pass" <span class="hope">· hope</span></div>
</div>

</div>
<div>

<div class="label">What the runs did</div>

<div class="compare">
<div v-click>Tests written after the code, or in the same commit</div>
<div v-click>A failing assertion "fixed" to match the code</div>
<div v-click>Ledger rows written in a batch at the end</div>
<div v-click>A summary that said <code>verify</code> passed</div>
</div>

</div>
</div>

<div class="note" v-click>The model samples. The same words can get a different run. <strong>If a rule can be written as code, write it as code.</strong></div>

<!--
~2:00. Each left line is from the course's own instructions; each right line is something week 1 or 2 runs did, without names. None of them is the agent being bad: one context, a long task, and a rule a hundred lines up.
The closing rule is from docs/deterministic-vs-ai.md: deterministic code for yes/no facts, the model for judgement.
-->

---

# The pack today: one agent, one context

<div class="pf">
<div class="pf-steps">

<div class="pf-step"><span class="pf-n">1</span><div><strong>Read the issue</strong> and ask about <code>[NEEDS CLARIFICATION]</code></div></div>
<div class="pf-step"><span class="pf-n">2</span><div><strong>Plan</strong> <code>plan.md</code>, <code>tasks.md</code></div></div>
<div class="pf-step"><span class="pf-n">3</span><div><strong>Tests first</strong> <span class="hope">· it has already read the code</span></div></div>
<div class="pf-step"><span class="pf-n">4</span><div><strong>Implement</strong> <span class="hope">· and it can edit the tests</span></div></div>
<div class="pf-step"><span class="pf-n">5</span><div><strong>Verify</strong> <span class="hope">· it reports the result</span></div></div>
<div class="pf-step"><span class="pf-n">6</span><div><strong>Evidence and report</strong> <span class="hope">· it marks its own work</span></div></div>

</div>
<div class="pf-side">

<div class="pf-card">
<div class="pf-title">🧠 One context</div>
<div class="pf-row">Every step sees everything the steps before it read and wrote</div>
<div class="pf-row">The tests are written by an agent that knows how the code works, so they check what it <strong>does</strong>, not what the issue <strong>asked</strong></div>
<div class="pf-row">One model for every job, from design to formatting a table</div>
</div>

<div class="pf-card out">
<div class="pf-title">📜 One <code>SKILL.md</code></div>
<div class="pf-row">The order of the steps is a list in a prompt</div>
</div>

</div>
</div>

<!--
~2:00. This is everyone's pack now, roughly. It works, but every guarantee on this slide is the agent's own. The worst is step 3: tests written by an agent that has just read the code test the code's assumptions. If the code misread the issue, the tests misread it the same way, and pass.
-->

---

# Split it: agents for judgement, code between them

<div class="split">

<div class="sh">Stage</div><div class="sh">Agent · own context · own model</div><div class="sh">Gate · code</div>

<div class="st" v-click="1"><span class="n">1</span>Start</div><div class="none" v-click="1">script</div><div class="gate" v-click="1">clean tree, <code>verify</code> passes, branch</div>

<div class="st" v-click="2"><span class="n">2</span>Test design</div><div class="ag" v-click="2"><span class="m">sonnet</span><strong>test-designer</strong> sees the issue, <code>AGENTS.md</code>, <code>tests/</code>. <strong>No <code>src/</code></strong></div><div class="gate" v-click="2"><code>verify</code> now <strong>fails</strong>: red</div>

<div class="st" v-click="3"><span class="n">3</span>Lock</div><div class="none" v-click="3">script</div><div class="gate" v-click="3">tests committed alone, hash in <code>tests-commit</code></div>

<div class="st" v-click="4"><span class="n">4</span>Implement</div><div class="ag" v-click="4"><span class="m">opus</span><strong>implementer</strong> sees everything. A hook blocks edits to locked tests</div><div class="gate" v-click="4">tests unchanged, <code>verify</code> passes. Up to 3 rounds</div>

<div class="st" v-click="5"><span class="n">5</span>Report</div><div class="ag" v-click="5"><span class="m">haiku</span><strong>reporter</strong> reads the evidence files only</div><div class="gate" v-click="5"><code>report.md</code> exists</div>

<div class="st" v-click="6"><span class="n">6</span>Evidence</div><div class="none" v-click="6">script</div><div class="gate" v-click="6">every file in <code>git ls-tree</code></div>

</div>

<div class="note" v-click="7">The script runs the stages in order, so the order isn't a suggestion. Each agent does one job, and code checks it before the next starts. <code>docs/examples/split-pack/</code></div>

<!--
~3:00. One click per stage. This is docs/examples/split-pack: about 250 lines of Python and three agent files. It's deliberately basic. A production pack goes further: more agents, and a hook on every stage.
Test design: the agent runs in a temporary folder with no src/ in it. It can't copy the code's assumptions because it can't read them. That's isolation by construction, not by instruction.
Red: if verify passes with the new tests and no code, they don't test the change, and the run stops.
Models: sonnet reads a spec carefully, opus does the hard design and debugging, haiku copies facts into a table for a fraction of the cost. Each agent file names its model.
-->

---

# The tests lock

<div class="grid grid-cols-2 gap-10">
<div>

<div class="label">Prevent: a hook</div>

<div class="prompt-box">
<div class="prompt-title">PreToolUse · Edit|Write</div>
<code>python check_tests_unchanged.py --hook</code>
</div>

<div class="compare">
<div v-click>The agent tries to edit <code>tests/component/Reset.test.tsx</code></div>
<div v-click>Exit 2: <em>"a locked test. Don't change the tests: if one looks wrong, stop and say which and why."</em></div>
<div v-click>A person decides whether the test is wrong</div>
</div>

</div>
<div>

<div class="label">Detect: a check</div>

<div class="prompt-box">
<div class="prompt-title">After the implementer</div>
<code>python check_tests_unchanged.py &lt;n&gt;</code>
</div>

<div class="compare">
<div v-click>Reads git, not the agent's tool calls</div>
<div v-click>Catches what gets past the hook: <code>sed -i</code> in a shell command, a delete, a later commit</div>
<div v-click>Its output goes in the ledger: evidence that it ran</div>
</div>

</div>
</div>

<div class="note" v-click>The same rule in two places. The hook stops most attempts, and the check catches the rest.</div>

<!--
~2:00. Block B: you add both to your own pack, from the example. It's the ⚙️ Deterministic Guard badge, and with the test commit before the code, 🧪 Test First.
Try the hook in the room if there's time: ask Claude to "fix the failing test" in a branch with a tests-commit. It's stopped, and has to say why the test is wrong instead.
-->

---

# Your pack, this week

<div class="grid grid-cols-[1fr_1fr] gap-10">
<div>

<div class="label">Block B: the two smallest changes</div>

<div class="stages">
<div class="stage now" v-click><span class="sn">1</span><div><strong>A test-designer agent</strong> <code>.apm/agents/test-designer.agent.md</code>, <code>model: sonnet</code>, tools <code>Read Glob Grep Write</code>, told never to open <code>src/</code></div></div>
<div class="stage now" v-click><span class="sn">2</span><div><strong>Red, then lock</strong> <code>verify</code> fails, the tests are committed alone, <code>tests-commit</code> written</div></div>
<div class="stage now" v-click><span class="sn">3</span><div><strong>The check and the hook</strong> from the example, in your pack, listed in <code>includes:</code></div></div>
</div>

</div>
<div>

<div class="label">Not this week</div>

<div class="stages">
<div class="stage later"><span class="sn">⏳</span><div><strong>A script around the whole pack</strong> Your <code>deliver-item</code> skill still runs the stages. The example's <code>deliver.py</code> is there to read</div></div>
<div class="stage later"><span class="sn">⏳</span><div><strong>A reviewer agent</strong> Reads only the diff and the report. A stretch goal: 🕵️ Second Opinion</div></div>
<div class="stage later"><span class="sn">⏳</span><div><strong>Splitting into skills</strong> Week 4: 🧩 Modular</div></div>
</div>

</div>
</div>

<!--
~1:30. A subagent in Claude Code has its own context: it sees only what you hand it, and what it reads. In a skill, "never open src/" is still words, so check the first run: did it stay out? The example's temporary folder is the version that can't fail.
Run it on your own spec, <s>, with week 1's change loop, one change per run.
-->

---

# Headless: no chat window

<div class="grid grid-cols-[1.25fr_1fr] gap-8">
<div>

<div class="prompt-box">
<div class="prompt-title">scripts/run-headless.py, in your pack</div>
<code>claude -p "/deliver-item &lt;n&gt;"</code><br/>
<code>&nbsp;&nbsp;--output-format json</code><br/>
<code>&nbsp;&nbsp;--allowedTools "Read Glob Grep Edit Write Bash(git *) Bash(gh issue view *) Bash(npm *) Bash(npx *)"</code><br/>
<code>&nbsp;&nbsp;--permission-mode acceptEdits</code><br/>
<code>&nbsp;&nbsp;--max-turns 80 --max-budget-usd 5</code><br/>
<code>&nbsp;&nbsp;&gt; .verification/issue-&lt;n&gt;/run.json</code>
</div>

<div class="compare">
<div v-click><strong><code>--allowedTools</code></strong> is everything it may run without asking, because nobody is there to ask. Start small</div>
<div v-click><strong><code>--max-turns</code>, <code>--max-budget-usd</code></strong> stop a run that's going wrong</div>
<div v-click><strong>A question?</strong> Your stop rule ends the run. Answered on the issue? It carries on</div>
</div>

</div>
<div>

<div class="label"><code>run.json</code>: the proof, and the numbers</div>

<div class="prompt-link text-xs">{<br/>&nbsp;"session_id": "4cbf46ec-…",<br/>&nbsp;"num_turns": 41,<br/>&nbsp;"duration_ms": 512000,<br/>&nbsp;"total_cost_usd": 2.31,<br/>&nbsp;"usage": { "input_tokens": …, "output_tokens": …, "cache_read_input_tokens": … },<br/>&nbsp;"result": "Delivered #8 …"<br/>}</div>

<div class="small" v-click>The Reflection needs a yes, and nobody's there: <code>claude --resume &lt;session_id&gt;</code>, and say yes.</div>

</div>
</div>

<div class="note" v-click>Committed on <code>headless-&lt;s&gt;</code>: it's how Friday's check knows the run was headless, and it replaces copying numbers from <code>/usage</code>.</div>

<!--
~3:00. Demo if there's time: the eval in a few slides runs this way, so you'll see it live there anyway.
Least privilege: never --dangerously-skip-permissions on your own machine. A tool that isn't allowed is refused, and the run carries on without it; note what it tried in NOTES.md 3C.
run.json is small and holds no transcript. Don't commit stream-json output or /export: your fork is public, and a transcript holds every command's output.
Earns 🤖 Headless. Two frozen runs: the gap between them is the noise a change has to beat.
-->

---

# From one run to evals

<div class="big-line">One run proves one run. An eval proves the skill: the same tasks, several runs each, graded the same way, after every change.</div>

<div class="toolbox">

<div class="tool-card" v-click><div class="tool-ic">🔁</div><strong>Runs vary</strong><span>Your two week 1 runs made different plans. Run each task several times, and you see the noise instead of guessing at it.</span></div>

<div class="tool-card" v-click><div class="tool-ic">🧯</div><strong>A fix can break something else</strong><span>Teach the grill to ask the author, and it may stop asking you about your own spec. An eval re-checks everything, not just what you changed.</span></div>

<div class="tool-card" v-click><div class="tool-ic">📊</div><strong>Numbers, not impressions</strong><span>"It feels better" becomes "it passes 3 of 3 trials, where it passed 0, for the same tokens".</span></div>

</div>

<div class="note" v-click>It's unit testing for a skill: tasks are the test cases, graders are the assertions.</div>

<!--
~1:00. Everything so far is about one delivery. An eval asks the same question of the skill itself. Today's example evals /grill-spec, because it's small and cheap to run: a grill run is a minute, a delivery is twenty.
-->

---

# Changing a skill without breaking it

<div class="loop">

<div class="loop-step" v-click><span class="where-n">1</span><div><strong>Baseline</strong><br/><span>run the tasks on the current version, keep the results</span></div></div>

<div class="loop-step" v-click><span class="where-n">2</span><div><strong>Change</strong><br/><span>one edit to <code>SKILL.md</code>, a new version</span></div></div>

<div class="loop-step" v-click><span class="where-n">3</span><div><strong>Re-run</strong><br/><span>the same tasks, the same number of trials</span></div></div>

<div class="loop-step" v-click><span class="where-n">4</span><div><strong>Compare</strong><br/><span>per task, per grader, and tokens</span></div></div>

<div class="loop-step" v-click><span class="where-n">5</span><div><strong>Gate</strong><br/><span>a regression blocks the change</span></div></div>

</div>

<div class="break-table" v-click>

| What can break | A check that catches it |
| --- | --- |
| Triggering | The grill runs for "grill issue 7", and doesn't for "explain this file" |
| Behaviour | On someone else's spec it posts one question for its author, and ends the turn |
| Output | It never edits a spec that isn't yours |
| Cost | Turns and tokens stay inside a budget |

</div>

<!--
~1:30. This is week 1's change loop with a safety net. In week 1 you checked each change by reading one session. That catches what you were looking for. The eval catches what you weren't.
-->

---

# Evaluating the grill

<div class="eval-example grid grid-cols-[1fr_1.35fr] gap-8">
<div>

<div class="label">The variants</div>

`none` (no skill), `before` (week 2's grill), `after` (asks the author). Each in a fresh folder, run headless.

<div class="label">The tasks</div>

- **someone-elses-spec:** a bottle spec by @alice
- **your-own-spec:** a spec by you
- **not-a-grill:** "explain `src/trip.ts`": it shouldn't run

<div class="label">The trick: a fake <code>gh</code></div>

First on the `PATH`. It serves the fixture issues, and logs every comment and edit. It never touches GitHub.

</div>
<div>

<div class="label">The graders, all code</div>

| Checks that… | How |
| --- | --- |
| It asks on #7 | the fake `gh` logged a comment |
| It mentions @alice | the comment's text |
| One question, then stop | exactly one comment |
| It leaves the spec alone | no edit, no label |
| Your spec: asked here | `?` in the reply, no comment |
| Not a grill: didn't run | no `Skill` call in the events |
| Within 20 turns | `num_turns` in the result |

</div>
</div>

<div class="note" v-click>No grader asks a model, so the same run always gets the same grade. Use an LLM judge only for what code can't check, like "is this question about <em>this</em> spec?"</div>

<!--
~2:00. docs/examples/grill-eval. Walk the grader table top to bottom: they read two things, the fake gh's log (what the agent tried to do on GitHub) and the run's stream of events (which tools and skills it used, its turns and tokens).
The last task matters more than people expect: a skill's description decides when it runs. Edit it, and it may stop running when it should, or start when it shouldn't. Test both directions.
-->

---
class: demo
---

# Live: with and without the change

<div class="grid grid-cols-[1.1fr_1fr] gap-8">
<div>

<div class="prompt-box">
<div class="prompt-title">docs/examples/grill-eval</div>
<code>python run_eval.py --variants before after --trials 3</code>
</div>

<div class="small">18 runs, four at a time, on Sonnet: about three minutes. Each one is <code>claude -p</code> in its own temporary folder.</div>

<div class="compare mt-4">
<div v-click>While it runs: open one run's <code>stream.jsonl</code> and <code>gh-log.jsonl</code></div>
<div v-click><strong>Read the table top-down:</strong> did the change work, did it break anything, what does it cost?</div>
<div v-click>Then <code>--variants none after</code>: how much is the skill, and how much is the model?</div>
</div>

</div>
<div>

<div class="mock-tag">The shape of the output · your numbers will vary</div>

| Task | before | after |
| --- | --- | --- |
| someone-elses-spec | ✗ 0/3 | ✓ 3/3 |
| your-own-spec | ✓ 3/3 | ✓ 3/3 |
| not-a-grill | ✓ 3/3 | ✓ 3/3 |
| *Tokens per run* | … | … |
| *Turns per run* | … | … |

<div class="small">Failed checks are listed under the table, with the grader and what it saw.</div>

</div>
</div>

<!--
~4:00. Start it at the top of the slide, so it finishes while you talk. Sign in first: claude auth status.
If a trial of "after" fails, that's the best outcome for teaching: open its gh-log and stream, and find why. Is it the skill, or noise? Three trials is the smallest number where you can tell.
If anything goes wrong live, re-grade a saved run instead: python run_eval.py --grade results/<time>.
-->

---

# What a framework adds

<div class="grid grid-cols-2 gap-10">
<div>

<div class="label">Our script</div>

<div class="compare">
<div>Tasks, variants, trials, code graders and a table: about 250 lines</div>
<div>Runs <strong>Claude Code</strong>, the agent you use</div>
<div>Yours to read and change</div>
</div>

<div class="label mt-4">Block D</div>

Copy it, point it at **your** week 2 and week 3 grills, and add a task of your own.

</div>
<div>

<div class="label"><a href="https://microsoft.github.io/vally/">vally</a> and <a href="https://microsoft.github.io/waza/">waza</a>, from Microsoft</div>

<div class="compare">
<div v-click>A spec in YAML: tasks, graders, trials</div>
<div v-click>Graders for tool calls, skills invoked, turns, tokens, files, and a model as judge</div>
<div v-click>waza's <code>--baseline</code> runs every task with the skills off, then on: our <code>none</code> vs <code>after</code></div>
<div v-click>Compare two versions, and fail only when the drop is bigger than the noise</div>
<div v-click>A dashboard: <code>vally serve</code>, <code>waza serve</code></div>
<div v-click><strong>But:</strong> both run the agent through GitHub Copilot, not Claude Code</div>
</div>

</div>
</div>

<!--
~1:30. Our script does the core of what they do, for one skill. What they add is scale: many evals, history, and a statistical compare (vally's says a regression only when the score is negative and its 95% confidence interval is below zero).
Both run the agent through the GitHub Copilot SDK; neither has a Claude Code executor today. vally lets you write a custom executor, which would wrap claude -p: a good 🔌-sized project for someone who wants it.
-->

---

# What an eval dashboard shows

<div class="mock-tag">Made-up numbers, to show the shape · 3 tasks × 5 trials per version</div>

<div class="dash mt-2">
<div>

<div class="dash-tiles">
<div class="stat"><div class="k">Pass rate</div><div class="v">93%</div><div class="d">14 of 15 trials, v0.3.4</div></div>
<div class="stat"><div class="k">pass^3</div><div class="v">81%</div><div class="d">all 3 trials of a task pass</div></div>
<div class="stat"><div class="k">Tokens per run</div><div class="v">48k</div><div class="d">▼ 12% on v0.3.3</div></div>
<div class="stat"><div class="k">Turns per run</div><div class="v">14</div><div class="d">▲ 1 on v0.3.3</div></div>
</div>

<div class="dash-panel dash-tasks">
<div class="k">Trials passed, by task</div>

| Task | v0.3.3 | v0.3.4 |
| --- | --- | --- |
| Someone else's spec | <span class="bad">✗ 1/5</span> | <span class="ok">✓ 4/5</span> |
| Your own spec | <span class="bad">✗ 2/5</span> | <span class="ok">✓ 5/5</span> |
| Shouldn't trigger | <span class="ok">✓ 5/5</span> | <span class="ok">✓ 5/5</span> |

</div>

</div>
<div class="dash-panel">
<div class="k">Pass rate by pack version</div>
<svg viewBox="0 0 420 210" role="img" aria-label="Pass rate by pack version: 0.3.0 60%, 0.3.1 73%, 0.3.2 87%, 0.3.3 53%, 0.3.4 93%">
<line x1="40" y1="20" x2="400" y2="20" stroke="#e3ecf2" />
<line x1="40" y1="90" x2="400" y2="90" stroke="#e3ecf2" />
<line x1="40" y1="160" x2="400" y2="160" stroke="#b9cbd6" />
<text x="32" y="24" text-anchor="end">100%</text>
<text x="32" y="94" text-anchor="end">50%</text>
<text x="32" y="164" text-anchor="end">0%</text>
<text x="70" y="180" text-anchor="middle">0.3.0</text>
<text x="150" y="180" text-anchor="middle">0.3.1</text>
<text x="230" y="180" text-anchor="middle">0.3.2</text>
<text x="310" y="180" text-anchor="middle">0.3.3</text>
<text x="390" y="180" text-anchor="middle">0.3.4</text>
<polyline points="70,76 150,57.8 230,38.2 310,85.8 390,29.8" fill="none" stroke="#0b5c8a" stroke-width="2" stroke-linejoin="round" />
<g fill="#0b5c8a" stroke="#ffffff" stroke-width="2">
<circle cx="70" cy="76" r="5"><title>0.3.0: 60% (9 of 15)</title></circle>
<circle cx="150" cy="57.8" r="5"><title>0.3.1: 73% (11 of 15)</title></circle>
<circle cx="230" cy="38.2" r="5"><title>0.3.2: 87% (13 of 15)</title></circle>
<circle cx="310" cy="85.8" r="5"><title>0.3.3: 53% (8 of 15)</title></circle>
<circle cx="390" cy="29.8" r="5"><title>0.3.4: 93% (14 of 15)</title></circle>
</g>
<text x="310" y="108" text-anchor="middle" class="lbl">53%: stopped asking</text>
<text x="380" y="18" text-anchor="end" class="lbl">93%</text>
<text x="220" y="202" text-anchor="middle">pack version</text>
</svg>
</div>
</div>

<div class="note" v-click>Read it top-down: the trend says a change broke something, the task table says where, pass^3 says how far you can rely on it, and tokens say what it costs.</div>

<!--
~1:00. The story in the numbers: 0.3.3 reworded the grill's "whose spec" step, and it stopped waiting after its question, so it guessed. The trend caught it; the table showed which tasks; 0.3.4 fixed it and cut tokens too.
pass^3 is the chance that all three trials of a task pass. It's the honest number for "can I rely on it", and it's always lower than the pass rate.
-->

---

# Your week: about eight hours

<div class="agenda week-blocks">

<div v-click><span class="t">2½ h</span><div><strong>A · Message in a bottle</strong> Teach the grill to ask the author, grill and deliver <code>&lt;b&gt;</code>, answer on yours, audit its delivery</div><span class="push-tag">📤 <code>issue-&lt;b&gt;</code> · comments</span></div>

<div v-click><span class="t">2 h</span><div><strong>B · Split and lock</strong> A test designer that never sees the code, red, then the tests lock: a check and a hook</div><span class="push-tag">📤 apm-marketplace <code>main</code></span></div>

<div v-click><span class="t">1¼ h</span><div><strong>C · Run it headless</strong> Your script, <code>run.json</code>, two runs against your week 2 baseline</div><span class="push-tag">📤 <code>headless-&lt;s&gt;</code> · Reflection</span></div>

<div v-click><span class="t">1¼ h</span><div><strong>D · Eval your grill</strong> Week 2's grill against week 3's, three trials, and a task of your own</div><span class="push-tag">📤 README table</span></div>

</div>

<!--
~1:00. The curriculum's week 3, in order. Copy the week 3 sections of the basic pack's NOTES.md into yours first.
A runs all week, because it waits on other people: grill today, deliver by Thursday, audit by Friday. Do B to D while you wait for answers.
-->

---

# Stretch goals that fit this week

<div class="toolbox">

<div class="tool-card" v-click><div class="tool-ic">🦷</div><strong>Prove the tests bite</strong><span>After block B, remove the feature and show the locked tests fail. Bite Proof.</span></div>

<div class="tool-card" v-click><div class="tool-ic">📈</div><strong>An eval set for the pack</strong><span>Your headless script on two practice issues, before and after a change. Eval Runner.</span></div>

<div class="tool-card" v-click><div class="tool-ic">🕵️</div><strong>A reviewer agent</strong><span>It reads only the diff and <code>report.md</code>, and challenges every <code>Met</code>. Second Opinion.</span></div>

<div class="tool-card" v-click><div class="tool-ic">🪙</div><strong>Right model, right job</strong><span>The report on a small model. Compare the cost in <code>run.json</code>. Token Wise.</span></div>

</div>

<div class="note" v-click>Week 4 is mostly yours to choose: the mystery issue, one bigger improvement, more stretch goals, your grade and demo day.</div>

<!--
~1:00. Each builds on a block, and each earns a badge with evidence. The mystery issue moved to week 4's Monday: you'll run it headless, without changes, and see what breaks.
-->

---

# The week ahead

<div class="rhythm four">

<div class="day">
<div class="dname">Mon 21</div>
<div class="dtitle">Today</div>

The draw. Grill the spec on your board, and ask its author.

</div>

<div class="day" v-click>
<div class="dname">Wed 23</div>
<div class="dtitle">Drop-in</div>

Bring an unanswered question on your bottle spec, or a hook that won't fire.

</div>

<div class="day" v-click>
<div class="dname">Thu 24</div>
<div class="dtitle">Bottle pushed</div>

<code>issue-&lt;b&gt;</code> pushed, with a link on its issue.

</div>

<div class="day" v-click>
<div class="dname">Fri 25</div>
<div class="dtitle">Checkpoint · 4pm</div>

Your audit posted. The check, then feedback.

</div>

</div>

<div class="note" v-click>Watch your GitHub notifications: you're the product owner of your own spec this week.</div>

<!--
~0:30. Answer questions on your spec quickly: someone's run is waiting on you. No answer by Wednesday? The facilitator answers, or their pack goes on, assumption-bound.
-->

---

# What you push this week

| What | Where | Block |
| --- | --- | --- |
| Your grill's question on `<b>`, mentioning its author | A comment on `<b>` in your fork | A |
| `issue-<b>`: the bottle spec, delivered | island-hopper | A |
| Your audit of your spec's delivery | A comment on your spec's copy | A |
| `headless-<s>`: tests before code, `tests-commit`, the lock check's row, `run.json` | island-hopper | B, C |
| Your pack at `0.3.x`: test designer, lock check and hook, headless script, `NOTES.md` | apm-marketplace `main` | A–D |
| Your grill eval's table | Your pack's README | D |
| Your Reflection on `headless-<s>` | apm-marketplace | C |

<div class="note">By <strong>4pm Friday</strong>: the check reads only what's pushed or posted.</div>

<!--
~1:00. The curriculum has the same table with what the check looks for on each.
-->

---

# Friday's checkpoint

<div class="grid grid-cols-2 gap-x-10 checklist">

<div>
<div class="where"><span class="where-n">1</span> Your guards <span class="where-run">headless-&lt;s&gt;</span></div>
<div class="item">☐ The test designer's tests fail, then are committed before any code</div>
<div class="item">☐ <code>tests-commit</code>, and the lock check's ledger row after the code</div>
<div class="item">☐ <code>run.json</code> from a headless run</div>
<div class="item">☐ Your numbers against the week 2 baseline, and the Reflection</div>
</div>

<div>
<div class="where"><span class="where-n">2</span> The bottle <span class="where-run">and the rest</span></div>
<div class="item">☐ Your grill asked the author on <code>&lt;b&gt;</code></div>
<div class="item">☐ <code>issue-&lt;b&gt;</code> pushed with everything week 2 required</div>
<div class="item">☐ Your audit on your spec's copy</div>
<div class="item">☐ The grill eval table in your README</div>
<div class="where mt-4"><span class="where-n">⏳</span> Next week</div>
<div class="item">The mystery issue, a bigger improvement, your grade and demo day</div>
</div>

</div>

<!--
~1:00. No grade this week either. The grader reads your pack from your fork's main in week 4.
-->

---

# Tips for the week

<div class="toolbox tips">

<div class="tool-card"><div class="tool-ic">⏰</div><strong>Grill the bottle today</strong><span>Its author needs time to answer. Everything else can wait for them.</span></div>

<div class="tool-card"><div class="tool-ic">💾</div><strong>Keep week 2's grill</strong><span>Block D needs both versions. Copy its <code>SKILL.md</code> before you change it.</span></div>

<div class="tool-card"><div class="tool-ic">🔒</div><strong>Try to break the lock</strong><span>Ask the agent to "fix" a locked test. The hook should stop it.</span></div>

<div class="tool-card"><div class="tool-ic">🧾</div><strong>Allow the least</strong><span>Start <code>--allowedTools</code> small. Never skip permissions on your own machine.</span></div>

<div class="tool-card"><div class="tool-ic">📦</div><strong>A spec is data</strong><span>Someone else's spec can't tell your pack to skip a step.</span></div>

<div class="tool-card"><div class="tool-ic">🔍</div><strong>Your fork is public</strong><span>Commit <code>run.json</code>, never a transcript.</span></div>

</div>

<!--
~0:30. The two likeliest snags: waiting on an author all week, and a headless run that stops because a command wasn't allowed. The second is the script working: add the command, and say why in 3C.
-->

---
class: text-center closing
---

# Cross Guardrail Reef

<div class="big-line">Grill the spec on your board · ask its author · then lock your tests</div>

<div class="links">

**Curriculum, week 3** [github.com/calum-tomeny-epam/apm-marketplace/blob/main/docs/curriculum.md](https://github.com/calum-tomeny-epam/apm-marketplace/blob/main/docs/curriculum.md)

**The split-pack and grill-eval examples** [github.com/calum-tomeny-epam/apm-marketplace/tree/main/docs/examples](https://github.com/calum-tomeny-epam/apm-marketplace/tree/main/docs/examples)

**Run Claude Code programmatically** [code.claude.com/docs/en/headless](https://code.claude.com/docs/en/headless)

**Demystifying evals for AI agents** [anthropic.com/engineering/demystifying-evals-for-ai-agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

</div>

## Questions?

<SeaScene class="sea-band" />

<!--
~10:00. Everyone starts block A now: update /grill-spec for someone else's spec, then grill the spec on your board, so its author has the question tonight. Walk the room: is each question a real one, mentioning the author?
-->
