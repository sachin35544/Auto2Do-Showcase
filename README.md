<p align="center">
  <a href="https://github.com/sachin35544">
    <picture>
      <source media="(max-width: 560px)" srcset="assets/auto2do-compact.svg" />
      <img src="assets/auto2do.svg" width="100%" alt="Auto2Do — Sachin Kumawat · Dart · Kotlin · Flutter" />
    </picture>
  </a>
</p>

<p align="center"><strong>Visual workflow automation for Android</strong></p>

<p align="center">
  <strong>57 MB</strong> &nbsp;·&nbsp; <strong>Android 8.0+</strong> &nbsp;·&nbsp;
  <a href="https://github.com/sachin35544/Auto2Do-Showcase/releases/tag/apks"><img src="https://img.shields.io/github/downloads/sachin35544/Auto2Do-Showcase/apks/app-release.apk?label=Downloads&amp;displayAssetName=false&amp;style=flat-square&amp;labelColor=30363d&amp;color=2878ba" alt="APK downloads" align="absmiddle" /></a>
</p>

<p align="center">
  <a href="https://github.com/sachin35544/Auto2Do-Showcase/releases/download/apks/app-release.apk">
    <picture>
      <source media="(max-width: 560px)" srcset="assets/download-compact.svg" />
      <img src="assets/download.svg" width="100%" alt="Download APK — 57 MB" />
    </picture>
  </a>
</p>

<p align="center"><a href="https://auto2do.netlify.app/">Official website</a> &nbsp;·&nbsp; <a href="#tech-stack">Tech stack</a> &nbsp;·&nbsp; <a href="mailto:sachinkumawat.n@gmail.com">Contact developer</a></p>

<pre><a href="screenshots/screenshot-1.webp"><img src="screenshots/screenshot-1.webp" width="214" alt="Visual workflow canvas" /></a>  <a href="screenshots/screenshot-2.webp"><img src="screenshots/screenshot-2.webp" width="214" alt="Available integration nodes" /></a>  <a href="screenshots/screenshot-3.webp"><img src="screenshots/screenshot-3.webp" width="214" alt="Credential management" /></a>  <a href="screenshots/screenshot-4.webp"><img src="screenshots/screenshot-4.webp" width="214" alt="Saved workflows" /></a>  <a href="screenshots/screenshot-5.webp"><img src="screenshots/screenshot-5.webp" width="214" alt="Navigation menu" /></a></pre>

<p align="right"><a href="screenshots/">View all 5 screenshots →</a></p>

## About this app

Auto2Do is a mobile-first automation platform that lets users build, connect and execute workflows directly on Android. Create automations with a drag-and-drop node editor, pass outputs between actions, configure conditions and schedule recurring tasks from your phone.

- **Visual builder** — pan, zoom, connect nodes and inspect execution results.
- **Flexible execution** — manual runs, conditional branching, background schedules and notifications.
- **Connected services** — AI, HTTP, JavaScript, Google Sheets, Drive, YouTube, Gmail, Meta Graph API and local files.
- **Workflow management** — local JSON storage, import/export, credential management and home-screen widgets.

[Explore workflow templates](https://auto2do.netlify.app/workflows) · [API setup guides](https://auto2do.netlify.app/credentials)

## Tech stack

| Area | Technology |
| :--- | :--- |
| Languages | Dart, Kotlin |
| Framework | Flutter · Dart SDK ^3.8.1 |
| Android | SDK 26–36 · Gradle Kotlin DSL |
| UI & state | CustomPainter · ChangeNotifier |
| Engine | Custom graph executor · QuickJS |
| Persistence | Local JSON files · SharedPreferences |
| Integrations | REST APIs · OAuth 2.0 |
| Scheduling | Android alarms · Background service · Local notifications |

## Engineering highlights

- **Custom graph editor** — draggable nodes, Bézier connections, branching ports, canvas transformations and per-node status.
- **Workflow execution engine** — graph traversal, fan-out/fan-in, conditional routing, reusable output context and `{{ ... }}` expression resolution.
- **Background scheduling** — calculates the next execution time with a one-shot timer and Android alarms instead of continuous polling.
- **Portable workflows** — JSON import/export, credential-like key filtering during export and queued JavaScript evaluations.

### Example workflow — automated YouTube uploads

```text
Local video folder → Google Sheets → JavaScript filter
        → AI metadata → YouTube upload → Log to Sheets
```

Find the oldest pending video, generate its title and description using AI, upload it and record the result. The workflow can run on a schedule.

<details>
<summary><strong>Application architecture</strong></summary>

```text
lib/
├── engine/   # Node operations, execution and scheduling
├── models/   # Workflow, node, edge and credential models
├── state/    # Canvas state and editing
├── storage/  # Local JSON persistence
├── ui/       # Screens, painters, widgets and execution logs
└── utils/    # Authentication, permissions and notifications
android/      # Native integration and build configuration
```

</details>

**Current build notes:** Online integrations require connectivity and credentials. Credentials are stored locally as plaintext JSON with masked values in the UI. Use test credentials. Scheduled execution depends on device permissions and battery restrictions. Node Store is a planned feature.

## Developer

**Sachin Kumawat**

Portfolio showcase featuring the Android APK, authentic app screenshots and engineering overview. Source code walkthrough or read-only project access is available on request.

[Email](mailto:sachinkumawat.n@gmail.com) · [GitHub](https://github.com/sachin35544) · [Website](https://auto2do.netlify.app/)
