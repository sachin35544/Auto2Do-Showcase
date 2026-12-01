<div align="center">

# Auto2Do

### Visual Workflow Automation for Android

Build, connect, schedule, and run workflows from a mobile canvas.

[![Flutter](https://img.shields.io/badge/Flutter-Framework-02569B?logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Dart-Language-0175C2?logo=dart&logoColor=white)](https://dart.dev/)
[![Kotlin](https://img.shields.io/badge/Kotlin-Android%20Integration-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)](https://www.android.com/)
[![License](https://img.shields.io/badge/License-See%20Repository-lightgrey)](LICENSE)

[**⬇ Download APK**](https://github.com/sachin35544/Auto2Do/releases/latest/download/Auto2Do.apk) · [All Releases](https://github.com/sachin35544/Auto2Do/releases/latest)

</div>

---

## Overview

**Auto2Do** is an Android-focused, Flutter-based workflow automation app. It lets users create automations by connecting visual nodes on a pan-and-zoom canvas, run workflows manually, inspect execution logs, and schedule workflows to run in the background.

Workflow definitions and credentials are stored locally as JSON. Individual workflows can still connect to online services such as Google APIs, AI endpoints, and the Facebook Graph API, so local-first storage does not mean every workflow runs offline.

## Screenshots

Add the app screenshots to a `screenshots/` folder using these filenames:

| Workflow Canvas | Node Configuration |
|:---:|:---:|
| ![Workflow Canvas](screenshots/workflow-canvas.png) | ![Node Configuration](screenshots/node-configuration.png) |

| Execution Log | Workflow Scheduling |
|:---:|:---:|
| ![Execution Log](screenshots/execution-log.png) | ![Workflow Scheduling](screenshots/workflow-scheduling.png) |

## Features

- **Visual workflow builder** — Create and connect draggable nodes with canvas zoom, pan, branching wires, and execution status indicators.
- **Workflow management** — Create, edit, save, rename, delete, import, and export workflow definitions as JSON.
- **Workflow execution** — Run workflows manually and inspect per-node results in the execution log.
- **Conditional logic** — Use IF conditions, branching ports, fan-out/fan-in inputs, and outputs from earlier nodes.
- **Dynamic expressions** — Pass previous node outputs into later configurations using `{{ ... }}` expressions.
- **Background scheduling** — Configure one-time, interval, daily, or selected-weekday runs with Android background services, alarms, and notifications.
- **API and service integrations** — Configure Google Sheets, Drive, YouTube, Gmail, Facebook Graph, generic HTTP, and AI chat-completions requests.
- **JavaScript and utility nodes** — Run JavaScript through the app's QuickJS bridge and use wait, condition, and local file/folder nodes.
- **Credential vault** — View masked credentials and disconnect or remove saved integrations.
- **Import and export** — Import workflow JSON from a file or pasted content; exported configuration filters keys matching sensitive-name patterns.
- **Home-screen shortcut** — Pin a workflow to an Android home-screen widget.

> **Coming Soon:** The Node Store screen is currently a placeholder and does not provide a working node marketplace.

## Engineering Highlights

- **Custom graph editor:** Built a pan-and-zoom canvas with custom-painted Bezier connection wires, draggable nodes, branching ports, and live execution states.
- **Graph execution engine:** Implemented node traversal, conditional routing, fan-out/fan-in payload handling, shared output context, and `{{ ... }}` template resolution.
- **Android background scheduling:** Used a foreground service, one-shot smart-sleep timer, Android alarms, and local notifications instead of continuous minute-by-minute polling.
- **JavaScript execution bridge:** Reused a JavaScript sandbox instance and serialized evaluations through a future queue.
- **Local JSON persistence:** Created workflow and credential storage abstractions with a web in-memory fallback.
- **Workflow portability:** Added JSON import/export and filtering of credential-like configuration keys during export.

## Tech Stack

| Area | Technologies |
|---|---|
| App & UI | Flutter, Dart, Material UI |
| Android integration | Kotlin, Android SDK, Kotlin Gradle DSL |
| State management | Flutter `ChangeNotifier` and `CanvasState` |
| Workflow storage | JSON files, `StorageHelper`, `WorkflowDb` |
| JavaScript runtime | `javascript_flutter`, `javascript_android` (QuickJS bridge) |
| Background execution | `flutter_background_service`, `android_alarm_manager_plus` |
| Notifications & widgets | `flutter_local_notifications`, `home_widget` |
| Integrations | Google Sign-In, Google APIs, Facebook Graph API, HTTP, WebView |

**Android requirements:** Minimum SDK 26 · Target SDK 36 · Java/Kotlin compatibility 11  
**Dart SDK constraint:** `^3.8.1`

## How It Works

1. `CanvasScreen` displays the workflow graph and sends editing actions to `CanvasState`.
2. `CanvasState` manages nodes, edges, workflow state, and persistence through `WorkflowDb` and `StorageHelper`.
3. `WorkflowEngine` traverses connected nodes, resolves expressions, routes conditional branches, and passes outputs to downstream nodes.
4. Node implementations execute integrations and return `NodeResult` values for the engine and execution log.
5. Scheduled workflows are coordinated through Android background services, alarms, and local notifications.

## Project Structure

```text
lib/
├── main.dart                # App startup and configuration
├── engine/                  # Node execution, scheduling, background service
├── models/                  # Workflow, node, edge, and credential models
├── state/                   # Canvas graph state and workflow coordination
├── storage/                 # JSON storage and workflow/credential facades
├── ui/
│   ├── screens/             # Onboarding, canvas, workflows, vault, app info
│   ├── sheets/              # Node picker and configuration interfaces
│   ├── widgets/              # Node cards and interaction controls
│   ├── painters/             # Canvas grid and connection wires
│   └── panels/               # Workflow execution log
└── utils/                   # Auth, permissions, widgets, notifications

android/                     # Native Android integration and resources
assets/                      # App artwork
test/                        # Flutter widget smoke test
```

## Important Notes

- **Credential storage:** Credentials are currently stored as plaintext JSON on-device. The vault masks values in the UI, but this is not encryption or secure storage. Do not store sensitive production credentials in the app in its current state.
- **Network access:** Google, AI, Facebook, and other online integrations require internet access and correctly configured credentials. Local workflow storage does not make these services available offline.
- **Release signing:** Configure a proper Android release signing key before distributing a production APK. The current Gradle release configuration uses the debug signing configuration and should be corrected before production release.
- **Testing:** The repository currently includes a basic Flutter widget smoke test; comprehensive workflow-engine and integration test coverage is not represented.
- **Node Store:** The Node Store is a coming-soon placeholder, not a functional marketplace.

## Source Code Access

This repository is intended as a project showcase. For a code walkthrough or read-only source access, please contact the developer.

## License

The project includes an MIT license. See [`LICENSE`](LICENSE) for the license text.

---

<div align="center">

## Contact

[![Email](https://img.shields.io/badge/Email-sachinkumawat.n%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:sachinkumawat.n@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-sachin35544-181717?style=flat&logo=github&logoColor=white)](https://github.com/sachin35544)

**Built by Sachin Kumawat**

</div>
