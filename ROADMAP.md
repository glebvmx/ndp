# rattler-ndp roadmap

[Overview](README.md) · [Next task](HANDOFF.md)

## 0.1.0 · Neighbors on a static IPv6 link

- [ ] **Messages.** Parse and generate Neighbor Solicitation and Neighbor Advertisement. Discard NS and NA containing an IPv6 Fragment header. Require a validated ICMPv6 checksum, Hop Limit 255, code zero, a non-multicast target and well-formed options. Test unspecified sources, zero-length options, multicast destinations and Solicited/Override flags.
- [ ] **Address ownership.** Derive solicited-node multicast addresses. Support link-local scope and duplicate address detection (DAD). A tentative address cannot source ordinary traffic. Duplicate detection must prevent activation.
- [ ] **Reachability.** Drive INCOMPLETE, REACHABLE, STALE, DELAY and PROBE from explicit time and confirmations. Bound retries and pending work. Resolve, expire or cancel each queued ticket exactly once.
- [ ] **Isolation.** Key state by routing instance, interface ID, interface generation and IPv6 address. Reject stale events. Fence pending work before moving or reusing a port.
- [ ] **Proof targets.** Show malformed input cannot install a binding, stale generations cannot release a ticket, and bounded retries terminate under advancing time. Check against independent Go traces.

## Later

Track Router Solicitation, Router Advertisement, redirects and SLAAC separately. The first consumer uses configured addresses and static routes.

## Specifications

[Neighbor Discovery](https://www.rfc-editor.org/rfc/rfc4861#section-7) · [Duplicate address detection](https://www.rfc-editor.org/rfc/rfc4862#section-5.4) · [Fragmented ND](https://www.rfc-editor.org/rfc/rfc6980)

## Acceptance for the first library release

- [ ] Publish a Bazel module named `rattler_ndp` with an external consumer example. Pin every dependency by version, source revision and digest. Keep clocks, sockets and operating system calls outside the protocol library.
- [ ] Specify public input limits and errors. Check contracts with AnTT and retain at least one deliberately false contract that fails at its stated goal. Document assumptions and unproved properties.
- [ ] Run the same valid and rejected inputs through Rattler and an independent Go reference. Compare bytes, outcomes and state changes where applicable. Keep deterministic vectors, fuzz regressions and benchmark inputs.
- [ ] Run portable checks on GitHub and proof checks in an isolated test environment after independent review of the exact revision. Record revision, logs, one versioned archive and its SHA-256. Verify the archived consumer before claiming compatibility.
