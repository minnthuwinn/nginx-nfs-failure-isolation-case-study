# Troubleshooting runbook

**Illustrative operational methodology — not a transcript of production commands.**

## Diagnose

1. Confirm which requests return 504 and compare CDN versus origin behavior using authorized synthetic requests. Check cached and uncached cases separately where practical.
2. Inspect service state and stop/start history.
3. Inspect worker process states and wait channels.
4. Identify relevant filesystem mounts and storage connectivity. Avoid broad filesystem scans when NFS is stalled.
5. Correlate findings with the upstream timeout and storage event timeline before assigning a root cause.

```sh
# Generic read-only investigation commands
systemctl status nginx
journalctl -u nginx --no-pager -n 100
ps -eo pid,ppid,stat,wchan:32,comm
findmnt -t nfs,nfs4
nfsstat -c
ss -lntp
```

These are suggested commands, not evidence that every command was executed during the incident. Some require appropriate permissions or installed utilities. Do not publish their raw output.

## Validate the remediation

- Validate each instance's configuration with `nginx -t` using its intended configuration file.
- Confirm distinct master processes, PID files and listeners.
- Confirm each origin serves only its assigned storage content.
- Verify routing, authorization behavior and cache hits/misses for representative requests.
- Check that healthy content remains available during an authorized isolated failure test; capture results and restore connectivity.
- Monitor recurrence and review shared host-level resource constraints.

Filesystem operations against an unavailable NFS mount can themselves block. A shell timeout does not guarantee termination of a process in an uninterruptible kernel wait. Avoid uncontrolled retries or destructive unmount operations. Do not restart or force-kill services blindly; follow the approved recovery procedure.
