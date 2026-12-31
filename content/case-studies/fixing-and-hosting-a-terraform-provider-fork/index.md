---
title: Fixing and hosting a Terraform provider fork
summary: "I fixed a Terraform provider that was blocking team automation and built a registry to distribute the fork through normal version pins and signed releases."
role: "Forked and fixed the FireHydrant provider, reported the issues upstream, and established the internal registry and publishing workflow."
evidence: "I fixed the provider in four days and built the registry in parallel over three days. About 30 team stacks used the fork."
topics:
  - reliability
  - delivery
order: 14
aliases:
  - the-fork-that-needed-a-home
  - 18-the-fork-that-needed-a-home
  - provider-fork
featured: false
spotlight: false
---

## Restore reliable plans for team automation

Running Terraform plans for about 30 team stacks against one account exposed several problems in the FireHydrant provider. Parallel runs hit rate limits after upstream request throttling was removed. Two resources repeatedly reported changes that had already been applied, and a data source crashed when it encountered duplicate records.

The workflow in [Team setup as one pull request](/case-studies/team-setup-as-one-pull-request/) depended on those resources. I forked the provider and completed the fixes in four days.

## Address the distinct failure modes

**Rate limits during parallel plans.** A throttled HTTP client with backoff and jitter

**Repeated changes with no intended configuration difference.** Suppression of the affected phantom diffs

**Duplicate data-source records.** Deterministic duplicate handling

I reported each issue upstream with a written explanation. The fork used an explicit version suffix so consumers could identify both the upstream base and our patch revision.

Fixing the provider was only half the work. Terraform also needed a dependable way to download it.

## Distribute the fork through Terraform's normal interface

While fixing the provider, I built an internal registry in three days. A team stack could then pin the patched provider like any other dependency. I've anonymized the hostname, namespace, and suffix in this example.

```hcl title="team/terraform.tf"
terraform {
  required_providers {
    firehydrant = {
      source  = "registry.example.com/platform/firehydrant"
      version = "0.15.2-platform.5"
    }
  }
}
```

Pinning the exact version avoids ambiguity in prerelease version constraints.

Publishing starts with a version tag. CI assumes a scoped AWS role through GitHub OIDC, retrieves the GPG signing key from Secrets Manager, builds the provider binaries, and publishes them with signed checksums to object storage. The registry implements Terraform's provider protocol and returns the download locations. The publishing workflow does not need to upload through the registry's HTTP service.

This keeps static AWS credentials and the stored signing key out of CI configuration. The release job retrieves the signing key when it needs it.

## What changed

About 30 team stacks could use the repaired provider through standard Terraform configuration. The registry then expanded to host our own [environment-lifecycle provider](/case-studies/environments-you-can-create-and-destroy-with-one-command/) and mirror public providers, giving the wider repository one distribution and caching layer.
