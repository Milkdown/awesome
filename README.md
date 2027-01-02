# awesome-milkdown

🍼 A curated list of awesome things related to [Milkdown](https://milkdown.dev), the plugin-driven WYSIWYG Markdown editor framework.

[Website](https://milkdown.dev) · [GitHub](https://github.com/Milkdown/milkdown) · [Playground](https://milkdown.dev/playground)

<p align="center"><sub><b>USED IN PROJECTS FROM</b></sub></p>

<p align="center">
  <a href="#microsoft"><img src="assets/logos/microsoft.svg" alt="Microsoft" height="32"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#google-cloud"><img src="assets/logos/google-cloud.svg" alt="Google Cloud" height="26"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#tencent"><img src="assets/logos/tencent.svg" alt="Tencent" height="22"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#oracle"><img src="assets/logos/oracle.svg" alt="Oracle" height="18"></a>
</p>

<p align="center">
  <a href="#standard-notes"><img src="assets/logos/standard-notes.svg" alt="Standard Notes" height="30"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#teable"><img src="assets/logos/teable.svg" alt="Teable" height="44"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#marginnote"><img src="assets/logos/marginnote.svg" alt="MarginNote" height="32"></a>
</p>

<p align="center">
  <a href="#kentico"><img src="assets/logos/kentico.svg" alt="Kentico" height="36"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#cloudreve"><img src="assets/logos/cloudreve.svg" alt="Cloudreve" height="36"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#every"><img src="assets/logos/every.svg" alt="Every" height="32"></a>
</p>

## Contents

- [Getting Started](#getting-started)
- [Who's Using Milkdown](#whos-using-milkdown)
  - [Notable Organizations](#notable-organizations)
  - [More Projects](#more-projects)
- [Community Plugins & Integrations](#community-plugins--integrations)
- [Contributing](#contributing)

## Getting Started

- [@milkdown/crepe](https://www.npmjs.com/package/@milkdown/crepe) - Ready-to-use editor with toolbar, slash menu, tables, LaTeX and more. Start here.
- [@milkdown/kit](https://www.npmjs.com/package/@milkdown/kit) - An all-in-one package that re-exports core, presets, plugins and components.
- [@milkdown/react](https://www.npmjs.com/package/@milkdown/react) / [@milkdown/vue](https://www.npmjs.com/package/@milkdown/vue) - React and Vue integrations.

For all official packages, see the [Milkdown monorepo](https://github.com/Milkdown/milkdown/tree/main/packages) and the [docs](https://milkdown.dev).

## Who's Using Milkdown

### Notable Organizations

- <a name="microsoft"></a>**Microsoft**
  - [Huabu](https://github.com/microsoft/Huabu) - An infinite canvas where you and your agents think together. Notes and AI chat messages are edited with Crepe, and you can drag their blocks out onto the canvas.
  - [TypeAgent](https://github.com/microsoft/TypeAgent) - Sample code for a personal agent that works with application agents. Its markdown agent runs a Crepe editor synced over Yjs with `@milkdown/plugin-collab`, so you and the AI edit the same document.
- <a name="google-cloud"></a>**Google Cloud**
  - [Scion](https://github.com/GoogleCloudPlatform/scion) - An open-source orchestration platform for teams of AI agents. The Hub web UI uses Milkdown to review Markdown artifacts that agents publish, with suggestion and comment marks.
- <a name="tencent"></a>**Tencent**
  - [cherry-markdown](https://github.com/Tencent/cherry-markdown) - A Markdown editor. Its WYSIWYG mode, published as [@cherry-markdown/milkdown](https://www.npmjs.com/package/@cherry-markdown/milkdown), is built on Milkdown and reuses Cherry's parser, rendering and themes. The Cherry desktop client uses it too.
- <a name="oracle"></a>**Oracle**
  - [LiveSQL](https://livesql.oracle.com/landing/) - Instant access to Oracle Database, plus a collection of community scripts and tutorials.
- <a name="standard-notes"></a>**Standard Notes**
  - [Markdown Visual](https://github.com/standardnotes/plugins/tree/main/packages/com.sncommunity.markdown-visual) - A WYSIWYG Markdown editor plugin for Standard Notes, the end-to-end encrypted notes app. Built with Milkdown and published as [@standardnotes/markdown-visual](https://www.npmjs.com/package/@standardnotes/markdown-visual).
- <a name="teable"></a>**Teable**
  - [Teable](https://github.com/teableio/teable) - AI spreadsheet for business, and a no-code Airtable alternative built on Postgres. Long text fields are edited with Milkdown.
- <a name="marginnote"></a>**MarginNote**
  - [MarginNote-Milkdown](https://github.com/marginnoteapp/milkdown) - The official Markdown editor of [MarginNote](https://www.marginnote.com/), an e-reader for studying and digesting books.
- <a name="kentico"></a>**Kentico**
  - [Kentico Community Portal](https://github.com/Kentico/community-portal) - The source code of the [community site](https://community.kentico.com/) for Xperience by Kentico. Members write Q&A posts with Crepe, and editors use it in the Markdown widget of the Page Builder.
- <a name="cloudreve"></a>**Cloudreve**
  - [Cloudreve](https://github.com/cloudreve/cloudreve) - A self-hosted file management and sharing system that supports multiple storage providers. Its [web frontend](https://github.com/cloudreve/frontend) uses Crepe to view and edit Markdown files.
- <a name="every"></a>**Every**
  - [Proof SDK](https://github.com/EveryInc/proof-sdk) - The open-source collaborative editor behind [Proof](https://proofeditor.ai). It uses Milkdown in the editor and on the server.
  - [Thinkroom](https://github.com/EveryInc/thinkroom) - A workspace where people review the work of AI agents. Its collaborative editor is built with Milkdown.

### More Projects

#### Productivity & Data

- [TagSpaces](https://www.tagspaces.org/) - An offline, open-source file manager with tagging. Uses Milkdown to edit Markdown files.
- [ezone](https://ezone.work/) - 一站式云原生企业研发协同与效能平台 (an all-in-one, cloud-native R&D collaboration platform).
- [Eigenfocus](https://github.com/Eigenfocus/eigenfocus) - A self-hosted project management and time tracking app. Issue descriptions are edited with Milkdown.
- [AI Data Grid](https://github.com/specstoryai/ai-data-grid) - A canvas-based React data grid from SpecStory. The editor and viewer of its article cell are built on Milkdown.

#### AI & Agents

- [MineContext](https://github.com/volcengine/MineContext) - A context-aware AI partner from Volcengine. Documents in its vault are edited with Crepe.
- [Executor](https://github.com/UsefulSoftwareCo/executor) - An integration layer for AI agents. Skills are edited with Milkdown in its dashboard.
- [Obot](https://github.com/obot-platform/obot) - An AI governance platform. Its admin UI uses Crepe to preview skills.
- [Packmind](https://github.com/PackmindHub/packmind) - Turns an engineering playbook into context and guardrails for AI. Standards and commands are edited with Milkdown.
- [Staged](https://github.com/block/builderbot/tree/main/apps/staged) - A desktop app from Block to review git changes and run AI coding sessions. Notes are written with Crepe.
- [AgentScope Desktop](https://github.com/agentscope-ai/agentscope-typescript/tree/main/apps/desktop) - The desktop app in the AgentScope TypeScript repository. Its document editor is built with Crepe.

#### Developer Tools

- [Yakit](https://github.com/yaklang/yakit) - An all-in-one cyber security platform. Its notepad is built with Milkdown, and online notes support collaborative editing.
- [Monoscope](https://github.com/monoscope-tech/monoscope) - An observability platform for logs, traces and metrics. Its wiki editor is built with Crepe.
- [Traceway](https://github.com/tracewayapp/traceway) - An open-source observability tool. Post-mortems are written with Crepe.

#### Public Sector, Education & Research

- [data.gouv.fr](https://github.com/datagouv/cdata) - The frontend of the French open data platform. Descriptions of datasets, APIs and organizations are edited with Milkdown.
- [Lutece](https://github.com/lutece-platform/lutece-core) - An open-source portal platform from the City of Paris. Its back office includes an editor built with Crepe.
- [Styrbord](https://github.com/Kystverket/styrbord) - The React component library of the Norwegian Coastal Administration. Its rich text area is built on Milkdown.
- [OpenOlat](https://github.com/OpenOLAT/OpenOLAT) - A learning management system. Its Markdown editor is built on Milkdown.
- [Dryad](https://github.com/datadryad/dryad-app) - A platform to publish and curate research data. README files and dataset descriptions are edited with Milkdown.

#### Markdown Editors & Note-Taking

- [milkdown-vscode](https://github.com/Saul-Mirone/milkdown-vscode) - Milkdown as the Markdown editor in VS Code.
- [GeekDown](https://github.com/fearlessgeekmedia/GeekDown) - A desktop Markdown editor powered by Milkdown.
- [type.](https://type.qurle.net) ([repo](https://github.com/qurle/type)) - A local-first zen editor with import, export and publishing.
- [standardnotes-milkdown](https://github.com/chuangzhu/standardnotes-milkdown) - A community Milkdown editor for [Standard Notes](https://standardnotes.com/).
- [Doclea](https://github.com/FalkZ/doclea) - An online document editor.
- [Markdific](https://markdific.com/) - A desktop Markdown viewer and editor for macOS, Windows and Linux. The editor is built with Milkdown.
- [deepin-editor](https://github.com/linuxdeepin/deepin-editor) - The text editor of the deepin desktop. Its Markdown preview is rendered with Milkdown.

#### Other

- [typelog](https://typelog.dev) - A microblogging platform for developers. Posts and comments are written with Milkdown.
- [Howdz Dashboard](https://github.com/leon-kfd/Dashboard) - A browser start page built from configurable components.
- [Primal](https://github.com/PrimalHQ/primal-web-app) - A web client for Nostr. Long-form articles are rendered with Milkdown.
- [vite-plugin-book](https://github.com/Saul-Mirone/vite-plugin-book) - A Vite plugin that generates and manages documentation websites. _(archived)_

## Community Plugins & Integrations

- [@cherry-markdown/milkdown](https://www.npmjs.com/package/@cherry-markdown/milkdown) - A WYSIWYG Milkdown editor that uses Cherry Markdown's parsing and themes, with ECharts, Mermaid and math renderers.
- [milkdown-plugin-file](https://github.com/omarmir/milkdown-plugin-file) - Adds remark directive support and a ProseMirror component for file uploads.
- [milkdown-mentions-plugin](https://github.com/zgrybus/milkdown-mentions-plugin) - Mention people and turn the mentions into links.
- [milkdown-plugin-image-picker](https://github.com/LittleSound/milkdown-plugin-image-picker) - Select and upload images from a file picker.
- [milkdown-plugin-placeholder](https://github.com/HexMox/milkdown-plugin-placeholder) - 🌈 A placeholder plugin.
- [milkdown-plugin-plandalf](https://github.com/plandalf/milkdown-plugin-plandalf) - Buy button, inline checkout and deadline timer blocks, saved in Markdown as leaf directives.
- [milkdown-plugin-shiki](https://www.npmjs.com/package/milkdown-plugin-shiki) - Code block highlighting with [Shiki](https://shiki.style/).
- [@ezone-devops/milkdown-plugin-directive-fallback](https://www.npmjs.com/package/@ezone-devops/milkdown-plugin-directive-fallback) - Renders every directive as text, which avoids parse errors when using remark-directive.
- [@star-dancer/milkdown](https://www.npmjs.com/package/@star-dancer/milkdown) - Angular integration.
- [coditor](https://github.com/jiannei/coditor) - A collection of unofficial plugins, including placeholder, Shiki and a remote uploader.
- [AI detector](https://github.com/assetfeed/ai-detector-plugins/tree/main/packages/milkdown) - Plugin that checks English text for likely AI-written passages and marks them beside the text, using a ProseMirror plugin view, without changing the document.
- [milkdown-lab](https://github.com/enpitsuLin/milkdown-lab) - A collection of unofficial plugins, including [split editing](https://www.npmjs.com/package/@milkdown-lab/plugin-split-editing). _(archived)_

> Some community plugins were written for Milkdown v6 or earlier v7 releases. Check compatibility before using them.

## Contributing

Using Milkdown in your project, or built a plugin? Open a pull request that adds it to the right section, in this format:

```md
- [Name](link) - What it is, and how it uses Milkdown.
```

Organizations under [Notable Organizations](#notable-organizations) also appear in the logo wall at the top. If you represent one of them and want your logo updated or removed, please open an issue.
