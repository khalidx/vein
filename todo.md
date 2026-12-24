# Protocol backlog

The [executable prototype](Vein.md) currently connects two peers. An invite grants read-only access to a welcome object. RPC references last for one request.

Check off a milestone when its acceptance test passes. Keep the implementation, explanation, and repeatable tests together in the executable document.

- [ ] **1. Multi-peer networks** — Let three or more devices join one named network, discover each other, and communicate concurrently. Verify that one device leaving does not interrupt the others.
- [ ] **2. Delegatable capabilities** — Let Alice grant Bob the right to share one read-only object with Carol. Verify that Carol cannot access sibling objects or widen the grant, and that revocation stops future calls.
- [ ] **3. Persistent device identities** — Enroll a device once and authenticate it again after a restart without a new invitation. Verify that a revoked device cannot reconnect. Use established identity and secure-storage libraries.
- [ ] **4. Streaming capabilities** — Stream a file or live feed through a granted object. Verify that a slow reader keeps memory use bounded and that cancellation releases resources on both peers.
- [ ] **5. Automatic connectivity** — Discover direct routes, traverse NAT where possible, and fall back to a relay. Test a direct connection, a relay-only connection, and recovery after a network change.
- [ ] **6. Cross-peer promise routing** — Let a caller pass a producer’s promised result to an authorized consumer. Verify that the payload travels directly between those peers, that the caller receives completion or failure, and that no unrelated access is granted.
