---
title: One tool version everywhere
summary: "One command installs the tool versions each repository specifies. Local development and CI use the same versions, and each repository has its own cache."
role: "Introduced `asdf`, later evaluated and adopted `mise`, and rebuilt the shared pre-commit workflow around repository tool definitions."
evidence: "Local setup and CI both use `mise.toml`. Each repository has its own node-local cache, and pull requests from forks skip that cache."
period: 2022–2026
topics:
  - devex
  - delivery
order: 3
aliases:
  - 05-one-tool-version-everywhere
  - tool-versions
featured: false
spotlight: false
cardLabel: sequel
---

## Give local development and CI the same inputs

Engineers sometimes ran the same command with different tool versions. A formatter could pass locally and fail in CI, or a Terraform command could behave differently on two laptops.

In 2022, I documented the move to `asdf` in an architecture decision record. Each repository would declare its tool versions, and the version manager would install them. In 2024, I evaluated `mise` as its replacement, documenting the migration and trade-offs. It supported the existing version files, which reduced the work required to move repositories over.

The important change was a shared source of configuration. The repository's tool file now drives both onboarding and CI.

## Keep setup with the code

This example includes the infrastructure tools, hook manager, and runtimes used by repository checks. The comments explain why the less obvious dependencies belong in the shared setup.

```toml title="mise.toml"
[tools]
prek           = "0.4.13"
terraform      = "1.15.8"
terramate      = "0.17.2"
terraform-docs = "0.24.0"
# Runs a subsystem's JavaScript tests with the standard test runner.
node           = "24"
# Runs a repository-local pre-commit hook.
python         = "3.14.7"
# The hook manager builds our Go hooks in an isolated toolchain.
go             = "1.26"

[env]
# Route provider downloads through the internal registry mirror.
TF_CLI_CONFIG_FILE = "{{config_root}}/.terraformrc"
```

After installing `mise` and configuring repository access, a contributor runs `mise install`. The same file can carry repository-specific environment settings, such as the path to Terraform's registry configuration. [The selection criteria](/blog/posts/mise-faster-smarter-tool-versioning/) are documented separately.

In 2026, I rebuilt the reusable pre-commit workflow to install from these definitions inside a maintained `mise` image. Repositories call the shared workflow instead of maintaining their own setup scripts. Repositories pick up improvements through their references to the shared workflow.

## Make caching an explicit choice

Installing consistent versions solved one problem. Caching those tools introduced two more. Moving caches took time, and jobs on shared runners could pick up tools installed by other repositories.

**Cache only what helps.** Restoring a large tool archive can take longer than installing the tools from scratch. Tool caching can be disabled independently of hook caching.

**Keep uploads off PRs.** Cache uploads extended pull request runs. Only the default branch saves the GitHub Actions caches.

**Separate repositories.** The shared data directory for `mise` includes tools and shims. Node-local data is separated into a directory per repository.

**Exclude fork PRs.** Pull requests from forks run untrusted code, so they skip the shared node-local cache setup.

The isolation matters as much as the cache hit rate. A check should not pass just because a previous job happened to install a tool the repository never declared.

## What changed

One command now sets up the tools using version-controlled configuration. Local checks and CI use the same declarations, making version mismatches easier to prevent and diagnose. The record of our decision to replace `asdf` sits next to the original, so engineers can see why the standard changed.
