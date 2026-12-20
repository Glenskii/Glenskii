<p align="center">
  <img src="./assets/profile-hero.svg" alt="Glen E. Grant, tools with a job to do" width="100%">
</p>

# Glen E. Grant

**Creative developer and photographer in Toronto. Former systems engineer.**

I build software for work I do myself. Photography gave me problems worth solving: processing batches of images, preserving metadata, and reviewing media quickly. Systems engineering shaped how I solve them: make the workflow recoverable, test what can fail, and leave enough documentation for someone else to run it.

## Selected builds

### [Watermark Gienie](https://github.com/Glenskii/watermark-gienie) | Windows batch imaging

I built a local Python tool to resize and watermark a folder of photos in one pass. It handles logo placement, opacity, margins, and image-dependent scaling, with multiple export formats and EXIF preservation where supported. The v2.0.0 release includes a Windows installer and a standalone executable. [Download the release](https://github.com/Glenskii/watermark-gienie/releases/tag/v2.0.0).

### [Compactor PC](https://github.com/Glenskii/Compactor-PC) | Photo compositing and PDF editing

I built an independent Windows implementation in Electron, React, and TypeScript for layered image work and PDF overlays. I concentrated on workflows where state matters: editable project reopening, PDF form values, and safe handling of unsaved documents. The v0.3.4 development preview passed 18 model and pixel tests plus targeted checks on the packaged Windows build. A two-page PDF fixture retained searchable text after export. [Read the verification report](https://github.com/Glenskii/Compactor-PC/blob/main/VERIFICATION.md).

### [LLM Ops Toolkit](https://github.com/Glenskii/llm-ops-toolkit) | Recoverable coding sessions

I built local recovery tools for work that gets buried in archived AI sessions. The Codex tool uses the native App Server for archive and restore operations. In a controlled test, both transitions preserved the transcript byte count and SHA-256 digest. The test also identified a stale desktop sidebar that refreshed after restart. [Read the recovery evidence](https://github.com/Glenskii/session-rescue-for-codex/blob/main/VERIFICATION.md).

## Other tools I maintain

- **[Inbox Guardian](https://github.com/Glenskii/gmail-guardian)** puts suspected spam and phishing into a review workflow before mailbox actions. The repository includes a dry-run mode and tests for classification precedence, quarantine actions, and credential storage. [Browse the test suite](https://github.com/Glenskii/gmail-guardian/tree/main/tests).
- **[Glenski MCPs](https://github.com/Glenskii/Glenski-MCPs)** packages web research tools for coding agents. The server searches, fetches, cross-references, and ranks sources. [Inspect the server and setup](https://github.com/Glenskii/Glenski-MCPs/tree/main/glenski-web-research-mcp).
- **[Glenski Plugins](https://github.com/Glenskii/Glenski-Plugins)** turns release checks and handoffs into portable skills. Universal Software Audit records evidence and produces a release verdict. [Read the versioned release](https://github.com/Glenskii/Glenski-Plugins/releases/tag/universal-audit-v1.0.3).

**Tools I work with** · Python · TypeScript · React · Electron · Windows packaging · Desktop automation · Regression testing

[More about my work](https://profile.glenegrant.com/)
