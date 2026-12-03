# 145 - Updated proposal workflow

This changes what happens to a design proposal once a decision is reached, so that every proposal leaves a durable record of its outcome rather than disappearing into a closed pull request.

Today a proposal is a pull request that is merged when accepted and closed when not.
A closed pull request leaves the proposal text and the reasoning for the decision buried in a diff that never reached the default branch.
This proposal keeps the pull request as the place a proposal is written, discussed and reviewed, and changes only its terminal state: instead of being closed, every proposal is merged into one of three folders that record the outcome.

A proposal keeps the number of its pull request as a stable handle from the day it is opened.
Discussion, line-level review and revision all happen on that pull request using GitHub's native tooling.
When a decision is reached a committer records it, and the proposal is merged into `accepted/`, `rejected/` or `withdrawn/` with the committer's rationale written into the document.
Every allocated proposal number therefore results in an eventual merge to the default branch, and every proposal becomes a discoverable record of what was decided and why.

Keeping the whole lifecycle on the default branch also gives clean mechanisms for what comes after a decision: revisiting a rejected or withdrawn idea when circumstances change, climbing down from an accepted proposal that proved unworkable, and superseding one proposal with another.

## Current situation

A proposal today is a pull request.
A contributor opens a pull request that adds a markdown file under `proposals/`, the discussion happens in the pull request, and the pull request is either merged or closed.
A merged pull request means the proposal is accepted, so the file lands on the default branch numbered by its pull request.
A closed pull request means the proposal was not accepted, so the file never lands anywhere and exists only as the diff of a closed pull request.

The naming convention and the manual steps are documented in `proposals/README.md`, and a `proposal-numbering.yml` workflow nudges authors to rename their file to match the pull request number once the pull request is open.

## Motivation

The pull request is a good place to write and review a proposal, and this proposal keeps it there.
The problem is not where a proposal is discussed but what happens to it once a decision is reached.
A merged pull request records an acceptance on the default branch, whilst a rejected or abandoned proposal is only a closed pull request, so the two outcomes are recorded in different places and only one of them is durable.

### No durable decision record

Closing a pull request is the only signal that a proposal was rejected, and the reasoning lives in the pull request comments.
Recovering why a proposal was not pursued means searching closed pull requests and hoping the comments are clear enough to reconstruct the decision.
There is no record that states the outcome and the rationale in one place.

### Previous ideas are hard to find

A contributor considering a new proposal has no straightforward way to see whether the idea has been raised before.
The only record of a rejected idea is a closed pull request, so discoverability depends on institutional memory of what has gone before.

### What is under consideration is hard to see

Finding the proposals currently in play means reading the open pull request list and separating proposal pull requests from every other kind.
In practice the design repository is close to a proposals-only repository, so this is a mild problem rather than a severe one.
The open pull request list does accumulate proposals that have quietly stalled with no decision, so classifying and timing out stale proposals keeps the list to what is genuinely under consideration (see [Stale proposals](#stale-proposals)).

### Decision reluctance leaves proposals open

There is a reluctance to close a proposal as rejected in case the idea is wanted later, so proposals linger as open pull requests with no decision, which compounds the visibility problem.
When a rejected or withdrawn proposal is preserved and discoverable on the default branch, recording a decision carries no risk of losing the work: the proposal stays referenceable and can be resubmitted at any time.
The cost of recording a decision is low and the cost of leaving a proposal undecided is high.

### Prior art

The shape of merging every proposal into a numbered folder is established practice.
The Rust RFC process merges an accepted RFC into a `text/` folder named by its pull request number, and Architecture Decision Records keep every decision as a numbered file in the repository.
The current template is modelled on Apache KIPs, where a KIP is marked adopted or discarded once its vote concludes, so its outcome is recorded against the document.
This proposal keeps that terminal adopted-or-discarded shape and keeps the discussion on the pull request rather than a mailing list, which retains the line-level review that a mailing list cannot offer.

## Proposal

A proposal remains a pull request.
It is opened against the default branch, it keeps its pull request number as a stable handle, and it is written, discussed, reviewed and revised there using GitHub's native pull request tooling.
The change is to the terminal state: instead of being merged on acceptance and closed otherwise, every proposal is merged, into `accepted/`, `rejected/` or `withdrawn/` according to the decision.

A committer records a decision by applying a decision label to the pull request.
Automation moves the proposal into the matching folder, appends the committer's rationale to the document, and merges the pull request to the default branch.
A proposal that stalls with no decision is timed out by automation and merged into `withdrawn/`, so no proposal is left open indefinitely.

The folder structure and the decision record are the core of this proposal, and they work with decisions recorded by hand.
The automation layers on top and can be delivered in stages.
The terminal folders with a committer recording each decision come first, the submission validation and the decision workflow follow, and the stale timeout follows those.
Each stage stands alone, so the process is usable from the first stage and the automation reduces recurring committer effort as it arrives.
The GitHub Actions in the [appendix](#appendix-illustrative-automation) are illustrative pseudo-code, included to show that each stage is achievable with the tooling GitHub already provides rather than as an implementation to merge.

### Workflow overview

The sequence runs from the pull request being opened, through discussion on the pull request, to a committer recording the decision.
Validation of the untrusted pull request runs least-privilege, and every privileged step runs in a trusted context.

```mermaid
sequenceDiagram
    actor Author
    actor Committer
    participant GitHub
    participant Validate as Validation
    participant Decision

    rect rgb(240, 248, 255)
        note over Author,Validate: Submission — validation runs least-privilege (pull_request, read-only, no secrets)
        Author->>GitHub: Open PR #NNN<br/>(proposals/slug/, renamed to NNN-slug once open)
        GitHub->>Validate: pull_request: opened
        Validate->>Validate: Check single proposals/slug/ dir,<br/>file types, summary present,<br/>markdown lint
        alt Validation fails
            Validate->>GitHub: Report failed status<br/>+ comment with reason
            GitHub-->>Author: PR left open to correct
        else Validation passes
            Validate->>GitHub: Report passed status
        end
    end

    rect rgb(255, 255, 240)
        note over Author,GitHub: Discussion — on the pull request, native review
        Author->>GitHub: Announce PR on mailing list
        loop While discussion ongoing
            Committer->>GitHub: Review comments and<br/>line-level suggestions on the PR
            Author->>GitHub: Push revisions to the PR branch
            GitHub->>Validate: pull_request: synchronize
            Validate->>GitHub: Report status
        end
    end

    rect rgb(240, 255, 240)
        note over Committer,Decision: Decision — committer-triggered, trusted (pull_request_target)
        Committer->>GitHub: Post rationale comment on the PR
        Committer->>GitHub: Apply accepted/rejected/withdrawn label
        GitHub->>Decision: pull_request_target: labeled
        Decision->>Decision: Check label + labeller has write access,<br/>base-branch config only
        Decision->>GitHub: Read labeller's last comment<br/>as rationale
        Decision->>GitHub: Commit move to PR branch:<br/>git mv to label/NNN-slug/,<br/>append Decision section
        Decision->>GitHub: Merge PR to default branch
    end
```

### Folder structure

Three top-level folders record the outcome of a proposal.
They hold proposals that have been decided.
A proposal under discussion lives in its open pull request, not in a folder on the default branch.

- `accepted/` holds proposals the project is going to implement.
- `rejected/` holds proposals the project has decided against on their merits, with the committer's rationale recorded.
- `withdrawn/` holds proposals that reached no decision, covering an author retraction, a lack of momentum, or a timeout after a period of inactivity.

All three must exist before any decision is recorded.
They can be initialised with a `.gitkeep` file.

On the default branch `proposals/` holds the template, the README and any shared assets, and never a live proposal, as a proposal under discussion lives on its pull request branch and moves into a terminal folder when the decision is recorded.

### Proposal layout

A proposal is a directory whose name is `NNN-slug`, where `NNN` is the pull request number and `slug` is a short kebab-case title, for example `proposals/142-header-filtering/`.
The number is known once the pull request is opened and stays with the proposal for its life, so the handle `142-header-filtering` is stable from that point and survives the move into a terminal folder.

The proposal text is a markdown file named after the slug, for example `header-filtering.md`.
It is named for the slug, rather than `README.md`, so it reads as the proposal itself rather than a directory readme.
Supporting assets live alongside it in the same directory.

```text
proposals/
  142-header-filtering/
    header-filtering.md
    header-routing.svg
```

Grouping each proposal and its assets in a directory keeps a proposal self-contained and lets it carry diagrams and other files.
A diagram can be embedded directly in the proposal file as a Mermaid block or referenced as an exported image alongside it.
The title heading in the proposal file carries the number and the title, for example `# 142 - Kafka Header Filtering`, matching the directory.

The number is applied once the pull request is open and its number is known.
Before that the proposal is written under `proposals/<slug>/` with a plain title, and the existing numbering workflow nudges the rename to `NNN-slug` once the number exists.
Validation checks the slug shape rather than requiring the number, so an initial submission is not blocked on a number it cannot yet know (see [Submitting a proposal](#submitting-a-proposal)).

### Submitting a proposal

A contributor adds a proposal directory under `proposals/` and opens a pull request against the default branch.
The pull request number becomes the proposal number, so the author renames the directory to `NNN-slug` and the heading to `# NNN - Title` once the pull request is open, which the existing numbering workflow nudges.
A validation workflow checks the submission and reports a status.

The validation workflow confirms that the pull request only touches files under a single `proposals/<slug>/` directory, that submitted files are markdown or recognised asset types, and that the proposal has a summary paragraph between its title heading and its first section.
It checks the directory slug rather than the number, as the number is not known until the pull request is open, so a submission is not failed for a number it cannot yet carry.
It runs markdownlint over the submission and surfaces a pass or fail.
The author revises in place by pushing to the pull request branch, and the validation re-runs on each push.

### Discussion

Discussion happens on the pull request.
Community members comment, review line-by-line and suggest changes using GitHub's pull request tooling, and the author responds and revises in place.
The author announces the pull request on the mailing list after opening it, following the project's existing contribution guidelines, so the mailing list points at the pull request rather than hosting the discussion.

The pull request stays open for as long as discussion needs.
This is a change in how long a proposal pull request is expected to remain open: today a pull request is merged or closed fairly promptly, whilst here it is the home of the discussion until a decision is reached.
A proposal that stalls is handled by a timeout rather than by closing (see [Stale proposals](#stale-proposals)).

### Revising a proposal

The author revises the proposal by pushing to the pull request branch, and the validation re-runs on each push.
The pull request's commit history records each revision and the pull request thread records why each change was made, so there is no `v2` file and no separate artefact.
A revision is a push rather than a new pull request, so there is no per-edit ceremony.

### Recording a decision

When discussion concludes, a committer posts a comment stating the decision and its rationale, and applies an `accepted`, `rejected` or `withdrawn` label to the pull request.
This comment is the decision record.

Applying a decision label triggers a single workflow.
It confirms the labeller has write access, and it takes the rationale from that same committer's most recent comment, so the rationale and the decision come from one person rather than from whoever last commented.
A single terminal label governs the outcome, and the move is idempotent, so a second decision label applied later does not re-run the move and a repeated trigger is harmless.
The workflow moves the proposal directory from `proposals/NNN-slug/` into `accepted/`, `rejected/` or `withdrawn/`, appends a `Decision` section to the proposal file recording the outcome, the date, the deciding committer, the pull request and the rationale, commits the move to the pull request branch, and merges the pull request to the default branch.

The permanent number is the pull request number.
The pull request is where the proposal was written, discussed and decided, which makes it the meaningful identifier, and it continues today's convention where the number comes from the pull request.

The trigger is a decision label here.
A robot command on the pull request, such as `@kroxylicious-robot accept|reject|withdraw`, is an alternative the project already has precedent for, and either can drive the same workflow.
The choice of trigger is open; the mechanism it drives is the same.

### Stale proposals

A proposal pull request that sees no activity for a defined period is timed out and merged into `withdrawn/`, so the open pull request list stays close to what is genuinely under consideration.
A staged set of reminders before the timeout gives the author and the community the chance to revive the discussion or reach a decision: for example a nudge at 30 days of inactivity, a warning at 60, and a withdrawal at 90.
A withdrawn proposal is preserved in `withdrawn/` with its rationale, so a timeout loses nothing and the idea can be resubmitted.

The manual equivalent is available without automation: a committer applies the `withdrawn` label to a stalled pull request.
The repository already carries open-pull-request tooling in `notify-open-prs.sh`, so the reminder steps build on an existing precedent rather than introducing a new kind of automation.
The automation removes the need to track inactivity by hand and is what keeps the open pull request list serving as the view of active proposals.

### Lifecycle after a decision

Recording every proposal on the default branch gives clean mechanisms for the transitions that follow a decision.

A rejected or withdrawn idea can be revisited when circumstances change.
A new proposal is opened that references the earlier one by its path, for example `rejected/058-foo/`.
Overturning a previous decision carries a higher bar, namely articulating what has materially changed since it was made, and it is a traceable process rather than an informal reopening.

An accepted proposal that proves unworkable has a climb-down path.
Where implementation reveals a blocker or prohibitive complexity that acceptance did not foresee, a pull request moves the proposal from `accepted/` into `withdrawn/` with an appended rationale explaining what went wrong.
This preserves the institutional memory of why the approach was abandoned, so a future contributor does not repeat it.

When one proposal supersedes another, the superseded proposal's metadata is updated to link to its successor, so a reader arriving at the old proposal is pointed to the one that replaced it.

### Security posture

The validation workflow runs on the untrusted submission with least privilege: a read-only token, no repository secrets, and the `pull_request` trigger rather than `pull_request_target`.
At that privilege level the validation can read and lint the submitted content without any path to escalation.

The decision workflow runs privileged, as it commits to the branch and merges, so it cannot run from the untrusted `pull_request` trigger.
It runs from a trusted trigger that carries write access, namely the `pull_request_target` event on a label being applied, or an equivalent `workflow_run`, and it checks out only trusted configuration from the default branch rather than the submitted tree.
It confirms the labeller has write access through the collaborator API before acting, and it reads the rationale from that committer's own comment, so no other participant can inject decision text.
The push of the move commit and the merge rely on the `GITHUB_TOKEN` being permitted to write to the default branch under branch protection, which is listed under [Prerequisites](#prerequisites).
The decision workflow operates on the proposal files only and does not execute configuration or scripts from the untrusted pull request tree, so any linting it repeats runs from configuration pinned on the default branch rather than the submission.

### Limitations

The decision is recorded by applying a label, and the workflow commits the move and merges.
If the workflow fails, the decision stands on the pull request but the proposal has not moved until the workflow is re-run.

The rationale is the committer's most recent comment at the point of labelling.
A committer who labels a pull request without leaving a comment records no rationale, as the convention that the comment states the decision is not enforced.

The proposal's survival depends on the author until it merges.
Whilst under discussion the proposal lives on the author's pull request branch rather than the default branch, so if the branch or fork is deleted before a decision the proposal is recoverable only by reconstructing it from the pull request.
This is the residual of keeping discussion on the pull request: the content becomes durable on the default branch at the point of decision rather than at submission.

### Testing the workflows

The workflows run with repository write access and govern the proposal process, so they are validated before they govern the real repository.
A fork or a dedicated staging repository exercises each path end to end: a valid submission, a submission that fails each validation rule, a revision pushed to the branch, an accepted, a rejected and a withdrawn decision, and a stale timeout.
Pull-request-triggered jobs can also be run locally against sample submissions.

## Migration

The move to this workflow is a one-off manual restructure performed once, before the workflows are enabled.

Merging a pull request is how a proposal is accepted today, so the files in `proposals/` are the accepted proposals.
The migration is a judgement pass rather than a blind move: each is placed in `accepted/`, or in `rejected/` or `withdrawn/` where it has been decided against or abandoned, keeping its existing number and flat filename so that existing references by number stay valid.
This mirrors the existing note in the repository that early proposals retain their original numbers.
The `README.md` and `000-template.md` are not proposals and stay in `proposals/`.
Any proposal with an open pull request at the point of migration stays as an open pull request and continues under the new terminal-merge model.

Moving a proposal out of `proposals/` into a terminal folder changes its path, so a link that points at the old `proposals/NNN-slug.md` location no longer resolves.
The proposal remains in git history and is discoverable by its number in its terminal folder, and the number that most references use is unchanged, so the cost falls on direct path links rather than on the identifier.

Rejected proposals from the current model are not migrated.
Under the current model a rejected proposal is a closed pull request whose file never reached the default branch, so recovering one would mean trawling closed pull requests and reconstructing it from the diff.
The migration does not do this and brings forward the accepted proposals only.
A past rejected idea can be raised again as a new proposal if it is still wanted.

The repository also holds older design documents outside `proposals/`, such as `concepts.asciidoc` and `use-cases.asciidoc`, which are not proposals and are out of scope for this change.
Several of these are stale, and tidying them is better handled as its own piece of work rather than folded into this migration.

The directory layout applies to proposals decided under the new model.
Migrated proposals stay as flat files in their terminal folder, and new proposals arrive as `<folder>/<NNN>-<slug>/` directories.

## Prerequisites

- Create the `accepted/`, `rejected/` and `withdrawn/` folders, each with a `.gitkeep` file.
- Create the `accepted`, `rejected` and `withdrawn` pull request labels.
- Permit the Actions `GITHUB_TOKEN` to commit the decision move to the pull request branch and to complete the merge to the default branch under branch protection, which means the protection rules either exempt the token or are already satisfied when the decision workflow runs (for example the required approvals and status checks are met).
- Retain the `proposal-numbering.yml` workflow, as the pull request number is still the proposal number and the rename it nudges still applies.
- Rewrite `proposals/README.md` to describe the new workflow in place of the merge-or-close steps.
- Rewrite `proposals/000-template.md` into the new directory shape (see [Appendix: proposal template](#appendix-proposal-template)).

## Affected/not affected projects

**Affected:**

- `kroxylicious/design` — the folder structure, the pull request labels, the proposal template and README, and the addition of the workflows described here. The existing `proposal-numbering.yml` workflow is retained.

**Not affected:**

- All other projects in the Kroxylicious organisation. This changes how the design repository handles proposals and touches no product code.

## Compatibility

Existing accepted proposals keep their numbers and move into `accepted/`, so references to them by number remain valid.
The handle for a new proposal is its pull request number, unchanged from today's convention, so the way a proposal is referenced does not change.
External links that point at a proposal's old path under `proposals/` do not follow the move, as noted under [Migration](#migration); the proposal remains in git history and is discoverable by its number in its terminal folder.

The process is extensible without breaking the committed shape.
Author-initiated withdrawal and a robot-command decision trigger are described under Future work and layer onto the same mechanism.

## Future work

### Author-initiated withdrawal

Withdrawal is a committer action in the committed flow.
An author retracting their own proposal is reasonably the author's to decide, as the work is preserved in `withdrawn/` and can be resubmitted, so the author could be allowed to trigger the `withdrawn` outcome directly.
Acceptance and rejection stay committer-only, as they are decisions the project makes about the work rather than the author.

The trigger would be a comment command on the pull request, such as `/withdraw`.
A workflow would verify the commenter is the proposal's original author before performing the move, recording the author as the decider and the command comment as the rationale.
This is deferred as author-initiated withdrawal is rare: committer withdrawal and the stale timeout already cover the common cases, including the abandoned-proposal case where the author has gone.

### Robot-command decision trigger

The committed flow triggers a decision from a label.
Promoting the trigger to a robot command, such as `@kroxylicious-robot accept|reject|withdraw`, would align it with the command dispatch the project already uses elsewhere.
It drives the same decision workflow, so it is a change of trigger rather than of mechanism.

## Rejected alternatives

### Merge on submission with discussion on a dedicated issue

An alternative was to merge each proposal to the default branch on submission and move discussion to a dedicated GitHub issue.
Merging on submission removes the dependence on the author's fork, as the content is on the default branch from the start, and an issue gives a single stable thread that stays open naturally and can be closed by a label to trigger the decision.
It was not adopted, as moving discussion off the pull request loses line-level review and suggested changes, which are central to refining a technical design, and it adds friction to revision, as an edit becomes a separate merge rather than a push to the branch.
The residual dependence on the author's fork until the proposal merges is accepted as the lesser cost (see [Limitations](#limitations)).
Should long pull request threads prove hard to follow in practice, a linked issue remains the fallback to revisit.

### Two outcomes instead of three

An alternative was to record two outcomes, accepted and withdrawn, folding a rejection into withdrawal to avoid a final-sounding label on an idea that might return.
Separating `rejected`, where the project decided against a proposal on its merits, from `withdrawn`, where no decision was reached, records why a proposal left discussion, which a single bucket loses.
A rejected proposal stays as referenceable and resubmittable as a withdrawn one, so the clarity is gained at no cost to revisiting the idea later.

### Closing instead of merging non-accepted proposals

An alternative was to keep closing rejected and withdrawn proposals and to rely on better-organised closed pull requests or a separate tracking document.
A closed pull request keeps the outcome off the default branch, which is the problem being solved, and a separate tracking document duplicates state that the folder structure records directly.

### Flat files with a shared filename prefix

An alternative was to keep proposals as flat files and group a proposal's assets by a shared filename prefix, for example `header-filtering.md` beside `header-filtering.svg`.
It avoids subdirectories but clutters the folder as asset-bearing proposals accumulate, and it has no single node that represents the proposal.
A directory per proposal keeps each proposal and its assets together.

### Committer manually records the decision

An alternative was for a committer to move the file and record the decision by hand on every proposal.
Done for every decision it places avoidable overhead on committers and risks the rationale being recorded inconsistently or not at all.
Automating it from the decision label records the rationale from the comment where the committer wrote it.
The manual move stays available as the baseline before the automation is in place, as described under [Proposal](#proposal).

### AI-assisted discussion summarisation

An alternative was to summarise a long pull request thread with an AI call when a `summarise` label is applied.
It introduces an external API dependency, and an AI-generated summary carries no authority as an official record of participants' positions.
A long thread is better addressed by reaching a decision, which the stale timeout and the decision labels encourage.

## Appendix: illustrative automation

The following is pseudo-code, not runnable GitHub Actions configuration.
It describes the steps and the guarantees each stage provides.
Each step maps onto capabilities GitHub already provides (workflow triggers, token permissions, the `gh` CLI and pull request labels), so the workflow needs no external tooling.
The three workflows are independent and can be delivered in stages, in the order validation, decision, then stale timeout.
Runnable configuration is deliberately omitted, as the detail of a real workflow goes stale against the process it supports.

### Submission validation (`pull_request`, least privilege)

```text
on a proposal PR, with a read-only token and no secrets:

  changed = files changed against the base branch
  assert changed is non-empty

  for each file in changed:
    assert path matches  proposals/<slug>/...          # one proposal directory, slug checked not number
    assert extension in { .md, .excalidraw, .svg, .png }
    reject symlinks
    if file is an addition under a new <slug>/:
      assert the proposal file has a summary between the title and the first section

  run markdownlint over the submitted proposal
  report a pass/fail status
```

### Decision (pull request labeled, committer-triggered, trusted)

```text
on pull_request_target labeled, with write access and base-branch config only:

  label = accepted|rejected|withdrawn label on the PR, else stop
  assert labeller has write access, else comment and stop
  if already moved into a terminal folder: stop          # idempotent, ignores a second label

  dir       = proposals/<NNN-slug>/ on the PR branch
  number    = the PR number
  rationale = labeller's most recent comment on the PR

  git mv  proposals/<NNN-slug>/  <label>/<NNN-slug>/
  append  a Decision section: status, date, deciding committer, PR link, rationale
  commit  the move to the PR branch
  merge   the PR to the default branch
```

### Stale timeout (scheduled)

```text
on a schedule:

  for each open proposal PR:
    inactive = days since the last comment, review or push
    if inactive >= 30 and no prior nudge:    post a nudge
    if inactive >= 60 and no prior warning:  post a warning
    if inactive >= 90:                        apply the withdrawn label
```

## Appendix: proposal template

This is the template a new proposal starts from, replacing the current `proposals/000-template.md`.
It opens with the plain title and summary, as the number is applied once the pull request is open, and the `Decision` section is appended by the decision workflow rather than written by the author.

```markdown
# <Title>

<One paragraph summary: what this proposes and why it matters. The validation
workflow expects this summary between the title and the first section.>

## Current situation

## Motivation

## Proposal

## Affected/not affected projects

## Compatibility

## Rejected alternatives
```

The `# <Title>` becomes `# NNN - <Title>` once the pull request number is known, and the directory is renamed to `NNN-slug` to match.
The decision workflow appends the `Decision` section in this shape:

```markdown
## Decision

- Status: accepted | rejected | withdrawn
- Date: <yyyy-mm-dd>
- Decided by: @committer
- Pull request: #NNN

### Decision rationale

<the committer's rationale>
```

## Exemplar workflow

This walks through the lifecycle of a proposal, 'Kafka Header Filtering' submitted by Priya.

### Submission

Priya opens a pull request against the default branch that adds her proposal, and the pull request is numbered 142.
She renames the directory to `proposals/142-header-filtering/`, the file to `header-filtering.md` and the heading to `# 142 - Kafka Header Filtering`, alongside any diagrams, which the numbering workflow nudges once the number is known.
The validation workflow confirms the pull request touches only her proposal directory, that the files are markdown and recognised assets, and that a summary is present, then reports a green status.
Priya announces the pull request on the mailing list.

### Discussion

The community reviews the proposal on the pull request, commenting line-by-line and suggesting changes.
Priya responds in the thread.

### Revision

Kwame points out that the API does not handle multi-value headers.
Priya edits the proposal and pushes the revision to the pull request branch.
The validation re-runs and reports green, and Priya notes in the thread what changed.
There is no second pull request and no renumbering.

### Decision

Yuki, a committer, judges that the proposal has consensus.
She comments on the pull request stating that it is accepted and why, and applies the `accepted` label.
The decision workflow confirms Yuki's write access, takes her comment as the rationale, moves the directory to `accepted/142-header-filtering/`, appends the decision section, commits the move to the branch, and merges the pull request.
The proposal appends:

```markdown
## Decision

- Status: accepted
- Date: 2026-07-14
- Decided by: @yuki
- Pull request: #142

### Decision rationale

This proposal has broad support. The multi-value header handling addressed the main concern
raised during review. Accepting.
```

The proposal is permanently at `accepted/142-header-filtering/` with its full history: the decision rationale, the pull request thread, and the git history of the proposal whilst it was under discussion.

### Rejection and withdrawal

Had Yuki judged the proposal not viable on its merits, she would comment, apply the `rejected` label, and the same workflow would move the directory to `rejected/142-header-filtering/` with the rejection rationale.
Had the pull request instead stalled with no decision, the stale timeout would apply the `withdrawn` label and move it to `withdrawn/142-header-filtering/`.
In every case the proposal stays discoverable in its terminal folder, so anyone revisiting the idea can read what was decided and why without searching closed pull requests.

## References

- Rust RFC process: https://github.com/rust-lang/rfcs
- Architecture Decision Records: https://adr.github.io
- Apache Kafka Improvement Proposals: https://cwiki.apache.org/confluence/display/KAFKA/Kafka+Improvement+Proposals
