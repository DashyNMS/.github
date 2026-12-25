<p align="center">
  <img src="https://raw.githubusercontent.com/DashyNMS/.github/main/profile/assets/header.png" alt="DashyNMS logo surrounded by icons for network equipment" width="100%">
</p>

<p align="center">
  <strong>Your LibreNMS, wherever you are.</strong><br>
  Check alerts, devices, maps, logs and health on Windows, macOS, Linux, iPhone, iPad or an MCP client.
</p>

<p align="center">
  <a href="https://dashynms.net/"><strong>Website</strong></a> ·
  <a href="https://github.com/DashyNMS/desktop/releases/latest">Desktop downloads</a> ·
  <a href="https://dashynms.net/mobile/">Mobile</a> ·
  <a href="https://dashynms.net/mcp/">MCP</a> ·
  <a href="https://dashynms.net/desktop/support/">Support</a>
</p>

DashyNMS connects directly to your [LibreNMS](https://www.librenms.org/) server and puts alerts, devices, graphs, maps and logs on your desktop, on your phone and in your AI assistant. Sign in with your server address and an API token. You install nothing on your LibreNMS server, and you don't need to keep a browser tab open.

No server to hand? Open [DashyNMS Desktop](https://github.com/DashyNMS/desktop) or [DashyNMS Mobile](https://github.com/DashyNMS/mobile) and choose **Try the demo** on the sign-in screen to explore an example network.

## DashyNMS Desktop

For Windows, macOS and Linux. DashyNMS Desktop sits in your notification area or menu bar, notifies you when an alert fires or clears, and lets you acknowledge alerts straight from the notification on Windows, macOS and supported Linux desktops.

Open the app for a customisable dashboard, full device detail, an alert rule and template editor, and Network Search to trace an IP or MAC address to its switch port. You also get network and geographical maps, Health sensor views, graphs, LibreNMS and Graylog logs with CSV export, and Unimus configuration backups. Built-in Intelligence answers network questions using your own ChatGPT plan or Codex, Claude Code, GitHub Copilot or Gemini, with read-only tools.

<p>
  <a href="https://github.com/DashyNMS/desktop/releases/latest"><strong>Download</strong></a> ·
  <a href="https://dashynms.net/desktop/">Website</a> ·
  <a href="https://github.com/DashyNMS/desktop/blob/main/docs/guide/README.md">User guide</a> ·
  <a href="https://dashynms.net/desktop/releases/">Release notes</a>
</p>

![The DashyNMS Desktop dashboard: live alerts, alert and device counts, pinned sensors, a traffic graph, pinned and recently viewed devices, top interfaces and the event log](https://raw.githubusercontent.com/DashyNMS/.github/main/profile/assets/desktop-dashboard.png)

## DashyNMS Mobile

For iPhone and iPad on the [App Store](https://apps.apple.com/app/dashynms/id6761732613), with Android to follow. Android test builds are on [GitHub Releases](https://github.com/DashyNMS/mobile/releases).

Check down devices, filter and acknowledge alerts with a note, put devices into maintenance, rediscover a device, or open an SSH or Telnet session from the device page. Arrange your own dashboard, add home screen and lock screen widgets, set per-rule notification filters and quiet hours, and trace addresses with Network Search. On iPhone and iPad with Apple Intelligence on iOS or iPadOS 26 and later, on-device Intelligence answers questions using read-only lookups against your server. When you lose signal or your VPN drops, the app opens to what it last saw and catches up when your server answers.

<p>
  <a href="https://apps.apple.com/app/dashynms/id6761732613"><strong>Get it on the App Store</strong></a> ·
  <a href="https://dashynms.net/mobile/">Website</a> ·
  <a href="https://github.com/DashyNMS/mobile/blob/main/docs/guide/README.md">User guide</a> ·
  <a href="https://dashynms.net/mobile/releases/">Release notes</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/DashyNMS/.github/main/profile/assets/mobile-dashboard.png" alt="DashyNMS Mobile dashboard on iPhone showing alert counts, device counts and items needing attention" width="250">&nbsp;
  <img src="https://raw.githubusercontent.com/DashyNMS/.github/main/profile/assets/mobile-alerts.png" alt="DashyNMS Mobile alerts list with critical, warning and acknowledged alerts, including an acknowledgement note" width="250">&nbsp;
  <img src="https://raw.githubusercontent.com/DashyNMS/.github/main/profile/assets/mobile-intelligence.png" alt="DashyNMS Mobile Intelligence answering which devices are currently unreachable with three down devices, their addresses and locations" width="250">
</p>

## DashyNMS MCP

For Claude Desktop, Claude Code, Codex, VS Code, Cursor and any other MCP client. Ask "What's alerting right now?", "How is the core switch doing?" or "What changed on this firewall since yesterday?". Your assistant answers from live LibreNMS data, Graylog logs, Unimus config diffs, built-in DashyNMS help and your own reference runbooks.

Every tool is read-only. The server redacts secrets before anything reaches the model, caps result sizes, logs every tool call to a JSON audit trail and serves encrypted last-known answers when LibreNMS is unreachable. Run the 45 MB Docker image or a standalone binary for Windows, macOS or Linux, over stdio or shared Streamable HTTP with per-person bearer tokens.

<p>
  <a href="https://github.com/DashyNMS/mcp#get-it"><strong>Get it</strong></a> ·
  <a href="https://dashynms.net/mcp/">Website</a> ·
  <a href="https://github.com/DashyNMS/mcp/pkgs/container/mcp">Container image</a> ·
  <a href="https://dashynms.net/mcp/releases/">Release notes</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/DashyNMS/.github/main/profile/assets/mcp-chat-alerts.svg" width="560" alt="An example MCP conversation: asked what is alerting right now, the assistant calls active_alerts, lists three critical alerts on edge-rtr-02, ups-dc-a and fw-01, and suggests checking the UPS first">
</p>

## One engine for all three

- **Works with your existing server.** You install nothing on your LibreNMS server. Sign in on LibreNMS 26.4 or later over HTTPS, paste an API token, or scan the QR code in DashyNMS Desktop to sign in DashyNMS Mobile.
- **Consistent results everywhere.** Desktop, Mobile and MCP share [DashyNMS Core](https://github.com/DashyNMS/core), [DashyNMS sensor definitions](https://github.com/DashyNMS/sensor-definitions) and [DashyNMS vulnerability definitions](https://github.com/DashyNMS/vulnerability-definitions), so alerts, health ratings, known CVEs, graphs and neighbours match across every client.
- **Acknowledge once.** Acknowledge an alert on your phone or at your desk and your team sees it in LibreNMS and in every DashyNMS app.

## Private by design

DashyNMS talks directly to your own LibreNMS server. It contacts Graylog, Unimus or an Intelligence provider only if you configure them. There is no DashyNMS account, no advertising and no tracking.

- **Local token storage.** Desktop stores your API token in your operating system's credential store, Mobile keeps it in the device keychain and MCP reads it from your local environment.
- **Opt-in diagnostics.** Error reports and usage data stay off until you turn them on.
- **Full policies.** Read the privacy policies for [Desktop](https://dashynms.net/desktop/privacy/), [Mobile](https://dashynms.net/mobile/privacy/) and [MCP](https://dashynms.net/mcp/privacy/).

## Repositories

| Repository | What's in it |
| --- | --- |
| [**desktop**](https://github.com/DashyNMS/desktop) | The Windows, macOS and Linux app, installers and user guide |
| [**mobile**](https://github.com/DashyNMS/mobile) | The iOS and Android app, widgets and user guide |
| [**mcp**](https://github.com/DashyNMS/mcp) | The read-only MCP server for AI assistants, container image and standalone binaries |
| [**core**](https://github.com/DashyNMS/core) | The shared .NET library behind all three: LibreNMS, Graylog and Unimus clients, alerting, graphs, Network Search and demo network |
| [**sensor-definitions**](https://github.com/DashyNMS/sensor-definitions) | Shared catalogue that translates numeric LibreNMS sensor states into readable labels and status colours |
| [**vulnerability-definitions**](https://github.com/DashyNMS/vulnerability-definitions) | Shared catalogue that matches device firmware to the identifiers used in the National Vulnerability Database, so the apps can look up known CVEs |
| [**website**](https://github.com/DashyNMS/website) | Source for [dashynms.net](https://dashynms.net/) |

## Get involved

Found a bug or have an idea? Open an issue on [desktop](https://github.com/DashyNMS/desktop/issues), [mobile](https://github.com/DashyNMS/mobile/issues), [mcp](https://github.com/DashyNMS/mcp/issues), [core](https://github.com/DashyNMS/core/issues), [sensor-definitions](https://github.com/DashyNMS/sensor-definitions/issues), [vulnerability-definitions](https://github.com/DashyNMS/vulnerability-definitions/issues) or [website](https://github.com/DashyNMS/website/issues). Building it yourself? Start with the [desktop developer guide](https://github.com/DashyNMS/desktop/blob/main/docs/DEVELOPMENT.md).

---

<sub>DashyNMS is an independent project and isn't affiliated with LibreNMS, Graylog, Unimus or Anthropic. LibreNMS, Graylog, Unimus and Claude are trademarks of their respective owners.</sub>
