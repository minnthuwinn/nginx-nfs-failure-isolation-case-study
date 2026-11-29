# Implementation and service isolation

## Changes performed

The existing origin servers were retained. On each origin:

- The default NGINX service serves Storage-A only.
- A separate NGINX configuration and systemd service serve Storage-B.
- The second instance has an independent master, worker pool, PID file and listening port.
- Storage-specific locations no longer share the same worker pool.
- CDN routing directs requests to the corresponding storage-specific upstream while preserving existing authentication and caching behavior.

Two virtual hosts within a single NGINX instance can separate request routing, but they still share the instance's worker processes. Independent instances provide a distinct process and service lifecycle boundary without adding physical servers.

## Boundaries and safeguards

A configuration split is not a substitute for resilient NFS connectivity or storage redundancy. It cannot guarantee complete isolation of shared CPU, memory, file descriptors, network or kernel resources. Service configuration must also avoid shared PID files, listener collisions and accidental includes of storage-specific paths.

The [templates](../examples/README.md) illustrate the approach only. Exact production listener values, cache settings, authentication logic, filesystem paths and systemd parameters are excluded. The load balancer's detailed configuration is not reproduced.
