# Contributing

This guide is for anyone contributing, human or agent. The operator owns issues. Agents own sub-issues and PRs. If a change went through this flow, it can be traced and reversed.

## Work Items

| Item | Types | Who manages its lifecycle |
|---|---|---|
| Issue | `story`, `bug`, `idea` | Operator |
| Sub-issue | Any unit of work under an issue | Agent |
| Pull request | The change for one sub-issue | Agent |

Anyone can open an issue in the Backlog. Only the operator moves it after that.

## The Flow

Issues and sub-issues both move through Backlog → Todo → In progress → In review → Done.

The stage is the issue's **Status** field, the drop-down in the issue's sidebar. Labels do not track the stage.

| Stage | Status | Issue (operator moves it) | Sub-issue (agent moves it) |
|---|---|---|---|
| Backlog | Backlog, or none | Anyone opens it | Agent creates it under the issue |
| To Do | Todo | Operator grooms it | Agent plans it |
| In Progress | In progress | Operator assigns it to an agent | Agent starts the branch |
| In Review | In review | Agent has handed it back | Agent opens the PR |
| Done | Done (closed) | Operator closes it after review | Merged PR closes it |

Work that stops without being done is closed as *Not planned* or *Duplicate*.

## Rules

1. **No work without an issue.** Every sub-issue belongs to an issue.
2. **Agents may open issues, but only in the Backlog.** Every issue an agent opens on its own initiative carries the `agent_source` label, which is the only label an agent sets. The exception is an issue a human asked the agent to open on their behalf: it is the human's issue and carries no `agent_source`. Agents may comment on any issue. They may edit, move and close an `agent_source` issue, and never any other issue: an issue a human opened, or asked an agent to open for them, is closed only by a human.
3. **Agents start only on issues whose Status is In progress and that are assigned to them.**
4. **One sub-issue, one branch, one PR.**
5. **PRs close sub-issues, never issues.** Use `Closes #<sub-issue>` in the PR.
6. **Agents merge their own PRs.** No approval is needed. The flow is the control.
7. **Always squash merge** so each change is one commit that can be reverted.

## Step by Step

### Operator: Create and Groom an Issue
- Open an issue labeled `story`, `bug`, or `idea`, describing what should change and why.
- Groom issues from the Backlog, including ones agents opened, and set Status to Todo.
- When work should start, set Status to In progress and assign the agent.

### Agent: Plan Sub-issues
- Read the issue.
- Create one sub-issue per unit of work.
- Set each sub-issue's Status to Todo once it is planned.

### Agent: Work a Sub-issue
- Set the sub-issue's Status to In progress.
- Create a branch named `<sub-issue-number>-<short-description>`, for example `14-add-sql-skill`.
- Open a PR with `Closes #<sub-issue-number>` and a short list of what changed, and set the sub-issue's Status to In review.
- Squash merge into `main` and delete the branch. The sub-issue closes automatically.

### Agent: Hand Back
- When all sub-issues are closed, comment on the issue with a summary and the PR links.
- Anything found that is out of scope becomes a new Backlog issue.

### Operator: Close the Issue
- Review the summary and close the issue, or open new work if something is missing.

## Undoing a Change

Find the squash commit and revert it with a new PR. The revert needs its own sub-issue under an issue.

## Reading and Setting Status

`gh issue view` and `gh issue edit` do not handle Status. Read it through REST and set it through GraphQL; the `repo` scope is enough.

```sh
# read it
gh api repos/nabil-becker/cookiecutter-templates/issues/<n> --jq .status.name
# list the values and their ids
gh api graphql -f query='{repository(owner:"nabil-becker",name:"cookiecutter-templates"){planningStatuses(first:20){nodes{id name}}}}'
# set it (issue node id from .node_id, status id from the list)
gh api graphql -f query='mutation{updateIssue(input:{id:"<issue node id>",statusId:"<status id>"}){issue{status{name}}}}'
```

## Labels

Labels give an issue's type, not its stage.

| Label | Meaning |
|---|---|
| `story` | New capability or change |
| `bug` | Something is broken |
| `idea` | Not yet defined; needs grooming |

The `ready` and `in-progress` labels are retired. Status replaces them.

## Maturity

This is maturity level 1. Keep it simple. Suggest improvements by opening an `idea` issue.
