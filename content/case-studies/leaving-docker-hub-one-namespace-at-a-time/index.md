---
title: Leaving Docker Hub one namespace at a time
summary: "Image rewrites at admission let Kubernetes workloads pull from our mirror before teams edited their manifests. We then canceled our Docker Hub subscription."
role: "Proposed and implemented the migration, including pull-through caches, staged rewrite policies, manifest updates, and subscription cancellation."
evidence: "The mirror served hundreds of images within weeks. We canceled the subscription and kept the rewrite rule as a fallback for old references."
topics:
  - cost
  - reliability
  - security
order: 13
aliases:
  - leaving-docker-hub-without-anyone-noticing
  - 17-leaving-docker-hub-without-anyone-noticing
  - registry-migration
featured: false
spotlight: false
---

## Remove the need for a coordinated switch

Docker Hub pricing changes prompted a review of our dependency on the service. Hundreds of image references had accumulated across cluster manifests, CI, and developer workflows. Updating them all at once would have required coordination across many teams.

I proposed and implemented a migration that separated traffic redirection from source cleanup. Workloads could begin pulling through our registry before their owners changed the manifests.

## Put a compatibility layer in front of the migration

I created pull-through cache repositories in AWS ECR for Docker Hub, then extended the pattern to other public registries. Credentials were managed centrally, lifecycle rules controlled cache growth, and organization-wide read access made the mirrors available to consumers.

Next, I introduced Kyverno mutation policies that rewrite image references when Kubernetes admits a workload. A manifest can still name a Docker Hub image while the admitted pod uses the equivalent mirror path.

<div class="diagram-exhibit" data-exhibit>
  <div class="diagram-exhibit-label">EXHIBIT — THE INVISIBLE REGISTRY SWITCH</div>
  <svg aria-label="The manifest still names a Docker Hub image. Kyverno rewrites the registry at admission, so the pod pulls from our mirror. The mirror fetches and refreshes images from Docker Hub. The policy stays in place after the manifests are migrated." xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 342" role="img"><defs><marker id="arrDH" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L8,4 L0,8 z" fill="var(--color-text-muted)"></path></marker></defs><rect x="190" y="10" width="340" height="58" rx="6" fill="var(--color-surface)" stroke="var(--color-accent)" stroke-width="1"></rect><text x="360" y="33" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="13" font-weight="500" fill="var(--color-text)">Workload manifest</text><text x="360" y="51" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10.5" fill="var(--color-text-subtle)">image: docker.io/library/nginx:1.27</text><path d="M360,68 L360,90" stroke="var(--color-border)" stroke-width="1.2" fill="none" marker-end="url(#arrDH)"></path><rect x="190" y="92" width="340" height="58" rx="6" fill="var(--color-surface)" stroke="var(--color-accent)" stroke-width="1"></rect><text x="360" y="115" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="13" font-weight="500" fill="var(--color-text)">Kyverno mutation at admission</text><text x="360" y="133" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10.5" fill="var(--color-text-subtle)">registry rewritten in flight</text><path d="M530,121 L548,121" stroke="var(--color-border)" stroke-width="1.2" fill="none" stroke-dasharray="3 4" marker-end="url(#arrDH)"></path><rect x="550" y="92" width="150" height="58" rx="6" fill="var(--color-surface)" stroke="var(--color-accent)" stroke-width="1" stroke-dasharray="4 4"></rect><text x="625" y="115" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="13" font-weight="500" fill="var(--color-text-body)">Safety net</text><text x="625" y="133" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10.5" fill="var(--color-text-subtle)">kept after the sweep</text><path d="M360,150 L360,172" stroke="var(--color-border)" stroke-width="1.2" fill="none" marker-end="url(#arrDH)"></path><rect x="190" y="174" width="340" height="74" rx="6" fill="var(--color-surface)" stroke="var(--color-accent)" stroke-width="1"></rect><text x="360" y="197" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="13" font-weight="500" fill="var(--color-text)">Pod pulls from the mirror</text><text x="360" y="215" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10.5" fill="var(--color-text-subtle)">111111111111.dkr.ecr.eu-west-1.amazonaws.com/</text><text x="360" y="233" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10.5" fill="var(--color-text-subtle)">docker-hub/library/nginx:1.27</text><path d="M360,248 L360,270" stroke="var(--color-border)" stroke-width="1.2" fill="none" stroke-dasharray="3 4" marker-end="url(#arrDH)"></path><rect x="190" y="272" width="340" height="58" rx="6" fill="var(--color-surface)" stroke="var(--color-accent)" stroke-width="1" stroke-dasharray="4 4"></rect><text x="360" y="295" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="13" font-weight="500" fill="var(--color-text-body)">Docker Hub</text><text x="360" y="313" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10.5" fill="var(--color-text-subtle)">upstream cache fills and refreshes</text></svg>
</div>

I rolled the policies out one namespace at a time. Teams continued deploying while image pulls moved through the mirror, which was serving hundreds of images within weeks. The [cache configuration](/blog/posts/setting-up-pull-through-cache-repositories-in-aws-ecr/) and [rewrite policy](/blog/posts/rewriting-docker-image-registries-with-kyverno/) are documented separately.

The mirror serves cached images from our cloud account. It still needs Docker Hub to fetch new images and refresh existing ones.

## Finish the source migration without removing compatibility

Once the mirror was handling traffic, I updated the manifests in a focused sweep. The rewrite policy remained enabled to catch references that had been missed or were introduced later.

A year and a half later, I removed the migration note from the policy document. The rule stayed in place to enforce the preferred registry path.

## What changed

The Docker Hub subscription was canceled. We centralized credentials, added cache lifecycle rules, and moved Kubernetes workloads without a coordinated deployment freeze. The mirror also became the basis for distributing images from the [internal image build pipeline](/case-studies/one-build-pipeline-for-every-internal-image/).
