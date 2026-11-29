# Incident timeline and root-cause analysis

## Environment and symptoms

A load balancer distributes media requests across two CDN nodes. CDN-A primarily uses Origin-A and CDN-B primarily uses Origin-B. Origins serve content from two NFS-backed storage systems, including MP4, images, HLS playlists and segments.

The environment operated successfully for approximately three years before recurring 504 incidents.

## Investigation sequence

| Stage | Observation or action |
| --- | --- |
| Detection | Repeated CDN HTTP 504 Gateway Timeout errors |
| Initial checks | Origin NGINX service reported active |
| Temporary recovery | Restarting origin NGINX temporarily restored service |
| Process investigation | Workers appeared in Linux D state; wait channel included `rpc_wait_bit_killable` |
| Service lifecycle investigation | Workers failed to terminate normally; systemd stop timeout and forced termination were observed |
| Storage investigation | Storage-B network connectivity failure was identified |
| Impact | Requests for content on otherwise healthy Storage-A were also affected |
| Remediation | Separate storage-specific NGINX services and CDN routing |
| Follow-up | Failure isolation tested; author reports no recurrence of original incident since change |

## Evidence classification

**Observed:** recurring 504s, blocked workers, RPC-related wait channel, stop timeout, Storage-B connectivity failure and impact on Storage-A requests.

**Strongly supported:** unavailable NFS storage blocked worker operations and reduced the serving capacity of the shared NGINX worker pool, contributing to upstream timeouts.

**Not established:** exact syscall or filesystem operation for every worker, exact mount options, worker-pool saturation measurements, or a detailed packet-level timeline.

D state is a process state associated with uninterruptible waits; the state alone does not prove an NFS fault. The RPC wait channel and storage connectivity failure supply the additional context. A forced kill may not immediately remove a process blocked in a kernel wait. A service marked active is not necessarily responsive to HTTP requests.

No raw log lines or production identifiers are reproduced.
