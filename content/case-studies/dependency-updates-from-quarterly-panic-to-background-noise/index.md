---
title: "Dependency updates: from quarterly panic to background noise"
summary: "Dependency updates became a continuous flow of small pull requests, supported by automated releases, deployment previews, and a supervised review playbook."
role: "Deployed Renovate, automated module releases, reviewed infrastructure updates, and encoded recurring review decisions in a supervised agent skill."
evidence: "Restored clean Terraform plans for about a dozen infrastructure stacks and cleared a months-old update backlog in weeks, with evidence for each merge."
topics:
  - security
  - reliability
  - ai
order: 6
aliases:
  - 08-dependency-updates-from-quarterly-panic-to-background-noise
  - dependency-updates
featured: false
spotlight: false
---

## Make updates small enough to review continuously

Infrastructure dependencies were updated reactively. Terraform modules, providers, Helm charts, and base images accumulated changes until a security issue or compatibility problem forced a larger upgrade.

I built a continuous update workflow over three years. It had to detect new versions reliably, keep changes small enough to review, and give us enough evidence to decide which updates were safe.

## Build the prerequisites for automation

I deployed a self-hosted Renovate instance with access to our private registries. It opened small pull requests as new versions became available.

For our own modules, I established structured commits and automated releases across the repositories our team maintained. Without consistent version tags, the bot could not discover or propose those updates.

I reviewed the stream of infrastructure changes throughout that period. To see what each update would change, I looked at a Terraform plan, a rendered Kubernetes diff, or the relevant build and test results. A patch-version label by itself was not enough.

## Encode the repeatable review decisions

I turned that review process into a supervised agent skill. It gathers deployment evidence for the exact commit under review, checks the update's operational effect, and proposes a concrete action for each pull request. I confirm that plan before the agent can repair, approve, or squash-merge anything. If the pull request changes, the old assessment no longer authorizes the action.

**Ready to merge.** Current checks pass, the deployment effect is understood, and no coordinated migration is needed. Propose approving the update and squash-merging it, then wait for my confirmation.

**Repair first.** The dependency is otherwise safe, but its updated formatter causes a mechanical check failure. Propose a fix limited to that failure, then validate it before approval and merge.

**Hold.** Plans fail, a prerequisite migration is needed, or evidence remains ambiguous. Investigate or ask for human review.

A patch label or green CI alone cannot authorize a merge. For example, an unchanged Terraform plan still needs a compatibility check against the provider update. A plan containing an unexplained resource replacement stays on hold. Immediately before each authorized action, the skill verifies the commit, CI results, and merge requirements again. It never applies infrastructure changes.

The skill can repair straightforward mechanical failures within a limited number of attempts. It does not treat a successful repair as proof that the underlying dependency update is safe. The [agent tooling case study](/case-studies/safe-ai-tooling-for-every-developer/) covers the surrounding guidance and access controls.

We first had to get about a dozen infrastructure stacks producing clean plans again. They had been failing for a long time, and we couldn't assess an update if its plan never completed.

## What changed

A backlog that had accumulated for months cleared in weeks. Updates had a repeatable route from proposal to review, with evidence and an audit trail behind each merge. Security fixes could use that existing process, while uncertain changes remained visible for a human to assess.
