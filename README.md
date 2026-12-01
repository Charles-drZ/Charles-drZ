<div align="center">

# Károly Henrik Darázsi

### Apple Platform Developer

**iOS · watchOS · macOS**

I build independent native applications for Apple's platforms, with a systems-integration engineer's attention to state, lifecycle and evidence.

![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-0A84FF?style=flat-square&logo=swift&logoColor=white)
![AppKit](https://img.shields.io/badge/AppKit-1D1D1F?style=flat-square&logo=apple&logoColor=white)
![Xcode](https://img.shields.io/badge/Xcode-147EFB?style=flat-square&logo=xcode&logoColor=white)
![watchOS](https://img.shields.io/badge/watchOS-1D1D1F?style=flat-square&logo=apple&logoColor=white)
![HealthKit](https://img.shields.io/badge/HealthKit-FF2D55?style=flat-square&logo=apple&logoColor=white)

[LinkedIn](https://linkedin.com/in/charles-drzs) · [GitHub](https://github.com/Charles-drZ)

</div>

---

## About

My main projects are **GlassBox**, an iOS and watchOS wellbeing product, and **GlassPort**, a native macOS developer workspace. I focus on platform integrations, state and persistence, application lifecycle, and testing that distinguishes a successful build from observed behavior.

My professional background is in telecommunications, device management and systems integration. I bring that experience into native Apple development through disciplined debugging, explicit state modeling and recovery-oriented engineering.

## Products

### [GlassBox: iOS & watchOS](https://github.com/Charles-drZ/glassbox-showcase)

A wellbeing and productivity app for iPhone, with **Settle** as a dedicated Apple Watch meditation experience. It is built around a calm, non-manipulative product philosophy and treats user data as something to protect, not to reconstruct.

**Swift · SwiftUI · SwiftData · CloudKit · HealthKit · StoreKit 2 · watchOS**

**Status:** TestFlight builds are available. The next build is the production release, currently in preparation. Not yet on the App Store.

[Product overview and real iPhone screenshots](https://github.com/Charles-drZ/glassbox-showcase) · [Habits engineering case study](https://github.com/Charles-drZ/glassbox-showcase/blob/main/docs/habits-week-evidence.md)

### [GlassPort: Native macOS](https://github.com/Charles-drZ/glassport-showcase)

A native developer workspace that brings local shells, SSH connections and terminal sessions into one AppKit application.

**Swift · AppKit · SwiftTerm · PTY · system OpenSSH**

**Status:** The accepted foundation restores persistent workspace intent while starting fresh terminal processes. Draft features are not presented as shipped.

[Project overview](https://github.com/Charles-drZ/glassport-showcase) · [Architecture note](https://github.com/Charles-drZ/glassport-showcase/blob/main/docs/native-workspace-architecture.md)

## Technical focus

| Platform & UI | State & data | Quality & delivery |
| --- | --- | --- |
| SwiftUI, AppKit, UIKit | SwiftData, CloudKit | XCTest, Swift Testing |
| watchOS, HealthKit | Persistence and recovery | `.xcresult` evidence |
| StoreKit 2 | Explicit state modeling | Physical-device validation |
| Native platform conventions | Data integrity | GitHub Actions CI |

## Engineering evidence

The core product source is private. These public studies explain specific decisions, validation evidence and limitations. They do not claim to be independently inspectable source code.

- **[Habits: showing only what the data proves](https://github.com/Charles-drZ/glassbox-showcase/blob/main/docs/habits-week-evidence.md)**: SwiftUI weekly history, unknown states, persisted evidence and focused regression checks.
- **[GlassPort workspace persistence](https://github.com/Charles-drZ/glassport-showcase/blob/main/docs/native-workspace-architecture.md)**: restoring semantic layout without serializing processes, PTYs or SSH authentication.
- **[Settle on Apple Watch](https://github.com/Charles-drZ/glassbox-showcase/blob/main/docs/settle-watchos.md)**: session continuity, HealthKit and device validation boundaries.

## How I develop

I work with AI coding agents (**Claude and Codex**) inside a ticket-first, evidence-gated process. Scope is recorded in the issue before any code is written, each ticket has one branch owner, and agents never hold device, data, merge or release authority.

A test run counts as a pass only with the tested commit SHA, the exact command, the exit code and result counts read from the `.xcresult` bundle. Compilation, assertions, behavior observed on a physical iPhone, and product acceptance are reported as four separate claims.

[Skill-guided Apple development workflow](https://github.com/Charles-drZ/glassbox-development-workflow) · [Detailed skill case study](https://github.com/Charles-drZ/glassbox-development-workflow/blob/main/docs/skill-guided-apple-development.md)

## Beyond Apple platforms

My focus is native Apple development. These projects show how I approach systems, tooling and operations more broadly:

- **[AI-agent runtime](https://github.com/Charles-drZ/glassoft-agent-runtime-showcase)**: a Go control plane for coding agents with sandboxed execution, evidence-based validation and fail-closed behavior. Ongoing.
- **[Go diagnostics](https://github.com/Charles-drZ/nodemedic-showcase)**: a local-first node diagnostics product with a single-binary Doctor, SQLite history and an HTTP API.
- **[Raspberry Pi infrastructure](https://github.com/Charles-drZ/raspberry-home-showcase)**: self-hosted, local-first home automation and operations.
- **[Web-based Swift learning project](case-studies/ai-learning-platform.md)** and **[web development](case-studies/glassoft-web.md)**.

**Additional engineering notes:** [all notes](engineering-notes/README.md) · [infrastructure](case-studies/glassoft-infrastructure.md)

---

<sub>Portfolio reviewed: December 2026. Public case studies do not publish private product source, configuration, credentials or user data.</sub>
