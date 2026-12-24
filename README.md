<p align="center">
  <img src="assets/logo.webp" alt="Auto2Do app icon" width="84" />
</p>

<h1 align="center">Auto2Do</h1>

<p align="center">
  <strong>Visual workflow automation for Android</strong><br />
  <a href="https://github.com/sachin35544">SK Tech Studio</a>
</p>

<p align="center">
  <strong>57 MB</strong> APK &nbsp; · &nbsp; <strong>Android 8.0+</strong> &nbsp; · &nbsp;
  <a href="https://github.com/sachin35544/Auto2Do-Showcase/releases/tag/apks"><img src="https://img.shields.io/github/downloads/sachin35544/Auto2Do-Showcase/apks/app-release.apk?label=Downloads&amp;displayAssetName=false&amp;style=flat-square&amp;labelColor=30363d&amp;color=FF0040" alt="APK download count" /></a>
</p>

<p align="center">
  <a href="https://github.com/sachin35544/Auto2Do-Showcase/releases/download/apks/app-release.apk"><img src="assets/download.svg" width="540" alt="Download Auto2Do APK directly" /></a>
  <br />
  <a href="https://auto2do.netlify.app/">Official website</a>
</p>

<p align="center">
  <img src="screenshots/preview.gif" width="540" alt="Scrolling preview of five Auto2Do screenshots: workflow canvas, available nodes, Credential Vault, workflow list and menu" />
</p>

<p align="center">
  <sub>Open screenshots: </sub>
  <a href="screenshots/screenshot-1.webp">Canvas</a> ·
  <a href="screenshots/screenshot-2.webp">Nodes</a> ·
  <a href="screenshots/screenshot-3.webp">Credentials</a> ·
  <a href="screenshots/screenshot-4.webp">Workflows</a> ·
  <a href="screenshots/screenshot-5.webp">Menu</a>
</p>

## About this app

Auto2Do brings visual, node-based automation to Android. Build workflows by connecting actions, triggers and conditions on a pan-and-zoom canvas. Automate repetitive tasks using local files, AI and connected services, without needing to host a workflow server of your own.

Create a workflow from scratch or import a ready-made JSON recipe from the official Auto2Do website. Run it manually, set a schedule, or pin a workflow to your Android home screen for quick access.

### Key features

- **Visual workflow builder:** Drag, connect and configure nodes, with conditional branches and data passed between steps.
- **Execution engine:** Run connected actions, reference earlier node outputs with `{{ ... }}` expressions and inspect per-node results in execution logs.
- **Flexible scheduling:** One-time, interval, daily and selected-weekday triggers, with Android background execution and notifications.
- **Workflow management:** Create, edit, rename, save, import and export workflows as JSON.
- **Credential Vault:** Manage integration credentials and remove saved accounts; sensitive values are masked in the interface.
- **Local-first design:** Workflow definitions remain on the device; connected services use the internet when required.

### Supported nodes & integrations

| Category | Nodes and services |
| --- | --- |
| Flow control | Trigger, Wait, IF Condition |
| Code & AI | JavaScript, AI chat-completions, HTTP Request |
| Google services | Google Sheets, Google Drive, YouTube, Gmail |
| Social | Facebook Graph API / Meta |
| Device | File / Folder |

Available operations depend on the node, configuration and service permissions.

### Ready-made workflows

The [Auto2Do website](https://auto2do.netlify.app/) includes workflow recipes and configuration guides for common tasks, including:

- **YouTube publishing:** Find pending media, prepare metadata and upload content through a configured workflow.
- **Instagram posting:** Explore a Meta-based publishing workflow using a publicly reachable media URL.
- **Gmail automation:** Build email-handling workflows with the available Gmail integration.

Import the JSON recipe, configure the required credentials, review the workflow and run it. Setup guides for AI, Google and Meta integrations are available on the website.

<p align="center">
  <a href="https://auto2do.netlify.app/"><strong>Explore workflows &amp; setup guides</strong></a>
</p>

### Built with

<p>
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&amp;logo=flutter&amp;logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&amp;logo=dart&amp;logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&amp;logo=kotlin&amp;logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&amp;logo=android&amp;logoColor=white" alt="Android" />
</p>

Custom graph execution engine · Local JSON persistence · QuickJS integration · Android background scheduling.

<details>
  <summary><strong>Compatibility and important notes</strong></summary>

  - Android 8.0 (API 26) or later. Background scheduling depends on Android permissions and device restrictions.
  - AI, HTTP, Google and Meta nodes require a network connection and valid service credentials.
  - The current Credential Vault masks values in the interface but does not encrypt stored credentials. Avoid production secrets until encrypted storage is implemented.
  - Node Store is a coming-soon placeholder.
</details>

---

<p align="center">
  <strong>Sachin Kumawat · SK Tech Studio</strong><br />
  <a href="mailto:sachinkumawat.n@gmail.com">Email</a> &nbsp;·&nbsp;
  <a href="https://github.com/sachin35544">GitHub</a> &nbsp;·&nbsp;
  <a href="https://auto2do.netlify.app/">Website</a>
</p>
