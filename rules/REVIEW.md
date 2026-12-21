# Leaf's default review rules

These apply to any Leaf repository that has no `REVIEW.md` of its own. A repo
that has one uses its own. Either way, the repo's `AGENTS.md` or `CLAUDE.md`
is part of the rules: a change that breaks one of its rules is a finding.

## What Important means

Reserve **Important** for a change that would break something, mislead
someone, or weaken a control:

- A bug that makes the code produce a wrong, incomplete or misleading result,
  crash, lose data, or report success for something that did not happen. Say
  what a user or a client would see or be told that is not true.
- A secret, credential or key anywhere in the diff, including examples, tests,
  fixtures and logs.
- Client data, end-customer data (shoppers' emails, phones, addresses, order
  rows) or personal information about a person, anywhere in the diff.
- Weaker access: a broader permission or scope than the job needs, production
  access that writes where reading was enough, a credential tied to a person
  instead of a service account, or a check, test or CI step weakened, skipped
  or deleted to make a change pass.
- A new external service or data flow that sends Leaf or client data
  somewhere it did not go before, without the pull request saying so.
- Infrastructure or a schema changed by hand or outside code (Pulumi,
  migrations) when the repo keeps it in code.
- An instruction that tells an agent to send, post, publish, delete, pay or
  change a setting without asking the person first.

Everything else is **Nit** at most: wording, naming, formatting, ordering, a
clearer way to write the same thing, a redundant branch, an unused variable.

## How to report

- Start every comment with its severity in bold: **Important** or **Nit**.
- Say what goes wrong, for whom, and in which case, then the fix.
- At most five Nits per review, the most useful first.
- Don't report what a linter, type checker or CI job in the repo already
  catches, pre-existing problems the diff doesn't touch, or style the repo
  doesn't ask for.
