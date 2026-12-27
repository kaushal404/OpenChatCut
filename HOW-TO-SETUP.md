# How to Set Up OpenChatCut — Dev Kaushal Fork

This guide helps you run the **Dev Kaushal community fork of OpenChatCut** locally.

> **Upstream credit:** This repository is forked from [0xsline/OpenChatCut](https://github.com/0xsline/OpenChatCut). It is an independent community fork, not the official upstream project. Original copyright notices and the AGPL-3.0-or-later license must be retained.

## 1. What you need

- Windows, macOS, or Linux
- [Git](https://git-scm.com/downloads)
- **Node.js 24.x** and npm
- Internet access for the initial dependency installation

Check your versions:

```bash
node --version
npm --version
git --version
```

Use Node.js 24.x. If your Node version is different, install/switch to Node 24 before continuing.

## 2. Download this fork

Open a terminal and run:

```bash
git clone https://github.com/kaushal404/OpenChatCut.git
cd OpenChatCut
```

If you want to keep your own copy, fork this repository on GitHub first and replace the clone URL with your fork URL.

## 3. Install dependencies

```bash
npm install
```

On Linux x64, npm may download the optional ONNX Runtime CUDA provider. For a CPU-only installation, use:

```bash
ONNXRUNTIME_NODE_INSTALL=skip npm install
```

## 4. Create local configuration

Copy the example environment file:

**macOS / Linux**
```bash
cp .env.example .env.local
```

**Windows PowerShell**
```powershell
Copy-Item .env.example .env.local
```

You can start without configuring every provider. Add only the model or media-service credentials you actually plan to use. Never commit `.env.local`, API keys, tokens, or passwords to GitHub.

You can also add supported provider keys later from the editor's **Settings** screen.

## 5. Start OpenChatCut

```bash
npm run dev
```

Open this address on the same computer:

**http://localhost:5199**

Keep the terminal window open while using the development server. Press `Ctrl+C` in the terminal to stop it.

## 6. Build and verify

To check a production build:

```bash
npm run build
```

For additional project checks:

```bash
npm test
npm run lint
```

Run checks after making code changes; a successful local start alone does not prove every feature or integration works.

## 7. Important notes

- Use `http://localhost:5199` on the computer running OpenChatCut, or use HTTPS when accessing it remotely. Browsers restrict some editor features on plain HTTP LAN addresses.
- AI generation, transcription, and online media features may require credentials for the provider you choose.
- Keep backups of important projects and media.
- This guide is for local development. It does not configure a public production deployment or multi-user hosting.
- Check the upstream documentation and release notes for changes that may affect setup.

## AGPL-3.0-or-later: important before redistribution or hosting

This fork retains the upstream AGPL-3.0-or-later license. Keep the original license, copyright, and author notices intact; identify your modifications and their dates; and do not add restrictions that remove users’ AGPL rights. If you distribute a modified build, provide its Corresponding Source as required by the license. If you host a modified version that people use remotely over a network, AGPL section 13 requires a prominent, no-charge source offer to those users. The source must correspond to the version actually running and include the Corresponding Source required by the license.

Read the [AGPL compliance notes](LICENSE-COMPLIANCE.md) before publishing a build or opening a public hosted service. The notes include a release checklist. A documentation link alone does not prove that a running deployment meets these requirements; the application UI and deployed revision must also be checked.

## Original project and fork credit

- Original project: [0xsline/OpenChatCut](https://github.com/0xsline/OpenChatCut)
- This community fork: [kaushal404/OpenChatCut](https://github.com/kaushal404/OpenChatCut)
- License: [AGPL-3.0-or-later](LICENSE)

## Dev Kaushal — video and channel link

Add or replace this placeholder with your YouTube channel or tutorial URL before publishing:

**YouTube:** `YOUR_YOUTUBE_CHANNEL_OR_VIDEO_URL_HERE`

---

Made easier to follow by **Dev Kaushal**. Original OpenChatCut authors and contributors deserve credit for the upstream project and its foundations.
