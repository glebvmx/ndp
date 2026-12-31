# rattler-ndp

[Русский](README.ru.md) · [Roadmap](ROADMAP.md) · [Handoff](HANDOFF.md)

IPv6 neighbor resolution for a static Rattler router. A deterministic state machine will turn validated messages, link changes and timer events into actions for the port owner.

**Planning stage.** This repository contains design and acceptance criteria. No executable, verified library or release is available yet.

Use [rattler-ip](https://github.com/glebvmx/rattler-ip) and [rattler-icmp](https://github.com/glebvmx/rattler-icmp). [Rattler NOS](https://github.com/glebvmx/rattler-nos) 0.2.0 will own the packet buffers, clock and Ethernet ports.
