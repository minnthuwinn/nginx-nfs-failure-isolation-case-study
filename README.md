# IP-003 — NGINX Origin Isolation After NFS Storage Failure

**Project type:** Anonymized production incident and remediation case study

## Challenge

A previously stable media delivery infrastructure began returning recurring HTTP 504 Gateway Timeout errors. NGINX appeared active under systemd, but restarting the origin service provided only temporary relief. An outage affecting one NFS-backed storage dependency also affected access to otherwise healthy content.

## My contribution and outcome

I investigated Linux process states and service termination logs, correlated the incident with unavailable NFS storage, and implemented separate NGINX instances on the existing origin servers. I separated the storage-specific worker pools, service lifecycles and CDN routing.

The production changes were completed and I tested failure isolation: content on healthy storage remained accessible during the other storage's failure. At the time of my follow-up, the original shared-service incident had not recurred. These outcomes are based on my first-hand operational account, not independent testing or a measured availability guarantee.

## Root cause at a glance

```mermaid
flowchart TD
    A["Storage-B network failure"] --> B["Blocked NFS RPC operations"]
    B --> C["NGINX workers in D state"]
    C --> D["Shared worker pool loses serving capacity"]
    D --> E["Upstream response delays"]
    E --> F["CDN returns HTTP 504"]
```

The worker-pool impact is strongly supported by the incident observations; the exact filesystem operation of every worker was not established.

## Corrective architecture

Two independent NGINX master processes and worker pools serve separate storage dependencies on each existing origin server. Each has its own configuration, listening endpoint, PID file and systemd service lifecycle. CDN requests are routed by media prefix, retaining authentication and caching behavior. Separate virtual hosts inside one NGINX instance would still share the worker pool.

See [before and after architecture](docs/architecture.md).

## Engineering documentation

- [Incident timeline and root-cause analysis](docs/root-cause-analysis.md)
- [Implementation and service isolation](docs/implementation.md)
- [Validation and results](docs/validation-and-results.md)
- [Troubleshooting runbook](docs/troubleshooting-runbook.md)
- [Engineering lessons](docs/lessons-learned.md)
- [Illustrative configuration templates](examples/README.md)

## Evidence and confidentiality

The case study is based on a real production incident and subsequent author-confirmed deployment and tests. Original configurations, raw logs, customer identifiers, production addresses, port numbers, paths and authentication details are not included. All examples are newly written, illustrative templates, not copies of production files. They require adaptation and separate testing before use.

The load balancer appears as a logical architecture component; its exact implementation and configuration changes are not documented. No exact recovery duration, traffic volume, downtime reduction or independently audited result is asserted.
