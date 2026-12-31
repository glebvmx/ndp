# rattler-ndp handoff

**Starting point** — planning only. Target 0.1.0 is provisional until version and artifact history have been checked.

## First change

Agree the ICMPv6 input boundary with [rattler-icmp](https://github.com/glebvmx/rattler-icmp). Begin with NS/NA validation and solicited-node multicast derivation. Include IPv6 source, destination, Hop Limit, fragmentation status and link identity in the input.

## First acceptance test

Resolve 2001:db8:1::1234 on one of two ports. Expect ff02::1:ff00:1234 and Ethernet 33:33:ff:00:12:34. Reject a matching NA from the other port, a zero-length option and Hop Limit 254. A valid reply on the expected link must release the waiting packet once.

Keep the first PR small. Link its exact revision, proof report and differential test output from the [roadmap](ROADMAP.md) before checking off any item. Record the pinned dependency versions and the limits of the evidence.
