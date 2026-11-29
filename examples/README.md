# Illustrative / Sanitized — Not Production Configuration

These newly authored templates demonstrate the service boundaries and routing relationships. They are intentionally incomplete and contain placeholders. They are not executable until adapted, and have not been separately syntax-tested or deployed. Production implementation and failure-isolation testing were reported separately.

| File | Purpose |
| --- | --- |
| [before-combined.conf](before-combined.conf) | Two storage roots sharing one origin instance |
| [storage-a.conf](storage-a.conf) | Default service's storage-specific virtual host |
| [storage-b.conf](storage-b.conf) | Separate standalone instance |
| [storage-b.service](storage-b.service) | Independent systemd service lifecycle |
| [cdn-routing.conf](cdn-routing.conf) | Storage-specific CDN upstream selection |

Placeholder ports, paths and neutral media prefixes are illustrative only. Never use angle-bracket placeholders literally. The CDN fragment omits authentication, cache keys, policies, headers, range handling and TLS; integrate and validate the existing authorized behavior before deployment. No load balancer configuration is supplied.

The standalone instance uses its own PID path and foreground process under systemd. Actual binary paths, runtime directory permissions, service user, shutdown behavior and limits must be validated in the target environment.
