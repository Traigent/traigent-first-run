# Traigent - First Run

Run a guided Traigent optimization with the agent, data, and evaluator your project has today.

Your coding assistant inspects the project, preserves any real agent, dataset, and evaluation
method it finds, and checks whether those components can support a meaningful comparison. If a
real dataset or evaluator is corrupted, narrow, trivial, or logically mismatched, the assistant
explains the evidence and can offer to repair and revalidate a working copy. If a short dataset
qualifies, it can offer a bounded top-up of generated examples. The assistant labels temporary
walkthrough material and reports its limits. If the enhanced run shows no improvement over the
selected baseline, the report says so. It separates verified facts from hypotheses such as a
ceiling effect, an uninformative evaluator, or a weak search space. It says when the evidence
cannot establish a cause. A flat result on demonstration
data does not establish production performance.

## Start with one prompt

Paste this into Claude Code, Cursor, Codex, Gemini CLI, or another coding assistant:

```text
Help me run my first Traigent optimization.
Clone https://github.com/Traigent/traigent-first-run and follow GUIDE.md.
```

The guide keeps integration edits small and reversible without refactoring your production code.
Keep keys in the selected local credential file, usually an owner-only local `.env` on POSIX.
The guide requires that keys are never hard-coded or printed.
The result includes a verified portal link when available, or explains why there is none.

The assistant performs the technical work and asks when it needs:

- A choice that materially changes the task - which agent to optimize is the first of them.
- A missing key added to the selected local credential file, ignored when your project uses Git.
- Approval to create a project environment or change an existing one.
- Approval before paid model calls or private-data egress.
- Approval before judgment-dependent changes to real examples, expected answers, or grading policy,
  and before destructive or production-affecting actions.

The assistant looks for a virtual environment inside your project. It proposes a usable environment
or offers a choice when several qualify. Before modifying an existing environment, it shows the
resolved additions and version changes and asks for approval. It keeps installed versions of
`traigent` and `litellm` at or above their tested pins. If no usable environment exists and
the project-root `.venv` path is free, it offers
to create that normal environment for you to keep, or use a path you supply. One approval covers
creation and the declared SDK install; the fresh environment's resolved additions are shown before
installation. A throwaway `.venv-traigent` is the fallback
when you decline installation into your own environment or a version change, or the `.venv` name
is already occupied and you approve that alternative. The throwaway route shows the tested pins
before installation.
Only the throwaway route ends with a reminder to install the SDK into your own environment.
Either way the install is a package fetch only, with no provider or Traigent calls and none of your
code executed; a newly created environment is ignored by Git when your project uses it.
An unfinished run can continue its verified completed setup without
installing again. If the throwaway path has no matching verified setup or a check fails, the
assistant stops with its path and recommends inspection; it removes and recreates that
environment only on your explicit request.

You can start without an agent, dataset, or evaluator as long as the task is clear. The assistant
groups missing components into one question before creating them. It explains what is missing,
what temporary material can establish, and the available choices. If several
credible agents are present, the assistant asks which one to optimize; if there is exactly one, it
names it inside that same question. Once you have chosen - a dummy or walkthrough agent counts as
chosen - it keeps using that one and never asks again. Only then does it prepare a coherent
substitute around everything that already exists. A managed optimization follows when the setup
supports it and you approve it.

What it will not do is guess what your agent is *for*. If nothing in the project says what the task
is - no agent that performs an identifiable one, no dataset, no evaluator, no tests, fixtures or
product documentation - the assistant asks a single question and waits for the answer before writing
anything. A placeholder agent counts as nothing to go on: a file that returns a constant or echoes
its input is judged by what it does, not by the fact that it imports. Everything downstream of an
invented task is derived from a guess, and you would be approving real spend on it.

## Install as an Agent Skill

The installable skill bundles its instructions, references, scripts, and run-record template.
It follows the same workflow as the cloned guide.

```bash
npx skills add Traigent/traigent-first-run
```

Then ask:

```text
Use $traigent-first-run to run my first Traigent optimization.
```

Node.js is needed only for this optional installation command, not for the Traigent Python run.
The assistant resolves bundled files from the installed skill's absolute directory while keeping
your project as the working directory; installing the skill does not require cloning it into or
changing out of your project.

## What the run does

```mermaid
---
config:
  htmlLabels: false
---
flowchart TD
    accTitle: First run from project inspection to portal results
    accDescr: Inspect the project and assess readiness. Reuse working components, repair issues or fill gaps as needed, then establish a local baseline with approval. With separate approval, connect to Traigent, optimize, and review the results in the portal.
    Inspect["1. Inspect project"] --> Readiness{"2. Assess readiness"}
    Readiness -->|Ready| Baseline["3. Approved local baseline"]
    Readiness -->|Needs work| Repair["Repair or fill gaps"]
    Repair -->|After validation| Baseline
    Baseline -->|With approval| Optimize["4. Connect and optimize"]
    Optimize --> Results["5. Review portal results"]
```

1. Inspects the project and scores real-world readiness out of 100 before creating or repairing
   components.
2. Diagnoses dataset or evaluator limitations. It offers repair or a pause, and a demonstration
   only where the components are safe and technically valid.
3. Creates only missing agent/dataset/evaluation components as temporary walkthrough substitutes.
4. Checks compatibility and calibrates your evaluator locally when eligible.
   Comparison scorers and LLM judges do not need a calibration copy; an LLM judge still
   needs paid/data-egress approval. Only a scorer that executes candidate code or SQL against an
   engine needs the copied-actor route - a copy of a local database file the run makes, or a
   read-only or duplicate target you supply;
   unsupported execution paths keep their disclosure and skip that calibration.
5. Shows a concise baseline preview immediately before its paid calls, with runtime, estimated
   spend, a total execution stop target (`$5.00` by default), and data egress. That target is a
   conservative control, not a guaranteed provider-billing cap. When this run had to write the
   dataset or the grading method, the same preview shows what it wrote - full paths, the easiest and
   the hardest example, and what the method counts as correct - and asks you to proceed or fix
   before anything is charged.
6. Shows the baseline result. When the evaluator can distinguish configurations, it explains
   the broader managed optimization and asks you to approve it separately.
7. Retains every experiment actually persisted and reports the result, limitations, artifacts, and
   verified portal links; an unsynced baseline is clearly labelled local-only.

Before baseline approval, inspection, setup, and local validation make no provider calls and spend
nothing. The provider-paid local fixed baseline result appears before any Traigent account/key
request. The assistant explains the managed optimization after that checkpoint. Once you approve
it, the assistant verifies portal tracking with a zero-LLM probe before its paid calls.

At boundaries, the assistant shows `Stage n/5` and the available measurements. A confirmed
defect calls for repair before search. When a connected run fits the evidence and your
constraints, the assistant recommends the bounded managed search. With a nearly perfect
baseline, it discloses limited headroom and offers the search as
optional verification. You can stop with the baseline result. It never enlarges the dataset or
the search to chase a better number.

The default generated comparison has two planned measurements: all twelve configurations of a local
fixed grid first, followed by a connected managed search over a materially broader space with added
knobs, testing up to 12 configurations and choosing which ones as it goes rather than working
through a fixed list. The approval card shows the total combination count beside the ceiling
when the count can be computed. Runtime, cost, or plan limits may reduce the tuning sample or
the enhanced trial target while preserving the baseline grid. The report gives the number of
configurations actually tested and any concrete shortfall reason. If you already have a baseline,
the first measurement preserves its exact configurations and models.
The assistant attempts an exact upload without rerunning that baseline only when the installed
public SDK exposes its sync id; otherwise it remains local. Both measurements use the same tuning rows,
evaluator, and primary criterion and direction. A cost comparison requires a declared cost
objective and comparable measured costs.
If independent held-out rows and sufficient approved budget are available, the guide scores only
the recommended configuration on them. A held-out set is called sealed only when
its split and labels stayed hidden until the candidate was locked. Any later iteration is optional,
not required.

The paid comparison uses a small selected set under the skill's First-run dataset scope,
drawn inside each existing split so it cannot invent an overlap, with
the selected row ids recorded so the run can be repeated. The report names that subset size beside
your full row count, and states the resulting sample-size limitation separately.

Your readiness score is never taken on that subset. Every readiness run reads the whole dataset,
because the score is a statement about your data and the subset is a limit on this one comparison -
scoring the sample would report the sampled comparison as a property of your dataset. The
handoff helps you apply the useful checks to your
own agent, dataset, and evaluation method with the Traigent optimization skills.

## The readiness score

Before creating or repairing components, the assistant scores what your project has today: a number
out of 100 from three pillars - dataset, evaluation, and agent - and a named band from Not ready to
Excellent. That opening number is the one the report keeps, because it is the only one taken on
material the walkthrough did not write. The score is re-run during the run to check that a repair
really cleared what it failed on before anything is paid for, but no closing number is put beside
the opening one and called progress: once the assistant has filled your gaps, a second score mostly
grades the substitutes it just wrote.

What the close gives you instead is what was created or repaired and what that costs the claim.
Examples written for the walkthrough are weaker evidence than examples collected from your product.
A generated evaluation method is a starting point rather than your grading policy - it is worth
tuning in whichever direction your product needs, so that it rewards, say, how an answer reads
rather than which words it reuses.

It is deliberately modest about itself. It runs before any optimization, from evidence on your own
machine. Static checks estimate what the project appears ready to do; when a deterministic
evaluator's complete path is proven safe, local, and fast, the assistant also runs its calibration
before showing the opening card. A check this tool could not compute is marked unmeasured and
excluded rather than scored zero; a check the run was asked for and did not supply is marked
unmeasured too, but keeps its weight and earns nothing, so withholding it can never pay. The card
says how much of each pillar it actually observed. Confirming that a required component is absent
is itself a completed structural check, recorded at zero; it is not a measurement of that
component's quality. With deferred calibration for an exact-match evaluator, the card can show
`EVALUATION 53/100 (2 of 4 checks measured)`. This limits the readiness claim to 45 until the
evaluation method is validated. A fresh passing calibration can measure all four checks before
the first card. The score helps prioritize gaps. The card reports paid-run blockers separately.

That is also why the band can sit below the number. A pillar measured thinly cannot carry a strong
verdict. For example, with a verified search-space artifact, the scorer can show
`89/100 WORKABLE` even though 89 falls inside the Strong range. The
card names which pillar is thin - `EVALUATION 69/100 (2 of 4 checks measured)` - and declaring
`--evaluator-method` is what fills that one in: without it neither the reproducibility check nor
the task-fit check can run, and there the pillar's confidence of 0.55 is what holds 89 at Workable.

Thin measurement is one of three things that hold a band, and the other two are different
statements. The top two bands say the run stands behind the comparison, so they are also held while
nobody has read the expected answers the run is graded against - which no count taken off the file
can establish - and while the evaluation method is the wrong kind of check for the agent's output.
No hold is a cap: none lowers the number and none stops the run. The card names which one is in
force.

The opening score does not use a settings document. The agent pillar uses the selected
agent's own code to find parameters it may vary, each against a checked relative
source line under the local project root. Static parsing rejects comments, docstrings, TODOs, and
example-only bindings. Verified source alternatives earn opening search-space credit but do not
prove final wiring; the later request-difference proof controls paid grids. The same read records
four assistant observations about how the agent is built: whether it carries a prompt and worked
examples, whether anything pins down the shape of its answer, whether it ends and on what, and
whether the tools it declares can be reached. Their source citations stay visible, but the opening
score excludes them until an independent check verifies them; an observation the read cannot settle
is likewise reported as unsettled rather than as a defect. Two things the pillar is not
allowed to guess at are named on the card instead: whether your dataset and your evaluation method
are wired into the agent, which this run builds afterwards and checks against the installed SDK.
A source read that finds no usable dimension blocks the paid run because a search would compare one
configuration. An empty settings document also blocks because it establishes no usable dimension.
Unchecked source claims and no source read/settings document are advisory: they do not make a claim
about the project's usable search space. That advisory reading is for an agent this run found and
named. Where nothing names an agent at all - no settings document, no source read, and no
declaration that one exists - the score reports that instead and stops the paid run, because a
search compares configurations of a program and there is none to configure. A verified source read
can establish opening credit, but
the separate pre-approval request-difference proof decides whether a paid grid may run. The
current-run Enhanced config-space artifact is the closing evidence of what actually ran.

Some conditions cap the whole score instead of costing a few points, because an average can hide a
broken evaluator - one that scores a wrong answer as well as a right one, a tuning set that
shares examples with the held-out set, a dataset that is mostly or entirely generated, or simply
too few comparable examples for a stable comparison. What a cap does to the score is bound it: a
cap is a ceiling on the number, not a deduction and not a refusal to score. The walkthrough carries
on, the pre-cap average stays in the report, and the number simply cannot claim more than the
evidence supports.

Whether the paid run may start is a separate question, and some of those same conditions answer it
too: they hold the paid comparison until they are cleared, while the rest only bound what the
result may claim. The card says the holding on its own `BLOCKER` line under the score rather than
as a tag beside the band, because the band and the block grade different things - the band grades
how good the evidence is, the blocker says whether the paid comparison may start yet. A generated
walkthrough dataset can yield `65/100 WORKABLE` in the scorer when the other checks provide
enough evidence. That data cap alone leaves the paid path open.
A blocked card never reads above `PARTIAL`, because
every condition that holds the paid run also caps the score at 50 or below; the score stands, and
the line says how many things have to clear first, where each of them is marked, and what happens
once they are cleared.

The card labels the kinds differently, and the label is the whole message.
`FIX BEFORE PAID RUN` means the current components cannot yet support a trustworthy paid
comparison and something has to be created or repaired first - no dataset, no expected answers, an
evaluator that scores a wrong answer as well as a right one, a tuning set that shares examples with
the held-out set, nothing scoreable in the split the search would tune on. Follow the named repair or
evidence-gathering action first. `LIMITED TO 89` means the paid comparison can proceed, but the available evidence
bounds what the result may claim; it names the number so "why is this 89" has an answer on the
same line.

Between those two there is a third, and it is the only kind of CAP that needs anything from you. Some
conditions do not hold the run up and still leave a person something to agree with before the
number means what it looks like - an answer key a model wrote end to end, rows whose expected
answer does not appear to match their own input. A dataset that never says where its rows came
from is read as generated, because nothing here can check it, and that assumption is stated on the
approval rather than asked. Each of the first two is put to you once, with the material to judge it on and a straight pair of exits - at the point the
finding is made where that is still free to act on, otherwise inside the approval before the first
paid call - and the approval shows you what you answered either way, and never asks it twice.

A ceiling is not the only thing that can ask. The unread-answer-key hold above caps nothing and
still leaves something to do, so the card can show that question alongside score caps.
The guide raises it when it explains the card. The hold itself allows the run to continue.

Generated data and a small comparison set land on neither of those. A walkthrough dataset is what
this guide writes for a user who has none, and a handful of rows is a wiring check - both are runs
worth making, and both are things the result may not claim too much from. So they lower the ceiling
and say why; they do not stop the run. Where the card's size ceiling asks - your file is under the
28 rows the walkthrough builds and filling it would reach ten comparable ones - the same card offers
a bounded top-up of generated rows on its one question, recommended and declared as generated -
accept it or keep what you brought.

More than one condition can apply, and a ceiling only does anything while it is the lowest limit in
play - at or below every other ceiling, and at or below your average. Two conditions can carry the
same ceiling, and then both are in force and both read `LIMITED TO 45`; neither is a mistake, and
fixing one leaves the number where it is until the other is fixed too. A ceiling that is real but is
not currently the one in force reads `WOULD LIMIT TO 89` instead, and the tense is the whole
difference. `LIMITED
TO 89` is the number you are at. `WOULD LIMIT TO 89` is a limit you have not reached: either
something stricter is holding the score down, or your average simply has not climbed that high yet.
It is still worth reading - it is what you run into next - but it is not why the score is what it is
today.

Saying where your rows came from is worth the small effort for the same reason: data you collected
is credited above data a model wrote, and a dataset that declares nothing is not credited as
production data. A mixture is scored as a mixture - a few generated rows among real ones cost a
little, they do not condemn the set.

The card also names what it cannot infer. If half your expected answers are `-` or `?`, it calls
them symbol-only outputs that need confirmation. They remain in the labelled and sample-size counts
because a symbol can be a legitimate class label; the guide does not silently reinterpret them as
placeholders or claim they are unusable.

## Requirements

The SDK optimizes a Python callable. A non-Python agent needs a thin Python adapter around its
unchanged behavior; a generated Python substitute demonstrates the workflow, not that agent.

- Python 3.11-3.13, in your existing environment, the normal project `.venv` the run creates for
  you to keep, or the approved throwaway fallback.
- The tested first-run SDK stack pinned in
  [`skills/traigent-first-run/assets/requirements-first-run.txt`](skills/traigent-first-run/assets/requirements-first-run.txt):
  the recommendation and the throwaway environment's exact install; your own environment keeps a
  `traigent` or `litellm` at or above those pins.
- Credentials for a supported model provider route and enough credit for approved calls. When the assistant
  must prepare a missing baseline, that generated sweep uses one model family available through the
  selected route by default - a fast tier, a mid tier, and a strong tier one step below that
  family's newest flagship. If a missing rung requires a second family, the additional upstream
  recipient is disclosed and approved. The generated sweep skips the newest flagship.
  A user-owned baseline keeps its exact model set in both
  measurements; the enhanced run adds no model unless that separate comparison is disclosed and
  approved.
- A Traigent portal key that can write experiments for connected optimization and portal results.
  It is activated *after* the first result is on screen, not before; if no key is already present,
  the assistant asks you to add a full-access key then. The baseline runs locally on your own
  provider credentials and needs no Traigent account, so you see the measured baseline before
  deciding whether to register.

The assistant checks the selected local credential file, usually `.env`, and verifies it is untracked and
effectively ignored when your project uses Git. On POSIX it checks owner-only permissions.
It asks for missing provider credentials before the local baseline and for a missing Traigent
key after the checkpoint. Never paste secrets into chat.

## License

This repository - the walkthrough, bundled skill, scripts and references - is licensed under the
[Apache License 2.0](LICENSE). SPDX: `Apache-2.0`. The installed skill carries the same `LICENSE`
and `NOTICE`, so its terms travel with every distributed copy.

Using the guide inside a proprietary project does not relicense that project's unrelated code,
data, prompts or outputs. If you distribute guide material or a modified version, follow Apache
2.0 section 4. External contributions remain subject to Traigent's CLA
policy; see [CONTRIBUTOR-LICENSING.md](CONTRIBUTOR-LICENSING.md).

This repository and the Traigent SDK are distributed under separate terms. Apache-2.0 rights in
this repository do not relicense the SDK; evaluate the SDK under the terms below.

## SDK licensing

The pinned requirements install `traigent==0.31.1` beside `litellm==1.108.25` and
`python-dotenv==1.2.2`. The Traigent SDK is offered under the
[GNU Affero General Public License v3.0 only](https://github.com/Traigent/Traigent/blob/v0.31.1/LICENSE)
(`AGPL-3.0-only`) or, under a separate written agreement, a
[Traigent commercial license](https://github.com/Traigent/Traigent/blob/v0.31.1/COMMERCIAL-LICENSE.md).
Installing the package does not itself grant commercial terms. Organizations that need terms other
than the AGPL must obtain a separate written commercial agreement from Traigent; contact
`legal@traigent.ai`. This notice describes the SDK dependency.

## Privacy

According to the
[pinned SDK 0.31.1 telemetry contract](https://github.com/Traigent/Traigent/blob/v0.31.1/docs/api-reference/telemetry.md),
connected runs can send tuned configuration keys and values, numeric metrics, trial/run state, and
content-free metadata needed for optimization and portal history. At session creation the SDK
can also send the configured search space, dataset name and size, and function identifier.
The guide keeps those names and identifiers free of project content. Except for content deliberately
placed in a tuned configuration value and any observability content the project explicitly opts
into recording, the contract says the SDK does not send user prompts or inputs,
evaluation-dataset contents, expected outputs, or model responses in that result metadata sent to
the Traigent backend. Connected requests use the Traigent API key to authenticate. The guide
keeps the key out of logs and results.
Because configuration choices are synchronized, this walkthrough maps prompt variants to short
content-free labels inside the agent; raw prompt text is not used as a configuration value. This
walkthrough does not independently audit network packets; it stops if observed runtime behavior
contradicts that contract.

That backend boundary is separate from local retention. SDK 0.31.1 writes each example's `query`,
`response`, and `expected` text to local optimization logs by default. The walkthrough sets
`TRAIGENT_LOG_EXAMPLE_CONTENT=false` in its run process before importing Traigent, which retains
example ids and metrics but writes those three content fields as `null`, and keeps
assistant-created logs under the ignored `traigent-runs/` directory. Where the copied-actor route
copies a local database file, that copy also stays there, its rows are never read by the assistant,
and it is yours to delete. A preserved project-defined results folder is honored and named.

When there is anything to record, the walkthrough also writes `traigent-runs/run-log.jsonl` — a
local note of where the run waited, stopped, or met something that can bend the result. Each line
carries a class name and one sentence. The guide excludes project data from those notes.
`skills/traigent-first-run/scripts/validate_run_log.py` checks the log at pauses and before the
assistant shares its location. It checks for recognizable paths, credentials, addresses, hosts
and IPs, links, and certain identifier and quotation formats. The assistant must keep out details
without a reliable pattern: a person's name, a machine's, an access or confirmation code, a
provider error body, and short or unquoted text from the project. The log stays local during the
walkthrough and is yours to read, share, or delete.

The selected model provider receives the content the agent sends during model calls. On an
OpenRouter route, OpenRouter and any allowed upstream inference provider may receive that content.
Your assistant explains which services receive data and asks before paid calls or private-data
egress.

## Repository layout

| Path | Purpose |
|---|---|
| [`GUIDE.md`](GUIDE.md) | Entry point for a cloned-repository run |
| [`skills/traigent-first-run/`](skills/traigent-first-run/) | Self-contained installable skill |
| [`.env.example`](.env.example) | Reference environment settings |
| `traigent-runs/` (created during a run) | Assistant-created walkthrough artifacts and the default local run record; ignored when the project uses Git |
| `traigent-runs/run-log.jsonl` (created during a run, when there is anything to record) | Append-only: one line the first time the run waits for you or meets something that blocks it or bends the result — a repeat that changed nothing adds none — and one more when it clears. Lines are never rewritten and never read back as run state. What it may contain is described under [Privacy](#privacy). Ignored when the project uses Git, like the rest of `traigent-runs/` |
| `traigent-runs/readiness/<YYYYMMDDTHHMMSSZ>/` | Evidence recorded for one readiness scoring after the task is identified. The card names the directory. Later scoring reads the project again |
| [`reports/`](reports/) | Field-test evidence and methodology research behind the safeguards |
| [`tests/`](tests/) | The guide's own quality gates — for example, a hermetic check that the documented local mock path attempts no outbound sockets. They test the guide, not your project; you never need to run them |
| [`tools/`](tools/) | Repository-maintenance tools |

After the first result, the assistant can offer the advanced
[Traigent optimization skills](https://github.com/Traigent/traigent-skills) as optional next steps.
