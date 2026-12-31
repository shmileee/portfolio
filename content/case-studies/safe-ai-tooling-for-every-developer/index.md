---
title: Safe AI tooling for every developer
summary: "AI assistants use developers' AWS identities through a shared gateway. Backend permissions limit access, and playbooks guide infrastructure changes."
role: "Built the MCP gateway and signing proxy, configured restricted backends, and wrote repository guidance and supervised automation playbooks."
evidence: "The gateway covers four environments. Developers need no additional credentials for individual tools. Production deployment access is read-only, and infrastructure changes go through the existing review process."
period: 2025–2026
topics:
  - ai
  - security
  - devex
order: 17
aliases:
  - 22-safe-ai-tooling-for-every-developer
  - ai-tooling
  - a-codebase-whose-newest-users-are-ai-agents
  - 23-a-codebase-whose-newest-users-are-ai-agents
  - agent-ready-codebase
featured: true
spotlight: false
---

## Make operational access consistent across AI clients

AI assistants became more useful for operations when they could inspect deployments, dashboards, and metrics. Connecting each developer's assistant directly to every service would have scattered credentials and access configuration across laptops.

I built an MCP gateway with one endpoint per environment. MCP is the protocol assistants use to discover and call tools. Developers authenticate with their existing AWS identities, while the gateway handles the separate authentication needed to reach backend services.

The deployment covers four environments. We manage backend service credentials centrally, so developers don't need to manage separate credentials for each tool.

We keep the client configuration in the repository. I've anonymized the gateway hostname and AWS profile in this OpenCode example.

```jsonc title="opencode.jsonc"
{
  "mcp": {
    "platform-tools-dev": {
      "type": "local",
      "command": [
        "uvx", "mcp-proxy-for-aws",
        "https://gateway.dev.example.com/mcp",
        "--service", "execute-api",
        "--region", "eu-west-1",
        "--profile", "development"
      ]
    }
  }
}
```

OpenCode launches the local proxy, which signs requests using the developer's existing AWS profile. The same command works in Cursor's MCP configuration. To connect to another environment, developers change the endpoint and profile. The gateway still manages the backend credentials.

## Enforce access in the gateway and backends

The client signs its request for API Gateway using AWS SigV4. A front-door Lambda removes the incoming signing headers and signs a new request for AgentCore. AgentCore then routes tool calls through OAuth-protected target APIs and VPC proxy functions to the internal services.

<div class="diagram-exhibit" data-exhibit>
  <div class="diagram-exhibit-label">EXHIBIT — MCP GATEWAY · REQUEST PATH</div>
  <svg aria-label="An MCP client in OpenCode or Cursor uses a local AWS signing bridge to sign requests to an IAM-authorized API Gateway. A front-door function re-signs them for the AgentCore gateway, which has a JWT-protected target for each tool. The gateway reaches the Argo CD, Grafana, and Prometheus MCP services through a proxy function inside the VPC, using a separate machine-to-machine OAuth token for each target." xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 628" role="img"><defs><marker id="arrGW" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L8,4 L0,8 z" fill="var(--color-text-muted)"></path></marker></defs><rect x="140" y="10" width="320" height="58" rx="6" fill="var(--color-surface)" stroke="var(--color-accent)" stroke-width="1"></rect><text x="300" y="33" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="13" font-weight="500" fill="var(--color-text)">OpenCode or Cursor</text><text x="300" y="51" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10.5" fill="var(--color-text-subtle)">MCP client</text><path d="M300,68 L300,92" stroke="var(--color-border)" stroke-width="1.2" fill="none" marker-end="url(#arrGW)"></path><rect x="140" y="94" width="320" height="40" rx="6" fill="var(--color-surface)" stroke="var(--color-accent)" stroke-width="1"></rect><text x="300" y="119" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="13" font-weight="500" fill="var(--color-text)">local AWS signing bridge</text><path d="M300,134 L300,158" stroke="var(--color-border)" stroke-width="1.2" fill="none" marker-end="url(#arrGW)"></path><rect x="140" y="160" width="320" height="58" rx="6" fill="var(--color-surface)" stroke="var(--color-accent)" stroke-width="1"></rect><text x="300" y="183" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="13" font-weight="500" fill="var(--color-text)">API Gateway</text><text x="300" y="201" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10.5" fill="var(--color-text-subtle)">IAM-authorized</text><path d="M300,218 L300,242" stroke="var(--color-border)" stroke-width="1.2" fill="none" marker-end="url(#arrGW)"></path><rect x="140" y="244" width="320" height="58" rx="6" fill="var(--color-surface)" stroke="var(--color-accent)" stroke-width="1"></rect><text x="300" y="267" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="13" font-weight="500" fill="var(--color-text)">Front-door Lambda</text><text x="300" y="285" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10.5" fill="var(--color-text-subtle)">re-signs for the gateway service</text><path d="M300,302 L300,326" stroke="var(--color-border)" stroke-width="1.2" fill="none" marker-end="url(#arrGW)"></path><rect x="140" y="328" width="320" height="40" rx="6" fill="var(--color-surface)" stroke="var(--color-accent)" stroke-width="1"></rect><text x="300" y="353" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="13" font-weight="500" fill="var(--color-text)">AgentCore gateway</text><path d="M300,368 L300,392" stroke="var(--color-border)" stroke-width="1.2" fill="none" marker-end="url(#arrGW)"></path><rect x="140" y="394" width="320" height="58" rx="6" fill="var(--color-surface)" stroke="var(--color-accent)" stroke-width="1"></rect><text x="300" y="417" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="13" font-weight="500" fill="var(--color-text)">Per-target API</text><text x="300" y="435" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10.5" fill="var(--color-text-subtle)">JWT protected</text><path d="M300,452 L300,476" stroke="var(--color-border)" stroke-width="1.2" fill="none" marker-end="url(#arrGW)"></path><rect x="140" y="478" width="320" height="58" rx="6" fill="var(--color-surface)" stroke="var(--color-accent)" stroke-width="1"></rect><text x="300" y="501" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="13" font-weight="500" fill="var(--color-text)">Proxy Lambda</text><text x="300" y="519" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10.5" fill="var(--color-text-subtle)">in VPC</text><path d="M300,536 L300,560" stroke="var(--color-border)" stroke-width="1.2" fill="none" marker-end="url(#arrGW)"></path><rect x="140" y="562" width="320" height="58" rx="6" fill="var(--color-surface)" stroke="var(--color-accent)" stroke-width="1"></rect><text x="300" y="585" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="13" font-weight="500" fill="var(--color-text)">Argo CD · Grafana · Prometheus</text><text x="300" y="603" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10.5" fill="var(--color-text-subtle)">MCP services</text><rect x="500" y="319" width="210" height="58" rx="6" fill="var(--color-surface)" stroke="var(--color-accent)" stroke-width="1" stroke-dasharray="4 4"></rect><text x="605" y="342" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="13" font-weight="500" fill="var(--color-text-body)">OAuth</text><text x="605" y="360" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10.5" fill="var(--color-text-subtle)">machine-to-machine</text><path d="M460,348 L498,348" stroke="var(--color-border)" stroke-width="1.2" fill="none" stroke-dasharray="3 4" marker-end="url(#arrGW)"></path><text x="605" y="393" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="10" letter-spacing="0.06em" fill="var(--color-text-muted)">per-target token</text></svg>
</div>

Re-signing is necessary because the client signature is bound to the public host and service. Passing it unchanged to AgentCore would fail authentication.

The backend configuration limits what callers can do after authentication.

**Production deployment backend.** Tools provide read-only access.

**Dashboard backend.** Only selected tool groups are available, and writes are disabled.

**Developer access.** The existing identity platform grants access.

**Committed client configuration.** Development is enabled by default. Developers must opt in to production.

After one upstream upgrade, the dashboard MCP server rejected requests that carried the gateway hostname. I adjusted its host check for the internal proxy path while retaining origin validation and gateway authentication. The distinction between these checks mattered more than simply making the error disappear.

## Give agents the repository context they need

I wrote `AGENTS.md` guidance for the core platform repositories. It covers details an agent could miss when reading a single file, including contracts that other repositories depend on, generated paths, access conventions, and changes that need coordination.

For example, external-secret resources in the Kubernetes repository use a Vault role declared in the Terraform repository. Renaming that role can break those resources even if the Kubernetes files stay the same. The guidance names that contract and points to both sides, so an agent can identify the coordination required before editing.

Nested guidance keeps component-specific rules close to the code. Committed client configurations point assistants at the gateway, making the configured tool path available when work starts.

These instructions guide agent behavior. The backend permissions and deployment controls enforce the access boundaries.

## Encode recurring work in supervised playbooks

I also wrote playbooks for dependency updates, stack migrations, and image maintenance. Each playbook sets limits based on what can go wrong.

**Dependency update.** Inspect the actual plan or rendered diff. Stop after a limited number of repair attempts.

**Stack migration.** Copy the state to the new backend, retain the old object, and accept only the expected tag changes.

**Image maintenance.** Publish changed content under a new immutable version.

The stack-migration runbook makes the stopping condition concrete. Copy the state before opening the pull request. Atlantis runs the plan automatically, and an empty destination would make it look as though every resource needed to be created. Preserve module and provider versions during the move. The acceptance check permits only the expected `tags` and `tags_all` changes. It rejects any plan that would create, replace, or destroy resources or change other attributes. An unexpected diff starts an investigation into provider drift, aliases, module paths, or backend selection.

Campaigns run as reviewable pull requests through the [existing infrastructure workflow](/case-studies/making-infrastructure-changes-boring/). Plans, diffs, and CI results provide the evidence. Runbooks live beside the code, and autofix commits carry a marker to prevent the checks from repeatedly triggering themselves.

## What changed

Developers gained a consistent way to connect assistants to operational data using identities they already had. We now keep instructions and stopping conditions for recurring tasks under version control. Production tool restrictions and the existing review process still govern what can change.
