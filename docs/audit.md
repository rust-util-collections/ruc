# Audit Findings

> Maintained by `$x-review`, `$x-fix`, `$x-commit` and `$x-overhaul`; see
> [registry rules](ai/review-core.md#audit-registry).

## Open

*None.*

---

## Won't Fix

### [HIGH] ssh: server host keys are never verified
- **Where**: `src/ssh.rs` (`RemoteHost::gen_session`)
- **What**: The helper does not authenticate the server's identity. A server impersonating the configured endpoint can complete the handshake and accept public-key authentication, then supply forged command/file results or receive uploaded contents.
- **Reason**: `handshake` and `userauth_pubkey_file` authenticate the protocol/client, while no `host_key`/`known_hosts` comparison authenticates the server. Every remote operation shares this session path. Accepted by explicit maintainer decision: SSH is an auxiliary feature and strict host-key verification is outside its intended scope; mandatory known-hosts or pinning would reject existing connections and add setup disproportionate to this helper's role. Reconsider if the maintainer requests strict server identity verification or SSH becomes a security boundary.

---

## Rejected

*None.*
