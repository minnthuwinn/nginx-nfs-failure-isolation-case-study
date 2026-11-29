# Before and after architecture

Logical views of the media delivery chain. Neutral labels represent component roles, not actual hostnames. The origin-to-storage links indicate logical dependencies, not physical wiring.

## Before — shared worker pools

```mermaid
flowchart TD
    L["Load Balancer"] --> C1["CDN-A"]
    L --> C2["CDN-B"]
    C1 --> O1["Origin-A - shared NGINX workers"]
    C2 --> O2["Origin-B - shared NGINX workers"]
    O1 --> A["Storage-A"]
    O1 --> B["Storage-B"]
    O2 --> A
    O2 --> B
```

Each origin's shared worker pool handles requests dependent on both storage systems. A blocked storage operation can reduce capacity for otherwise healthy content.

## After — storage-specific instances

```mermaid
flowchart TD
    L["Load Balancer"] --> C1["CDN-A"]
    L --> C2["CDN-B"]
    subgraph OA["Origin-A"]
        A1["NGINX instance A"]
        B1["NGINX instance B"]
    end
    subgraph OB["Origin-B"]
        A2["NGINX instance A"]
        B2["NGINX instance B"]
    end
    C1 -->|Storage-A media| A1
    C1 -->|Storage-B media| B1
    C2 -->|Storage-A media| A2
    C2 -->|Storage-B media| B2
    A1 --> SA["Storage-A"]
    A2 --> SA
    B1 --> SB["Storage-B"]
    B2 --> SB
```

CDN routing distinguishes storage-specific media prefixes. Primary origin mappings are shown; additional upstream or failover details are not specified. Load balancer configuration is intentionally outside scope.

Process isolation reduces cross-storage coupling; shared physical hosts, kernel, network and resources remain common dependencies.
