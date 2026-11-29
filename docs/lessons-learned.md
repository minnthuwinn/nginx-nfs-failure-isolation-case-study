# Engineering lessons

- Process health and application health are different. A running service can fail to serve requests.
- Trace upstream timeout symptoms through application processes, kernel waits and storage dependencies.
- Separate virtual hosts are not separate worker pools.
- Align service boundaries with storage dependencies to reduce the blast radius of a blocked backend.
- Preserve authentication, cache and URL behavior when changing upstream routing.
- Test the healthy path during a dependency failure, not only recovery of the failed path.
- Distinguish author-observed production outcomes from independent evidence and future validation recommendations.

This case study documents incident resolution and mitigation, not a guarantee against all NFS or host-level failures.
