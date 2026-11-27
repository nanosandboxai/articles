---
title: "Every Language, Every Agent, Real Walls: Nanosandbox v0.3.0"
type: article
date: 2026-11-27
description: "v0.3.0 brings eight official SDKs, eleven sandboxed coding agents and a full microVM lifecycle. Here is what changed, why it matters, and why Windows waits."
tags: [release, sdk, agents, sandboxing, microvm]
author: "Nanosandbox Team"
---

# Every Language, Every Agent, Real Walls: Nanosandbox v0.3.0

*AI coding agents no longer just suggest code. They run it. v0.3.0 gives every one of them a real, hardware-isolated machine of its own, and lets you create that machine from eight programming languages.*

---

## The 30-Second Version

- **Eight official SDKs.** Create and control a sandbox from Rust, Python, TypeScript, Go, Ruby, Java, C# or Kotlin.
- **Eleven coding agents, ready to run in a cage.** Claude, Codex, Goose, Cursor, OpenCode, Aider, Gemini, Crush and three `oh-my-*` agents.
- **A real machine lifecycle.** Pause, resume, restart, stop and kill a sandbox, just like a computer.
- **Plain images.** Use the container images you already have. Nothing to customize.
- **Windows is postponed.** We explain why below.

If you run AI agents on real code, this release is for you.

---

## Why an Agent Needs Walls

Think of an AI coding agent as a brilliant new contractor. It works fast, it never sleeps, and it can do a week of work in an afternoon. It also sometimes misunderstands what you asked. And anyone who can slip it a note, hidden in a web page or a README, can try to give it new instructions.

You would not hand that contractor the keys to your house. You would give them their own workshop. It has everything they need for the job, and a locked door between it and everything else you own.

That is what Nanosandbox does. Each agent runs inside its own *microVM*, a small virtual computer with its own operating system kernel. The processor itself enforces the wall between the agent and your laptop. It is not a set of software rules that a clever exploit could talk its way around.

We explained this idea in depth in [How We See Sandboxing Today](/articles/how-we-see-sandboxing-today). This article is about what is new.

---

## What's New in v0.3.0

### 1. Eight SDKs: A Sandbox From Your Own Code

**What it is.** Until now, you used Nanosandbox from the terminal. With v0.3.0, your own program can ask for a sandbox. An *SDK* (software development kit) is a library you add to your project. With it, your code can create a microVM, run commands in it, read its files and shut it down.

**Why it matters.** Many teams are not just *using* AI agents. They are *building* with them: agent platforms, evaluation pipelines, CI jobs that let a model fix failing tests. Those teams need isolation inside their own software, in the language they already write. Now they have it.

| Language | Install |
|---|---|
| Python | `pip install nanosandbox-sdk` |
| TypeScript / Node | `npm install nanosandbox-sdk` |
| Go | `go get github.com/nanosandboxai/nanosandbox/sdk/go` |
| Rust | `cargo add nanosandbox-sdk` |
| Ruby | `gem install nanosandbox-sdk` |
| C# / .NET | `dotnet add package Nanosandbox.Sdk` |
| Java | `ai.nanosandbox:nanosandbox-sdk` (Maven Central) |
| Kotlin | `ai.nanosandbox:nanosandbox-sdk-kotlin` (Maven Central) |

Here is the whole idea in Python:

```python
from nanosandbox import ManagedRuntime, SandboxClient

with ManagedRuntime() as rt:
    client = SandboxClient.connect(str(rt.socket))
    box = client.create({"image": "library/alpine:latest", "name": "demo"})
    print(box.exec("echo", ["hello from a microVM"])["stdout"])
```

There is no separate install step. The first time you use an SDK, it downloads the matching Nanosandbox runtime, pinned to the SDK's version, and starts it for you.

```archify
src: /diagrams/v0-3-0-sdk-sequence.html
title: What happens when your code asks for a sandbox
height: 720
```

**The expert detail.** All eight SDKs are thin clients over one versioned protocol (`nanosb-protocol` v1.0.0). None of them runs a virtual machine itself. They all talk to the same runtime, and they all pass the same shared test suite of 40 conformance scenarios. In practice, that means a sandbox behaves the same way whether you created it from Python or from Java.

### 2. Eleven Coding Agents, Ready to Cage

**What it is.** Nanosandbox now runs the agents people actually use, each in its own microVM:

| | | | |
|---|---|---|---|
| Claude | Codex | Goose | Cursor |
| OpenCode | Aider | Gemini | Crush |
| oh-my-openagent | oh-my-codex | oh-my-claude | |

**Why it matters.** Most teams do not pick one agent and stop. They try several, and they run them side by side. Your protection should not depend on which agent you happen to choose today.

Starting one takes a single line:

```bash
nanosb --sandbox claude
```

**The expert detail.** Every agent has its own small rituals: a "do you trust this folder?" prompt, a browser sign-in, an API key. Nanosandbox handles them per agent. Because each agent works on a disposable copy of your project, the trust prompt is accepted for you. Agents that support browser sign-in open the login page automatically, and Nanosandbox forwards the login callback into the VM so it simply works. You also choose how much freedom each agent gets:

```bash
/add claude --permissions accept-edits
```

`default` and `accept-edits` keep a human in the loop for edits. `allow-all` lets the agent work unattended, which is far less frightening when it is inside a microVM.

### 3. A Real Machine Lifecycle

**What it is.** A sandbox now behaves like a real computer, through every layer: the command line, the protocol and all eight SDKs.

| Action | What happens |
|---|---|
| `nanosb pause <sandbox>` | Freezes the machine. Nothing runs, nothing is lost. |
| `nanosb resume <sandbox>` | Picks up exactly where it stopped. |
| `nanosb restart <sandbox>` | Reboots the machine. |
| `nanosb stop <sandbox>` | Shuts it down. |
| kill (protocol and SDKs) | Ends it now: gracefully, or by force. |

```archify
src: /diagrams/v0-3-0-lifecycle.html
title: Every state a sandbox can be in
height: 520
```

**Why it matters.** Agent sessions can run for hours. Being able to pause one is like closing a laptop lid instead of pulling out the power cord. You keep its state, free up the machine for something else, and come back later.

**The expert detail.** We made the "kill" contract deliberately strict. A sandbox can be asked to stop gracefully (`SIGTERM`) or be stopped immediately (`SIGKILL`). Nothing else. Vague signals lead to vague outcomes, and in security tooling you want to know exactly what happened.

### 4. Plain Images, No Customization

**What it is.** You can run ordinary container images (*OCI images*, the same format Docker uses) without baking anything special into them. Nanosandbox talks to the machine through its own channel, so the image stays exactly as you built it.

**Why it matters.** Less setup, and fewer custom pieces that can drift out of date or break.

### 5. Configuration You Can Review

**What it is.** Agents, their tools (*MCP servers*) and their skills are described in one file, `sandbox.yml`. To change something, you edit the file and run:

```bash
nanosb apply
```

**Why it matters.** Changes are visible, reviewable and repeatable, the same way teams already manage their infrastructure. Nothing about an agent's setup changes quietly while it is running.

### 6. Open Registries

The list of supported agents, images, tools and models is now open source, including a catalog of which model providers each agent can use. Anyone can read it, reuse it or suggest an addition.

---

## What We Postponed: Windows

Windows support is postponed. The work is archived, not deleted.

Here is the honest reason. Supporting Windows meant maintaining our own modified copies of several core components, including the virtualization library at the heart of Nanosandbox. Those copies made every upgrade slow and risky. They also kept us from using the official versions that the open-source community maintains and reviews.

Removing them let us build on those official versions, upgrade everything in this release, and ship faster and more safely on macOS and Linux. We would rather do two platforms properly than three platforms badly.

If you are on Windows, follow the project on [GitHub](https://github.com/nanosandboxai/nanosandbox). We will share news here when that changes.

---

## Under the Hood, in Plain Words

*You can skip this section. Everything above makes sense without it.*

```archify
src: /diagrams/v0-3-0-architecture.html
title: From your code to the agent's microVM
height: 620
```

- **microVM**: a small virtual computer that starts in a fraction of a second and has its own kernel.
- **Hypervisor**: the part of your computer's processor and operating system that keeps virtual machines apart (Hypervisor.framework on macOS, KVM on Linux).
- **libkrun**: the open-source library that starts and runs each microVM.
- **Protocol**: the shared language that every SDK and the command line use to talk to the runtime.
- **OCI image**: the standard container image format, the same one Docker uses.

---

## Try It in Five Minutes

Nanosandbox runs on macOS on Apple Silicon and on Linux x86_64 with KVM.

```bash
# 1. Install
curl -fsSL https://github.com/nanosandboxai/nanosandbox/releases/latest/download/install.sh | bash

# 2. Check that your machine is ready
nanosb doctor

# 3. Pull an agent image
nanosb pull ghcr.io/nanosandboxai/nanosandbox/claude:latest

# 4. Start it in its own microVM
nanosb --sandbox claude
```

Prefer code? Install the SDK for your language from the table above and run the Python example. It sets up everything it needs on first use.

---

## Upgrading From v0.2

- **Configuration is now declarative.** The old in-TUI commands for adding or removing MCP servers and skills on the fly are gone. Put them in `sandbox.yml` and run `nanosb apply`. Removed commands now return a clear error instead of failing silently.
- **Permissions are explicit.** Use `--permissions default | accept-edits | allow-all` when you add an agent.
- **SDK users:** install from your language's public package registry (see the table). The runtime is downloaded and version-matched automatically.

---

## Coming Soon

- **[Custom deep agents](/coming-soon/custom-deep-agents).** Bring your own long-running agents into the same walls.
- **[The caging tournament](/coming-soon/code-agent-caging-tournament).** We let coding agents try to escape their sandboxes, in public, and publish the results.
- **[A desktop app](/coming-soon/cli-desktop-tauri).** Everything the CLI does, with a window around it.

---

## Closing Thoughts

The contractor is getting better every month. It writes more of our code, runs more of our commands, and works with less supervision. That is good news, as long as the workshop has real walls.

v0.3.0 makes those walls available to more people: from eight languages, for eleven agents, with the controls of a real machine. Pick the agent you already use, give it a microVM, and let it work.

---

## Sources

1. Nanosandbox repository README: install, usage, agents and SDKs. https://github.com/nanosandboxai/nanosandbox
2. Nanosandbox SDK overview (`sdk/README.md`): the eight SDKs, protocol v1.0.0 and `ManagedRuntime`.
3. Multi-language SDKs and conformance harness (#97); SDKs published to public registries with version-pinned runtime auto-provisioning (#206).
4. Interactive agent sandboxing: agents, TUI tabs, workspace trust and host capacity (#196); inline agent config, granular permissions and TUI reconnect (#247).
5. Real microVM lifecycle across every layer: stop, restart, pause, resume and kill (#231).
6. Zero image customization: vanilla images with console and vsock exec (#91); deploy-only TUI model (#95).
7. Open-source registries and per-agent provider and model catalog (#232).
8. Windows support archived on the `archive/windows-track` branch (tag `windows-archive-2026-10-04`), noted in the repository README.
9. [How We See Sandboxing Today](/articles/how-we-see-sandboxing-today)
