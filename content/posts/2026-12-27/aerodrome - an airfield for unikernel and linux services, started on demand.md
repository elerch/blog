---
title: "aerodrome - an airfield for unikernel and linux services, started on demand"
date: 2026-12-27T13:16:27-08:00
draft: false
---

aerodrome - an airfield for unikernel and linux services, started on demand
==

I've long been fascinated by small, optimized code. This has led to other
fascinations, with unikernels and serverless operation. I've long followed [AWS
Lambda](https://aws.amazon.com/lambda/), [Unikraft](https://unikraft.org/),
[Nanos](https://nanos.org/), but I also like open source and the ability to
self-host.

Fast forward to 2026, and while I don't have the time to implement these things
on my own, I understand exactly what I want, and AI has gotten capable enough,
specifically with [Opus 5.5](https://www.anthropic.com/news/claude-opus-5-5),
to build it at my direction. My timing couldn't have been better, with
[security
findings](https://www.theguardian.com/commentisfree/2026/dec/08/ai-cryptography-digital-security)
and [exploits on the
rise](https://www.petervijeh.com/projects/hacks-and-outages) in late 2026.

Earlier this year, at my direction, Opus created a system I call
[aerodrome](https://git.lerch.org/lobo/aerodrome). The goal originally was to
create a system as easy to use as docker, but able to host static binaries run
by the [nanos unikernel](https://github.com/nanovms/nanos). Each
"[flight](https://git.lerch.org/lobo/aerodrome/src/branch/master/docs/glossary.md#concepts)"
in aerodrome can be
[snapshotted](https://github.com/firecracker-microvm/firecracker/blob/main/docs/snapshotting/snapshot-support.md)
after a period of time, then launched/re-launched when a request comes in,
allowing me to self-host services without using CPU or memory, unless they are
in active use.

Later, the scope expanded significantly, and the system can now run linux-based
services as well as dynamically linked executables. It is all managed by
[firecracker](https://firecracker-microvm.github.io/) with a system that
assumes hostile intent from guests and the Internet alike. Of course, no
serverless system is truly serverless, so three small processes are all it
takes to run the system.
[Tower](https://git.lerch.org/lobo/aerodrome/src/branch/master/docs/architecture.md#the-parts)
listens and routes requests to servers, hangar manages the flights, and
groundcrew manages the network. [OCI](https://opencontainers.org/) (docker
images) are now
[supported](https://git.lerch.org/lobo/aerodrome/src/branch/master/docs/runbook.md#fly-a-container-image),
and you can
"[barnstorm](https://git.lerch.org/lobo/aerodrome/src/branch/master/docs/runbook.md#run-a-program-to-completion)"
processes to run a one-shot command, analogous to [docker
run](https://docs.docker.com/reference/cli/docker/container/run/), but
protected by [KVM](https://linux-kvm.org/). aerodrome is, in practice, a bit of
a cross between docker and "self-hosted [fly.io](https://fly.io/)". The
interface and architecture draw from both, in addition to AWS Lambda.

Security is by design, baked into the architecture. aerodrome was originally a
way to run and test agent-produced code. So the design includes a default-deny
[nftables](https://netfilter.org/projects/nftables/) perimeter and network
egress only available through an opt-in. Structurally, groundcrew is a separate
process specifically to ensure it is the only privileged daemon, with its
privileges limited strictly to
[CAP_NET_ADMIN](https://man7.org/linux/man-pages/man7/capabilities.7.html).
Each firecracker instance has its own uid, and humans need to approve each
public host. Secrets are sealed to the host the flight runs on, with a
potential future customs process that conceptually is similar to [fly.io
tokenizer](https://github.com/superfly/tokenizer).

The system is not without limitations. It is [restricted to x86-64 Linux with
KVM](https://git.lerch.org/lobo/aerodrome/src/branch/master/docs/decisions.md#x86_64-only)
for two reasons. Firecracker aarch64 support assumes Linux. Nanos aarch64
support is restricted to QEMU and UEFI. Another restriction is that Nanos uses
a unique filesystem called
[TFS](https://github.com/nanovms/nanos/blob/master/src/fs/tfs.c) that from a
practical perspective, limits the system from copying individual files into
live
"[holds](https://git.lerch.org/lobo/aerodrome/src/branch/master/docs/architecture.md#a-hold-in-and-out)".
The biggest day-to-day restriction is host directory support, like docker
volume mounts. You can still mount a hold into the VM, but sharing a directory
with the host is [not supported in
Firecracker](https://github.com/firecracker-microvm/firecracker/issues/1180)
for security reasons, and those reasons make sense, so no attempt has been made
to work around that.

This project started in October, and two months later, I have 4 self-hosted
Linux flights in production, 5 self-hosted nanos flights in production, and
several batch jobs that run periodically all using aerodrome. Linux provides
the compatibility, and nanos the speed and reduced security surface area when a
service can support it. [wttr.lerch.org](https://emil.lerch.org/wttr.in/) was
the first flight, and uses nanos, without any source code change required, and
without it having been designed for nanos.

I'm excited about the project, and looking forward to potentially upstreaming
some of the [nanos
patches](https://git.lerch.org/lobo/aerodrome/src/branch/master/build/nanos.patch)
over time. I think it solves some real issues, and it works well. [Give it a
try](https://git.lerch.org/lobo/aerodrome#build). You can [install with a `curl
|sh`](https://git.lerch.org/lobo/aerodrome/src/branch/master/docs/runbook.md#install)
or clone and use `mise install` followed by `zig build run` to start a
simulator, without root.

AI Disclosure: I use AI heavily in coding, but blog authoring is all human at
keyboard. AI assistance used to add links and critique my work only.
