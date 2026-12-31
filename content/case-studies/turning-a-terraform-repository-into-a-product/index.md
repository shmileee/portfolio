---
title: Turning a Terraform repository into a product
summary: "Remote state, automated releases, and a searchable inventory helped engineers manage a shared Terraform repository as it grew from dozens of stacks to hundreds."
role: "Led the repository improvements, designed the Terramate layout and release workflow, built the stack explorer, and supported adoption through a Terraform community channel."
evidence: "I migrated every stack to remote state, introduced versioned module releases, and built a terminal tool for exploring stacks across accounts, regions, and environments."
topics:
  - devex
  - delivery
order: 5
aliases:
  - 07-turning-a-terraform-repository-into-a-product
  - terraform-product
featured: false
spotlight: false
---

## Make a shared repository usable across teams

The central Terraform repository defined the company's cloud infrastructure but lacked the conventions needed to support a growing group of contributors. State files were committed to Git. Module tags used inconsistent names and had no changelogs. Finding the right stack or learning the release process depended on asking someone who already knew the repository.

I treated the repository as a shared product. I started with state management, then tackled releases, structure, navigation, and support for the people using it.

## Establish a predictable state and release model

I moved every stack's state into S3 backends in one migration campaign. That separated Terraform's resource state from the source code engineers reviewed.

Next, I replaced manual module tags with automated releases. Structured commit messages determine the version change and produce a changelog. Each releasable component runs in an isolated release job, avoiding interference between releases in the monorepo. The resulting tags also gave [dependency automation](/case-studies/dependency-updates-from-quarterly-panic-to-background-noise/) stable versions to track.

Formatting, linting, and documentation generation became automated checks. I rewrote the contributor documentation and recorded terminal walkthroughs so engineers could see the workflow in action.

## Separate a stack's identity from its deployments

I introduced Terramate, designed the shared imports and [repository layout](/blog/posts/structuring-a-terraform-monorepo-with-terramate/), and migrated legacy stacks into it. This simplified path illustrates the structure.

```text title="stacks/"
stacks/
  aws/
    development/
      eu-west-1/
        service-platform/
    production/
      eu-west-1/
        service-platform/
```

Shared imports generate backend and provider configuration. The deployment directory carries the configuration that varies by account and region. The migration runbook preserves the old state object as a rollback reference and verifies the new configuration through Atlantis before applying it.

As the inventory reached hundreds of stacks, directory conventions alone were not enough. I built a terminal explorer that groups stacks by identity and shows where each is deployed, with evaluated account, region, and environment settings. It also shows recent Git history and can export the inventory as a table, JSON, or CSV for use in scripts. Browsing the inventory does not require cloud credentials or elevated access.

<figure class="media-exhibit wide" data-exhibit>
  <div class="media-exhibit-frame">
    <div class="exhibit-toolbar">
      <span class="exhibit-dots" aria-hidden="true"><i></i><i></i><i></i></span>
      <span class="exhibit-filename" title="terramate-stacks-explorer.mp4">terramate-stacks-explorer.mp4</span>
      <span class="exhibit-badge">MP4 · VIDEO</span>
    </div>
    <div class="media-exhibit-stage"><video src="/case-studies/turning-a-terraform-repository-into-a-product/terramate-stacks-explorer.mp4" poster="/case-studies/turning-a-terraform-repository-into-a-product/terramate-stacks-explorer-poster.webp" width="1400" height="800" controls playsinline preload="metadata" aria-label="The terminal explorer lists twelve stacks. Selecting one shows its four deployments grouped by environment. The recording then shows how to filter the inventory to production and run a fuzzy search for eks."></video></div>
  </div>
  <figcaption class="exhibit-caption"><span>EXHIBIT 01</span> — Browse 12 stacks and 22 deployments, filter by environment, search, and act on the selection.</figcaption>
</figure>

The recording uses a demonstration inventory. The [implementation notes](/blog/posts/building-an-interactive-tui-for-terramate-stacks/) explain how the explorer resolves stack metadata.

## Support adoption alongside the tooling

I started a Terraform community channel, answered questions from beginners, and provided worked examples. That support made the conventions easier to adopt and gave me feedback about where the workflow remained confusing.

The provider registry from [Fixing and hosting a Terraform provider fork](/case-studies/fixing-and-hosting-a-terraform-provider-fork/) later added a common distribution point for custom and mirrored providers.

## What changed

The repository grew from dozens of stacks to hundreds while retaining one release process and a consistent way to discover deployments. Engineers across teams could propose infrastructure changes through the shared workflow, with reusable modules, documented conventions, and support available when the automation was not enough.
