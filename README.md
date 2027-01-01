<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/qedran-dark.svg">
  <img src="assets/qedran-light.svg" width="360" alt="QEDRAN — Quod Erat Demonstrandum.">
</picture>

# IPv6 Neighbor Discovery

[Qedran](https://github.com/glebvmx/rattler) · **Designed for AI. Verified by mathematics.**

Design only. No properties of this library have been proved yet. Full compiler correctness remains open.

[Русский](README.ru.md) · [Roadmap](ROADMAP.md) · [Handoff](HANDOFF.md)

IPv6 neighbor resolution for a static Qedran router. A deterministic state machine will turn validated messages, link changes and timer events into actions for the port owner.

**Planning stage.** This repository contains design and acceptance criteria. No executable, verified library or release is available yet.

Use [rattler-ip](https://github.com/glebvmx/rattler-ip) and [rattler-icmp](https://github.com/glebvmx/rattler-icmp). [Qedran NOS](https://github.com/glebvmx/rattler-nos) 0.2.0 will own the packet buffers, clock and Ethernet ports.
