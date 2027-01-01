<p align="center">
  <a href="https://busymate.ai?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-dark.svg">
      <img src=".github/assets/logo-light.svg" alt="Busymate AI logo" width="84" height="84">
    </picture>
  </a>
</p>

<h1 align="center">Busymate AI</h1>

<p align="center">
  <b>Your busy mate.</b><br>
  It answers your customers from what you give it about your business,
  and hands over to you when a person is needed.
</p>

<p align="center">
  <a href="https://busymate.ai?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai">Website</a> ·
  <a href="https://busymate.ai/try?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai">Try it</a> ·
  <a href="https://busymate.ai/docs?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai">Documentation</a> ·
  <a href="https://busymate.ai/pricing?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai">Pricing</a> ·
  <a href="https://busymate.ai/changelog?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai">Changelog</a> ·
  <a href="https://t.me/BusymateAI">Telegram</a>
</p>

This repository is the public home of Busymate AI: what the product is, where its public code lives, and where to report a bug or ask for a feature. The product itself is closed source, so there is no product code here.

## How it works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/how-it-works-dark.svg">
    <img src=".github/assets/how-it-works-light.svg" width="520" alt="How Busymate AI works: customers write on your website, Telegram, WhatsApp, email, Instagram, Messenger or your app. Your mate answers from your knowledge, calls your tools, and hands over to your team.">
  </picture>
</p>

Each business gets its own workspace and its own mate, with its own name and look.

1. **Connect a channel.** Customers keep writing where they already write.
2. **Give it your knowledge.** Your website, files, a help center, pinned answers, or text you paste, such as prices and opening hours.
3. **It answers.** Only from that knowledge, in the customer's language, with the source shown. When it is not sure, it says so.
4. **You step in when you like.** A teammate takes over the same conversation from the Inbox, with the full history, and can hand it back.

## What your mate can do

- **Learn.** It reads your website and re-reads it on a schedule. It also takes files (PDF, DOCX, XLSX), a Zendesk Help Center, a WooCommerce store, pinned answers and pasted text. You publish it, then test what it finds. [Knowledge guide][knowledge]
- **Answer.** It replies in the customer's language, in 14 languages, including right-to-left Arabic. Every answer names its source.
- **Act.** It calls your own tools through your MCP server. You choose which tools are open to visitors and which need a signed-in customer. A change you mark for confirmation shows what it will do and waits for a yes. [Connect your tools][connect-mcp]
- **Hand over.** Off until you turn it on. A reply from a person makes the mate go quiet in that chat. [Human handoff][handoff]

How data is kept apart between workspaces is described on the [security page][security].

## Where it lives

- **Live:** website chat, Telegram bot, Telegram Business, email, WhatsApp, Instagram, Messenger, and your own iOS, Android or desktop app.
- **Beta:** SMS and Slack.

WhatsApp, Instagram and Messenger need your own Meta app, which Meta reviews. The [channels page][channels] has the current status of each one.

## Start in minutes

1. Open [busymate.ai/try][try] and enter a public website address. You talk to a mate built from its pages, with no sign-up.
2. Keep it with an account and a free trial (card required), then connect your first channel.
3. Add the rest of your knowledge and publish.

The [getting started guide][getting-started] walks through each step. Plans and the free trial are on the [pricing page][pricing].

## For developers

### SDKs

Each app SDK shows the same hosted chat inside your product and can link it to your signed-in user. Verify is the server-side part. Start with the [SDK overview][sdks].

| SDK | Install | Version |
|---|---|---|
| [Web](https://github.com/serebano/busymate-ai-sdk-web) | `npm install @busymate/ai-web` | ![Latest version of the Web SDK on npm](https://img.shields.io/npm/v/%40busymate/ai-web?label=&color=6e7781) |
| [iOS](https://github.com/serebano/busymate-ai-sdk-ios) | Swift package, added by repository URL | ![Latest release of the iOS SDK](https://img.shields.io/github/v/release/serebano/busymate-ai-sdk-ios?label=&color=6e7781) |
| [Android](https://github.com/serebano/busymate-ai-sdk-android) | Source library: clone a release tag and include `:busymate-sdk` | ![Latest release of the Android SDK](https://img.shields.io/github/v/release/serebano/busymate-ai-sdk-android?label=&color=6e7781) |
| [macOS](https://github.com/serebano/busymate-ai-sdk-macos) | Swift package, added by repository URL | ![Latest release of the macOS SDK](https://img.shields.io/github/v/release/serebano/busymate-ai-sdk-macos?label=&color=6e7781) |
| [Windows](https://github.com/serebano/busymate-ai-sdk-windows) | `Busymate.AI` NuGet package file from the latest release | ![Latest release of the Windows SDK](https://img.shields.io/github/v/release/serebano/busymate-ai-sdk-windows?label=&color=6e7781) |
| [Linux](https://github.com/serebano/busymate-ai-sdk-linux) | Build from a release tag with Meson | ![Latest release of the Linux SDK](https://img.shields.io/github/v/release/serebano/busymate-ai-sdk-linux?label=&color=6e7781) |
| [Electron](https://github.com/serebano/busymate-ai-sdk-electron) | `npm install` the package file from the latest release | ![Latest release of the Electron SDK](https://img.shields.io/github/v/release/serebano/busymate-ai-sdk-electron?label=&color=6e7781) |
| [Tauri](https://github.com/serebano/busymate-ai-sdk-tauri) | Cargo git dependency on a release tag | ![Latest release of the Tauri SDK](https://img.shields.io/github/v/release/serebano/busymate-ai-sdk-tauri?label=&color=6e7781) |
| [Verify](https://github.com/serebano/busymate-ai-sdk-verify) | `npm install @busymate/ai-verify` | ![Latest version of the verifier on npm](https://img.shields.io/npm/v/%40busymate/ai-verify?label=&color=6e7781) |

Guides: [Web][web-sdk] · [iOS][ios-sdk] · [Android][android-sdk] · [macOS, Windows, Linux, Electron and Tauri][desktop-sdks] · [Verify][verify]

Only the Web SDK and the verifier are on a package registry. The other repositories have install steps in their own README; use the version shown in the table.

Verify is for your server: it checks the token that tells your tools which customer the mate is acting for. The [identity guide][identity] explains how that works.

### Connect Claude, ChatGPT or Codex

Busymate AI has one MCP server, at `https://busymate.ai/mcp`. You sign in with your Busymate AI account, and the tools you get follow your role in the workspace.

```sh
claude mcp add --transport http busymate-ai https://busymate.ai/mcp
```

That line is for Claude Code. Then run `/mcp` and sign in.

- **Claude:** add Busymate AI from the connector directory. See [Busymate AI for Claude][claude]. The plugin and its skills are in [busymate-ai-plugin-anthropic](https://github.com/serebano/busymate-ai-plugin-anthropic).
- **ChatGPT and Codex:** early access, not in their directories yet. The plugin package is in [busymate-ai-plugin-openai](https://github.com/serebano/busymate-ai-plugin-openai).
- **Any other MCP client:** use the server address above. The [MCP client guide][mcp-clients] has the steps.

### Build on it

- [Connect your own MCP server][connect-mcp] so the mate can use your systems as tools.
- [API][api] and [webhooks][webhooks].
- [Identified visitors][identified] and [identity][identity], to tell the mate who is signed in.

## Apps and integrations

**Apps.** Your team works in the web Console, or in one of the apps:

- Desktop: macOS, with preview builds for Windows and Linux. [Download][desktop], or see the [release notes](https://github.com/serebano/busymate-ai-desktop/releases/latest).
- iPhone: beta, through [TestFlight](https://busymate.ai/download/ios).
- Android: on [Google Play](https://play.google.com/store/apps/details?id=ai.busymate.console), for Android 11 and later.
- Telegram: the Mini App in [@BusymateAI](https://t.me/BusymateAI).

**Integrations.** WordPress, Ghost, Wix, WooCommerce, webhooks and the API. Shopify is in beta, and [its app is open source](https://github.com/serebano/busymate-ai-connector-shopify). The full list is on the [connectors page][connectors].

## Public repositories

Everything in these repositories is under the MIT license. One exception: the desktop app itself is closed source, and its [EULA](https://github.com/serebano/busymate-ai-desktop/blob/main/EULA.md) applies to the downloads.

| Repository | What it is | License |
|---|---|---|
| [busymate-ai](https://github.com/serebano/busymate-ai) | This repository: product information, issues and discussions | MIT |
| [busymate-ai-sdk-web](https://github.com/serebano/busymate-ai-sdk-web) | Web SDK: the chat as a launcher, a panel or inline | MIT |
| [busymate-ai-sdk-ios](https://github.com/serebano/busymate-ai-sdk-ios) | Swift package for iOS apps | MIT |
| [busymate-ai-sdk-android](https://github.com/serebano/busymate-ai-sdk-android) | Android library, with optional Compose components | MIT |
| [busymate-ai-sdk-macos](https://github.com/serebano/busymate-ai-sdk-macos) | Swift package for native Mac apps | MIT |
| [busymate-ai-sdk-windows](https://github.com/serebano/busymate-ai-sdk-windows) | .NET library with WPF and WinForms controls | MIT |
| [busymate-ai-sdk-linux](https://github.com/serebano/busymate-ai-sdk-linux) | C library for GTK4 apps | MIT |
| [busymate-ai-sdk-electron](https://github.com/serebano/busymate-ai-sdk-electron) | Package for Electron apps | MIT |
| [busymate-ai-sdk-tauri](https://github.com/serebano/busymate-ai-sdk-tauri) | Plugin for Tauri v2 apps | MIT |
| [busymate-ai-sdk-verify](https://github.com/serebano/busymate-ai-sdk-verify) | Token verifier for your backend, and an identity check tool | MIT |
| [busymate-ai-connector-shopify](https://github.com/serebano/busymate-ai-connector-shopify) | The Shopify app, and a reference for connecting a platform | MIT |
| [busymate-ai-plugin-anthropic](https://github.com/serebano/busymate-ai-plugin-anthropic) | Plugin and skills for Claude | MIT |
| [busymate-ai-plugin-openai](https://github.com/serebano/busymate-ai-plugin-openai) | Plugin package for ChatGPT and Codex | MIT |
| [busymate-ai-desktop](https://github.com/serebano/busymate-ai-desktop) | Downloads and release notes for the desktop app | MIT for this repository's files, [EULA](https://github.com/serebano/busymate-ai-desktop/blob/main/EULA.md) for the app |

## Issues, ideas and support

- [Report a bug](https://github.com/serebano/busymate-ai/issues/new?template=bug_report.yml)
- [Request a feature](https://github.com/serebano/busymate-ai/issues/new?template=feature_request.yml)
- [Ask a question or share an idea](https://github.com/serebano/busymate-ai/discussions)

Public issues and discussions are visible to everyone. Share steps to reproduce and redacted screenshots. Keep passwords, keys, customer conversations and personal data out of public reports.

For help with your own account, use the [contact page][contact] or write to [hi@busymate.ai](mailto:hi@busymate.ai). The [status page][status] shows whether the service is up.

Found a security problem? Do not open a public issue. Follow [SECURITY.md](SECURITY.md).

See also [SUPPORT.md](SUPPORT.md) and [CONTRIBUTING.md](CONTRIBUTING.md).

[try]: https://busymate.ai/try?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai
[pricing]: https://busymate.ai/pricing?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai
[security]: https://busymate.ai/security?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai
[channels]: https://busymate.ai/channels?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai
[connectors]: https://busymate.ai/connectors?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai
[claude]: https://busymate.ai/connectors/claude?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai
[desktop]: https://busymate.ai/desktop?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai
[contact]: https://busymate.ai/contact?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai
[status]: https://busymate.ai/status?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai
[getting-started]: https://busymate.ai/docs/getting-started?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai
[handoff]: https://busymate.ai/docs/human-handoff?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai
[identity]: https://busymate.ai/docs/identity?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai
[knowledge]: https://busymate.ai/docs/guides/knowledge?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai
[connect-mcp]: https://busymate.ai/docs/guides/connect-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai
[mcp-clients]: https://busymate.ai/docs/guides/mcp-clients?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai
[sdks]: https://busymate.ai/docs/guides/sdks?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai
[web-sdk]: https://busymate.ai/docs/guides/web-sdk?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai
[ios-sdk]: https://busymate.ai/docs/guides/ios-sdk?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai
[android-sdk]: https://busymate.ai/docs/guides/android-sdk?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai
[desktop-sdks]: https://busymate.ai/docs/guides/desktop-sdks?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai
[verify]: https://busymate.ai/docs/guides/identity-backend-signing?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai
[identified]: https://busymate.ai/docs/guides/identified-visitors?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai
[api]: https://busymate.ai/docs/guides/api?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai
[webhooks]: https://busymate.ai/docs/guides/webhooks?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai
