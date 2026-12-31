---
title: Absorbing an acquisition
summary: "I migrated six services from Heroku to our AWS platform in about two months. We rehearsed the database move and could reverse the DNS cutover in seconds."
role: "Led and implemented the migration, including service deployment, supporting infrastructure, database rehearsals, and cutover."
evidence: "We moved six services in about two months and closed the old hosting account. At handover, the acquired team had shared monitoring and its own alert channel."
topics:
  - delivery
  - reliability
  - cost
order: 12
aliases:
  - 16-absorbing-an-acquisition-one-engineer-one-summer-an-entire-product-moved
  - absorbing-an-acquisition-one-engineer-one-summer-an-entire-product-moved
  - acquisition-migration
featured: false
spotlight: false
---

## Bring an acquired product onto the shared platform

The acquired product ran on Heroku, while our shared platform ran on AWS. Supporting both required separate deployment workflows, tooling, and operational knowledge.

I led and implemented the migration of six services in about two months. The acquired team needed to keep shipping throughout the migration and be able to operate the services on the new platform from day one.

## Recreate the service contract before changing traffic

I wrote deployment charts for the backend API, background workers, frontend, and supporting jobs, then connected them to the existing GitOps pipeline. I also provisioned the services the application had relied on while running on Heroku, including databases with the required extensions, a cache, object storage, certificates, and secrets management.

CI runners inside the cluster let the existing repositories deploy through the shared pipeline. That allowed the team to keep working in its repositories while I prepared the new hosting environment.

The migration covered both runtime dependencies and the team's operating workflow:

**Application delivery.** Deployment charts and CI integration

**Data and dependencies.** Databases, required extensions, cache, storage, and secrets

**Traffic.** Certificates for public domains and a reversible DNS change

**Operations.** Shared dashboards and a dedicated alert channel

## Rehearse the data move, then cut over

We rehearsed database export and import, deployed to staging and production, and performed a dry run before changing DNS in a scheduled maintenance window.

The DNS change took one line of configuration, so we could reverse it in seconds. The database migration still needed its own rehearsal and maintenance window.

Preparing the deployment and monitoring workflows early meant the acquired team could keep shipping during the migration. They could use the shared operational tooling from the first day on the new platform.

## What changed

Six services moved onto the shared platform in about two months, and the old hosting account was closed. The organization had one fewer hosting environment and one fewer deployment workflow to maintain. When the product was later retired, its infrastructure could be decommissioned through the same processes as the rest of the platform.
