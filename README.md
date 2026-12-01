<div align="center">
  <img src="assets/readme-hero.svg" alt="Auto2Do — visual workflow automation" width="100%" />
  <h1>Auto2Do</h1>
  <p><strong>Build. Connect. Automate.</strong></p>
  <p>A mobile-first, node-based workflow automation app for Android.</p>
  <p>
    <a href="https://github.com/sachin35544/Auto2Do/releases"><img src="https://img.shields.io/badge/Android-Release%20APK-FF0040?style=for-the-badge&logo=android&logoColor=white" alt="Android release APK" /></a>
    <img src="https://img.shields.io/badge/Flutter-Framework-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
    <img src="https://img.shields.io/badge/Dart-3.8.1+-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" />
    <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android" />
  </p>
  <p>
    <a href="#highlights">Highlights</a> ·
    <a href="#screenshots">Screenshots</a> ·
    <a href="#how-it-works">Architecture</a> ·
    <a href="#tech-stack">Tech Stack</a> ·
    <a href="#security-and-limitations">Security</a>
  </p>
</div>

---

<table>
  <tr>
    <td width="50%">
      <strong>🧩 Visual workflow builder</strong><br />
      Create automations by connecting configurable nodes on a pan-and-zoom canvas.
    </td>
    <td width="50%">
      <strong>⚡ On-device orchestration</strong><br />
      Save workflow definitions locally and execute them with a graph-based engine.
    </td>
  </tr>
  <tr>
    <td width="50%">
      <strong>🔌 Connected services</strong><br />
      Integrate HTTP, AI endpoints, Google services, Facebook Graph, and local files.
    </td>
    <td width="50%">
      <strong>⏱️ Flexible scheduling</strong><br />
      Configure one-time, interval, daily, or selected-weekday runs on Android.
    </td>
  </tr>
</table>

## Overview

Auto2Do brings visual workflow automation to Android. Build a flow on a custom node canvas, connect actions, pass data between steps, add conditional branches, and run or schedule the workflow from your device.

Workflow definitions and credentials are stored locally as JSON. **Local-first describes the editor and local persistence—not every execution:** integrations such as AI, Google APIs, Facebook Graph, and generic HTTP requests require a network connection and configured credentials.

## Releases

**[Open Auto2Do Releases and APK downloads](https://github.com/sachin35544/Auto2Do-Showcase/releases)**

Download the APK from the release assets when a build is published. No release is currently assumed by this README; the Releases page is the canonical download location.

## Screenshots

The repository analysis did not find committed app screenshots, so this README does not use mock screenshots. Capture these six screens from a running build and add them to `screenshots/`: **workflow canvas**, **node picker**, **node configuration**, **execution log**, **workflow list**, and **Credential Vault**. Keep credentials, tokens, email addresses, and personal data out of every capture.

<div align="center">
  <sub>Real app screenshots can be added here when captured.</sub>
</div>

<!-- Screenshot gallery template — uncomment after adding the real image files.
<table>
  <tr>
    <td><img src="screenshots/workflow-canvas.png" width="260" alt="Workflow canvas" /></td>
    <td><img src="screenshots/node-picker.png" width="260" alt="Node picker" /></td>
    <td><img src="screenshots/node-configuration.png" width="260" alt="Node configuration" /></td>
  </tr>
  <tr>
    <td><img src="screenshots/execution-log.png" width="260" alt="Execution log" /></td>
    <td><img src="screenshots/workflow-list.png" width="260" alt="Workflow list" /></td>
    <td><img src="screenshots/credential-vault.png" width="260" alt="Credential Vault" /></td>
  </tr>
</table>
-->

## Highlights

<details open>
  <summary><strong>Canvas and workflow editing</strong></summary>

  - Custom pan-and-zoom canvas with draggable nodes and connectable ports.
  - Custom-painted grid and cubic Bézier connection wires with arrowheads.
  - Conditional `IF` nodes with separate true and false branches.
  - Create, edit, save, rename, import, export, and delete workflows.
  - Per-node execution state displayed directly on the canvas.
</details>

<details>
  <summary><strong>Workflow execution</strong></summary>

  - Graph-based execution with fan-out connections and merged upstream inputs.
  - Shared output context so later nodes can use earlier node results.
  - `{{ ... }}` expressions for inserting previous-node output into configuration fields.
  - Conditional routing, execution results, and an expandable run log.
  - JavaScript execution through the QuickJS-backed Flutter/Android integration.
</details>

<details>
  <summary><strong>Integrations and automation nodes</strong></summary>

  - Wait, condition, JavaScript, AI chat-completions, and generic HTTP nodes.
  - Google Drive, Google Sheets, Gmail, and YouTube integrations.
  - Facebook Graph API integration.
  - Local file and folder inspection.
  - Import/export workflow JSON, with export-time filtering for configuration keys whose names resemble credentials or tokens.
</details>

<details>
  <summary><strong>Android scheduling and utilities</strong></summary>

  - One-time, interval, daily, and selected-weekday schedules.
  - Android background service, alarm scheduling, and local notifications.
  - Home-screen workflow widget with a workflow shortcut/action.
  - Local JSON workflow and credential persistence.
  - Credential Vault UI with masked values and disconnect/removal controls.
</details>

## How it works

<img src="assets/workflow-architecture.svg" alt="Auto2Do workflow architecture: trigger, graph engine, integrations, and execution log" width="100%" />

1. **Design:** `CanvasScreen` displays the graph and sends editing operations to `CanvasState`.
2. **Save:** `CanvasState` serializes workflow data through `WorkflowDb` and `StorageHelper` as local JSON.
3. **Execute:** `WorkflowEngine` traverses connections, resolves `{{ ... }}` expressions, and passes outputs to downstream nodes.
4. **Branch:** `IfConditionNode` selects the true or false output path.
5. **Integrate:** Node implementations perform the configured local or network operation and return a `NodeResult`.
6. **Inspect:** Execution results and node states are surfaced in the run log and on the canvas.
7. **Schedule:** Android alarms and a foreground service coordinate scheduled workflow execution and notifications; actual timing remains subject to Android and device background restrictions.

## Engineering highlights

- **Custom graph editor:** Built a transformed canvas with gesture handling, draggable node cards, custom grid painting, Bézier wires, arrowheads, and branch ports.
- **Graph execution engine:** Implemented connected-node traversal, conditional routing, fan-out/fan-in payload handling, shared output context, and template substitution.
- **Serialized JavaScript runtime:** Reuses a JavaScript sandbox instance and queues evaluations to avoid overlapping executions.
- **Event-driven scheduling:** Plans the next wake-up using stored schedule data rather than relying on continuous minute-by-minute polling.
- **Android integration:** Connects Flutter workflows to Android background services, alarms, notifications, and home-screen widget functionality.
- **Workflow portability:** Supports JSON import/export and filters credential-like configuration keys during export.
- **OAuth lifecycle handling:** Google authentication helpers check token expiry around Google-node execution and attempt refresh when required.

## Tech stack

| Area | Technologies |
|:---|:---|
| Mobile app | Flutter, Dart `^3.8.1` |
| Android integration | Kotlin, Android SDK, Gradle Kotlin DSL, Java/Kotlin 11 compatibility |
| Minimum Android version | Android 8.0 (API 26) |
| Target Android SDK | 36 |
| Canvas and state | Flutter widgets, `CustomPainter`, `ChangeNotifier` (`CanvasState`) |
| Local persistence | JSON files, `StorageHelper`, `WorkflowDb`, `shared_preferences` |
| JavaScript runtime | `javascript_flutter`, `javascript_android` (QuickJS bridge) |
| Scheduling | `flutter_background_service`, `android_alarm_manager_plus`, `flutter_local_notifications` |
| Authentication and integrations | `google_sign_in`, `flutter_facebook_auth`, `googleapis_auth`, HTTP APIs |
| Android utilities | `file_picker`, `permission_handler`, `home_widget`, `path_provider`, `url_launcher`, `webview_flutter`, `flutter_web_auth_2` |

## Project structure

```text
lib/
├── main.dart                  # App startup and Flutter configuration
├── engine/                    # Node implementations, graph execution, scheduling
├── models/                    # Workflow, node, edge, and credential models
├── state/                     # Canvas state, editing, persistence coordination
├── storage/                   # JSON storage abstraction and data facades
├── ui/
│   ├── screens/               # Onboarding, canvas, workflows, vault, app info
│   ├── sheets/                # Node picker and node configuration
│   ├── widgets/               # Workflow node cards and controls
│   ├── painters/               # Canvas grid and connection wires
│   └── panels/                # Execution log interface
└── utils/                     # OAuth, permissions, widget and notification helpers

android/
└── app/                       # Manifest, Kotlin integration, widget and resources

assets/                        # App artwork and supporting assets
test/                           # Flutter widget smoke test
```

## Platform requirements

- Android 8.0 (API 26) or later.
- Android permissions and alarm access may be required for particular workflow nodes or schedules.
- Network access and correctly configured credentials are required for online integrations.
- Background execution can vary by Android version and device manufacturer.

## Security and limitations

> **Important: the Credential Vault currently masks values in the UI, but the inspected storage layer writes credential data as plaintext JSON. UI masking is not encryption.** Do not use the current vault as secure storage for production secrets until an encrypted, platform-backed storage solution is implemented.

- The project analysis also identified hardcoded OAuth-sensitive material and OAuth debug logging in source files. Remove exposed secrets from source, rotate/revoke them where appropriate, and remove sensitive request details from logs before distributing the project.
- Local workflow storage does not make cloud integrations offline. AI, Google, Facebook, and generic HTTP nodes need network access.
- Android background work is subject to OS permissions, battery management, and manufacturer-specific restrictions; exact execution time is not guaranteed on every device.
- The Node Store is a **Coming Soon** placeholder. The node download progress UI is simulated; it is not a functioning marketplace or package downloader.
- Some Google Sheets operation paths return success-shaped data without performing the corresponding remote mutation. Verify the exact operation before relying on it.
- Facebook Graph media operations require a public media URL; local device file paths are not accepted by the described implementation.
- The About screen contains a developer-only token-expiry control that should be removed from production builds.
- Current automated test coverage is limited to a widget smoke test; it does not establish comprehensive workflow-engine or integration correctness.

## Source code access

This repository contains the project source. For a guided code walkthrough, architecture discussion, or read-only project review, use the contact links below.

## Contact

<div align="center">
  <a href="mailto:sachinkumawat.n@gmail.com"><img src="https://img.shields.io/badge/Email-sachinkumawat.n%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email Sachin" /></a>
  <a href="https://github.com/sachin35544"><img src="https://img.shields.io/badge/GitHub-sachin35544-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Sachin" /></a>
  <p><strong>Sachin Kumawat</strong></p>
</div>

---

<div align="center">
  <sub>Built with Flutter · Designed for Android · Powered by workflows</sub>
</div>
