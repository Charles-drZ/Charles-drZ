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

[glassoft.hu](https://glassoft.hu) · [LinkedIn](https://linkedin.com/in/charles-drzs)

</div>

---

## About

My main project is **GlassBox**, an iOS and watchOS wellbeing product, which I am preparing for release. **GlassPort**, a native macOS developer workspace, is paused until GlassBox ships. I focus on platform integrations, state and persistence, application lifecycle, and testing that distinguishes a successful build from observed behavior.

My professional background is in telecommunications, device management and systems integration. I bring that experience into native Apple development through disciplined debugging, explicit state modeling and recovery-oriented engineering.

## Products

### [GlassBox: iOS & watchOS](https://github.com/Charles-drZ/glassbox-showcase)

A wellbeing and productivity app for iPhone and Apple Watch: tasks, habits, mood, journal and meditation, built around a calm, non-manipulative product philosophy. It treats user data as something to protect, not to reconstruct.

**Swift · SwiftUI · SwiftData · CloudKit · HealthKit · StoreKit 2 · watchOS**

**Status:** In TestFlight, being prepared for the App Store.

[Product overview and real iPhone screenshots](https://github.com/Charles-drZ/glassbox-showcase) · [Habits engineering case study](https://github.com/Charles-drZ/glassbox-showcase/blob/main/docs/habits-week-evidence.md)

### GlassBox Settle: Apple Watch

A standalone meditation app for Apple Watch.

**Swift · SwiftUI · HealthKit · watchOS**

**Status:** In preparation for the App Store.

### [GlassPort: Native macOS](https://github.com/Charles-drZ/glassport-showcase) (paused)

A native developer workspace that brings local shells, SSH connections and terminal sessions into one AppKit application.

**Swift · AppKit · SwiftTerm · PTY · system OpenSSH**

**Status:** Paused until GlassBox ships. The accepted foundation restores persistent workspace intent while starting fresh terminal processes. Draft features are not presented as shipped.

[Project overview](https://github.com/Charles-drZ/glassport-showcase) · [Architecture note](https://github.com/Charles-drZ/glassport-showcase/blob/main/docs/native-workspace-architecture.md)

## Technical focus

| Platform & UI | State & data | Quality & delivery |
| --- | --- | --- |
| SwiftUI, AppKit, UIKit | SwiftData, CloudKit | XCTest, Swift Testing |
| watchOS, HealthKit | Persistence and recovery | `.xcresult` evidence |
| StoreKit 2 | Explicit state modeling | Physical-device validation |
| Native platform conventions | Data integrity | Xcode Cloud |

## Engineering evidence

The core product source is private. These public studies explain specific decisions, validation evidence and limitations. They do not claim to be independently inspectable source code.

- **[Habits: showing only what the data proves](https://github.com/Charles-drZ/glassbox-showcase/blob/main/docs/habits-week-evidence.md)**: SwiftUI weekly history, unknown states, persisted evidence and focused regression checks.
- **[GlassPort workspace persistence](https://github.com/Charles-drZ/glassport-showcase/blob/main/docs/native-workspace-architecture.md)**: restoring semantic layout without serializing processes, PTYs or SSH authentication.
- **[Settle on Apple Watch](https://github.com/Charles-drZ/glassbox-showcase/blob/main/docs/settle-watchos.md)**: session continuity, HealthKit and device validation boundaries.

## How I develop

I build with two AI agents, **Claude and Codex**, in a ticket-first, evidence-gated process. Claude coordinates the work, develops, reviews and integrates. Codex is an equal developer and independent reviewer. No agent accepts its own work. I decide what the product is, what gets accepted and every irreversible step.

Builds and tests run in Xcode Cloud. A test run counts as a pass only for a known commit with real result counts. Compilation, tests, behavior observed on a physical iPhone and product acceptance are four separate claims.

[How I build with Claude and Codex](https://github.com/Charles-drZ/glassbox-development-workflow)

## Beyond Apple platforms

My focus is native Apple development. These projects show how I approach systems, tooling and operations more broadly:

- **[Raspberry Pi infrastructure](https://github.com/Charles-drZ/raspberry-home-showcase)**: self-hosted, local-first home automation and operations.
- **Web development**: [glassoft.hu](https://glassoft.hu) · [case study](case-studies/glassoft-web.md).

**Additional engineering notes:** [all notes](engineering-notes/README.md) · [infrastructure](case-studies/glassoft-infrastructure.md)

---

<sub>Portfolio reviewed: December 2026. Public case studies do not publish private product source, configuration, credentials or user data.</sub>
