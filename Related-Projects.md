Paperless has been around for a while now, and people have built tools that interact with it.

If you're one of them, please reach out and we can add your project to the list or you can update this wiki yourself. 

> Please note that the current Paperless-ngx team does not explicitly endorse, support or contribute to any of the projects / tools listed here.

<br>

[Mobile & Desktop Apps](#mobile--desktop-apps) | [Parser Plugins](#parser-plugins) | [API Clients](#api-clients) | [Monitoring](#monitoring) | [Add-Ons](#add-ons) | [Scripts](#scripts) | [Hosting Providers](#hosting-providers)

<br>

# Mobile & Desktop Apps 
[Mobile](#mobile) | [Desktop](#desktop) | [Mobile & Desktop](#mobile--desktop)

### Mobile
_List in alphabetical order_
 - [Archi — Paperless Scanner](https://apps.apple.com/app/id6762153317): <kbd>iOS</kbd> by Arne Stenmanns<br>
   Full Paperless-ngx client with on-device AI (Gemma 4) for metadata extraction before upload. Offline-first with local draft queue. OCR via Apple Vision — no cloud.
 - [Keeplys](https://keeplys.com): <kbd>[iOS](https://apps.apple.com/us/app/keeplys/id6756133878)</kbd> by James Samuel<br>
   Document scanning app that integrates with Paperless-ngx and [feeds directly to your instance](https://keeplys.com/blog/paperless-ngx-integration-guide/).
 - [Less Paper](https://github.com/plu/less-paper): <kbd>iOS/iPadOS</kbd> by [Johannes Plunien](https://github.com/plu)<br>
   Native iOS client for Paperless-ngx
- [Paperiton](https://fravaccaro.com/paperiton/): <kbd>Sailfish OS</kbd> by fravaccaro<br>
   Native client for Paperless-ngx. It supports search, tags, correspondents and saved views. It can upload files from the device or the camera.
 - [Paperless Document Scanner](https://apps.apple.com/us/app/paperless-document-scanner/id6752807454): <kbd>iOS</kbd> by [Dennis App Development](https://dennisappdevelopment.nl/)<br>
   Document scanner app for Paperless-ngx.
 - [Paperless Mobile](https://github.com/astubenbord/paperless-mobile): <kbd>Android</kbd> by [Anton Stubenbord](https://github.com/astubenbord)<br>
   A modern, feature rich app for Paperless-ngx.
 - [Paperless NGX Uploader](https://github.com/gmag11/Paperless_ngx_uploader): <kbd>[Android]</kbd> by [Germán Martín](https://github.com/gmag11)<br>
   Share any files from your application with Paperless-ngx. Very simple, but works with all mobile scanning apps that allow you to share scanned documents.
 - [PaperNext](https://beta.rebtsoft.com/api/apps/papernext): <kbd>Android</kbd> <kbd>iOS</kbd> by [Rebtsoft (Björn Ternes)](https://github.com/ternes3)<br>
   A modern unofficial client for Paperless-ngx (API v9).
 - [QuickScan](https://www.quickscanapp.com): <kbd>iOS</kbd> by [iSolid apps](https://isolidapps.com/)<br>
   Free, feature-rich app, that supports scanning directly into Paperless-ngx.
 - [Swift Paperless](https://github.com/paulgessinger/swift-paperless): <kbd>iOS/iPadOS</kbd> by [Paul Gessinger](https://github.com/paulgessinger)<br>
   Native app for interacting with a Paperless-ngx installation to manage documents.
 - [ScanToPaperless](https://github.com/garo/scantopaperless): <kbd>[Android](https://github.com/garo/scantopaperless/releases/tag/v0.0.3)</kbd> by [Juho Mäkinen](https://github.com/garo)<br>
   Simply uses Androids native document scanner and uploads via API. Barebone user interface but simply elegant scanning.
 - [Waraq](https://github.com/mhakmi/waraq): <kbd>Android</kbd> by [Mohammed Hakmi](https://github.com/mhakmi)<br>
   Open-source (MIT) client for Paperless-ngx 3.0 and newer. Scan with Google's document scanner, upload in the background, clear your inbox, search, and edit documents. In closed testing on [Google Play](https://play.google.com/apps/testing/dev.mhakmi.waraq).


See also the Wiki page about recommended [mobile scanner apps](https://github.com/paperless-ngx/paperless-ngx/wiki/Scanner-&-Software-Recommendations#mobile-phone-software).

### Mobile & Desktop
_List in alphabetical order_
 - [Less Paper](https://apps.apple.com/app/apple-store/id6464425056): <kbd>macOS/iOS/iPadOS</kbd> by [AptumTek](https://aptumtek.com/)<br>
   Yet another native iOS app for Paperless-ngx (supporting forward-auth like Authelia or Authentik).
 - [Paperless 24](https://apps.apple.com/app/id6770317210): <kbd>macOS/iOS/iPadOS</kbd> by [Thomas Dillmann](https://dillwerk.de/apps/paperless24/)<br>
   Native client with document and network scanning, offline access, deadlines, e-invoices and on-device AI.
 - [Paperparrot](https://github.com/LeoKlaus/Paperparrot): <kbd>macOS/iOS/iPadOS</kbd> by [Leo Wehrfritz](https://github.com/LeoKlaus)<br>
   A native Swift/SwiftUI client. Works offline and supports network scanners.
 - [Scanicle](https://scanicle.com/docs/paperless.html): <kbd>Web (PWA)</kbd> by [Scanicle](https://scanicle.com/)<br>
   Free document scanner that runs in the browser on phones and computers. Sends the PDF from your browser straight to your own Paperless-ngx; nothing is uploaded anywhere else.

### Desktop
_List in alphabetical order_
 - [Lectoscan](https://github.com/Ariazonaa/lectoscan): <kbd>Rust</kbd> by [Ariazonaa](https://github.com/Ariazonaa)<br>
   Scans with ScanSnap scanners over Wi-Fi without ScanSnap Home (iX1600 and iX1300 tested), on Windows, Linux and macOS, or headless with a Docker image on a Raspberry Pi or NAS. Crops, straightens and OCRs the pages, then uploads them through the API with correspondent, document type, tags and the letter's date. [Setup](https://lectoscan.com/scansnap-paperless-ngx.html)
 - [PaperlessUploader](https://github.com/Walfrosch92/PaperlessUploader_by_Walfrosch92): <kbd>Python</kbd> by [Walfrosch92](https://github.com/Walfrosch92)<br>
   Upload documents to your self-hosted Paperless-ngx via right-click (Windows) or by dropping files onto the Dock (macOS).
  - [Paperless Desk](https://github.com/Walfrosch92/Paperless-Desk): <kbd>Dart</kbd> <kbd>Flutter</kbd> by
  [Walfrosch92](https://github.com/Walfrosch92)<br>Desktop client for Paperless-ngx (Windows & macOS) – search,
  view, edit, upload, scan, AI chat, inbox mode, offline reading and administration.
 - [Paperless-Scannner](https://github.com/nfons/Paperless-Scanner): <kbd>C#</kbd> by: [nfons](https://github.com/nfons)<br>
   Scan client that scans from your scanner and uploads directly to your Paperless-ngx instance.
 - [Scan to Paperless](https://github.com/sbrunner/scan-to-paperless): <kbd>Python</kbd> by [Stéphane Brunner](https://github.com/sbrunner)<br>
   Scan and prepare (crop, deskew, OCR, ...) your documents for use in Paperless-ngx.

<details>
<summary>Former Projects</summary><br>

- **Mobile** _(List in alphabetical order)_
  - [~~Paperless App~~](https://github.com/bauerj/paperless_app): <kbd>Android</kbd> by [Johann Bauer](https://github.com/bauerj)<br>
    A mobile application for Paperless-ngx.
  - [~~Paperless Share~~](https://github.com/qcasey/paperless_share): <kbd>Android</kbd> by [Quinn Casey](https://github.com/qcasey)<br>
    Share any files from your application with Paperless-ngx. Very simple, but works with all mobile scanning apps that allow you to share scanned documents.
  - [~~Scan4Paperless~~](https://apps.apple.com/us/app/scan4paperless/id1629964055): <kbd>iOS</kbd> by Christian Hofmann<br>
    Scanning & feeding your Paperless-ngx instance made easy.

- **Desktop** _(List in alphabetical order)_
  - [~~Paperless Desktop~~](https://github.com/thomasbrueggemann/paperless-desktop): <kbd>macOS</kbd> by [Thomas Brüggemann](https://github.com/thomasbrueggemann)<br>
    macOS app that uses the Paperless-ngx API to manage your document scans.

</details>

# Parser Plugins

See the [docs](https://docs.paperless-ngx.com/advanced_usage/#parser-plugins) about installing custom parser plugins.

* [German E-Rechnung parser](https://github.com/bitbetterde/paperless-ngx-erechnung)
* [Docling parser](https://github.com/T-Eberle/paperless-docling-parser)
* [weasyprint parser](https://github.com/camerono/paperless-weasyprint)
* [Alternative e-mail parser](https://github.com/toweosp/paperlessngx-mail-parser) for including mail attachments in preview/archive pdf
* [MJP-Parser](https://github.com/toweosp/paperlessngx-mjp-parser) for zip files from german ["Mein Justizpostfach"](https://mjp.justiz.de/)
* [EPUB parser](https://github.com/guan-tends/paperless-epub-parser) for `.epub` books, making their text full-text searchable
* [Nace NDI parser](https://github.com/nace-ai/paperless-ngx-nace) for scans, Word, PowerPoint, Excel, HTML and email, read by Nace's hosted document API (cloud, billed per page)

# API Clients
_List in alphabetical order_
 - [Paperhooks](https://github.com/hansmi/paperhooks/): <kbd>Go</kbd> by [Michael Hanselmann](https://github.com/hansmi)<br>
   Toolkit for writing consumption hooks, includes a REST API client.
 - [Paperless Export API](https://github.com/McTristan/ExportPaperless): <kbd>C#</kbd> by [Sandro Lange](https://github.com/McTristan/)<br>
   A .NET 8 based Web API to access the Paperless-ngx API and export documents and metadata into a .zip-file containing an Excel file with all the metadata and the corresponding .pdf files.
 - [paperless-export](https://github.com/Ildana-ai/paperless-export): <kbd>Python</kbd> by [Ildana](https://github.com/Ildana-ai)<br>
   Exports a filtered document list or a saved view to CSV, XLSX, JSON or JSONL with custom fields as columns, and fails unless its row count matches the API's own count. Read-only CLI, optional local browser form, optional PDF pack beside the sheet.
 - [Paperless-ngx CLI](https://github.com/marcelbrueckner/paperless-ngx-cli): <kbd>Python</kbd> by [Marcel Brückner](https://github.com/marcelbrueckner)<br>
   A command-line interface for Paperless-ngx.
 - [Paperless-ngx Document Data Exporter (dde)](https://github.com/dast5022/paperless-dde): <kbd>VBA</kbd> by [dast5022](https://github.com/dast5022/)<br>
   A template for Microsoft Excel to export document data to Excel via REST API.
 - [Paperless-ngx-Export](https://github.com/steffenglock/Paperless-ngx-Export-): <kbd>Python</kbd> by [Steffen Glock](https://github.com/steffenglock)<br>
   A web interface for querying, filtering, and exporting document metadata as CSV from Paperless-ngx.
 - [paperless-rs](https://github.com/boul2gom/paperless-rs): <kbd>Rust</kbd> by [boul2gom](https://github.com/boul2gom)<br>
   An asynchronous library for the Paperless-ngx document manager.
 - [PyPaperless](https://github.com/tb1337/paperless-api): <kbd>Python</kbd> by [Tobias Schulz](https://github.com/tb1337)<br>
   Asynchronous wrapper for the REST API.

# Monitoring
_List in alphabetical order_
 - [prometheus-paperless-exporter](https://github.com/hansmi/prometheus-paperless-exporter): <kbd>Go</kbd> by [Michael Hanselmann](https://github.com/hansmi)<br>
   A [Prometheus](https://prometheus.io/) metrics exporter. Uses the REST API.

# Add-Ons
_List in alphabetical order_
 - [ix500-netscan](https://github.com/dasmaddin/ix500-netscan): <kbd>Python</kbd> by [dasmaddin](https://github.com/dasmaddin)<br>
   Lets a ScanSnap iX500 scan over Wi-Fi straight into the consume folder, without ScanSnap Cloud or ScanSnap Home. Runs in Docker on Linux: press the scan button and one PDF per batch appears in the folder.
 - [mcp-server-paperless](https://github.com/gardenbaum/mcp-server-paperless): <kbd>Python</kbd> by [gardenbaum](https://github.com/gardenbaum)<br>
   MCP (Model Context Protocol) server for Paperless-ngx 3.x. AI clients such as Claude, Cursor or VS Code can find, read, file and upload documents by name and run saved views. Read-only mode, and confirmation before anything is deleted or shared.
 - [notionless](https://github.com/Script-hpp/notionless): <kbd>Rust</kbd> by [Script-hpp](https://github.com/Script-hpp)<br>
   One-way sync from a Notion database into Paperless-ngx as Markdown documents, diffed by content hash rather than timestamps.
 - [PaperCortex](https://github.com/renefichtmueller/PaperCortex): <kbd>TypeScript</kbd> by [René Fichtmüller](https://github.com/renefichtmueller)<br>
   Search a Paperless-ngx archive by meaning with local Ollama embeddings, extract receipt data, and export bookings in DATEV or CSV format. Includes a web interface and an MCP server.
 - [Paperless Mailservice](https://github.com/carlosz1986/paperless-mailservice): <kbd>Go</kbd> by [carlosz1986](https://github.com/carlosz1986)<br>
   Sends custom tagged documents to one or more defined email addresses (different rulesets possible).
 - [Paperless Telegram Bot](https://github.com/GeiserX/paperless-telegram-bot): <kbd>Python</kbd> by [Sergio Fernández](https://github.com/GeiserX)<br>
   Manage Paperless-ngx documents entirely through Telegram — upload files, search by content, organize metadata, review your inbox, and download documents
 - [paperless-ai](https://github.com/clusterzx/paperless-ai): <kbd>JavaScript/NodeJS</kbd> by [Clusterzx](https://github.com/clusterzx)<br>
   An automated document analyzer for Paperless-ngx using OpenAI API to automatically analyze and tag your documents and add correspondents.
 - [Paperless-AIssist](https://github.com/nyxtron/paperless-aissist): <kbd>Python</kbd> <kbd>TypeScript</kbd> by [nyxtron](https://github.com/nyxtron)<br>
   AI-powered document processing middleware for Paperless-ngx.
 Tag a document with `ai-process` and it gets automatically classified, titled, tagged, and enriched with custom fields. Works with [Ollama](https://ollama.ai/) (local), [OpenAI](https://openai.com/), and [Grok (xAI)](https://x.ai/).
- [paperless-beleg-ocr](https://github.com/klaracase/paperless-beleg-ocr): <kbd>Python</kbd> <kbd>Docker</kbd> by [klaracase](https://github.com/klaracase)<br>100% offline German and EU accounting OCR add-on for Paperless-ngx powered by `klaracase/beleg-ocr-0.8b` (Apache-2.0, 711 MiB, CPU-only via `llama-server`). Drop-in GHCR Docker Compose override (`PAPERLESS_POST_CONSUME_SCRIPT` with zero `pip install` inside Paperless, plus backfill CLI) that extracts invoices, Sparkasse S/H bank statements, hospitality receipts, and payroll slips into native dates, correspondents, custom fields, verification tags, and structured notes.
 - [PaperlessBrain](https://github.com/Vailsen/paperless-brain): <kbd>Python</kbd> by [Vailsen](https://github.com/Vailsen)<br>
  Local AI layer for your archive: a vision LLM reads every page, an agent searches and cites
  your documents in chat, extracted deadlines land on a dashboard. Fully local on Ollama, or
  any OpenAI/Anthropic-style API; Paperless handles users and permissions. Installable PWA.
  MIT, alpha.
 - [paperless-gpt](https://github.com/icereed/paperless-gpt): <kbd>Go</kbd> by [icereed](https://github.com/icereed)<br>
   A tool designed to generate accurate and meaningful document titles and tags for Paperless-ngx using Large Language Models (LLMs).
 - [paperless-llm-workflows](https://github.com/ju6ge/paperless-llm-workflows): <kbd>Rust</kbd> by [Felix Richter](https://github.com/ju6ge)<br>
   An extension to `paperless-ngx` enabling local language model based workflow automation.
- [paperless-local-ai](https://github.com/lucaperl/paperless-local-ai): <kbd>Rust</kbd> <kbd>Python</kbd> by [lucaperl](https://github.com/lucaperl)<br>CPU-first local AI companion for Paperless-ngx, designed for modest hardware. Replaces Tesseract with PaddleOCR, adds automatic metadata classification and tagging, and provides lightweight multi-turn document chat/RAG.
 - [paperless-mcp](https://github.com/nloui/paperless-mcp): <kbd>JavaScript/NodeJS</kbd> by [Nick Loui](https://github.com/nloui)<br>
   Allows for interacting with Paperless-ngx using AI clients, such as Claude Desktop, through MCP (Model Context Protocol).
 - [paperless-mcp (TypeScript fork)](https://github.com/baruchiro/paperless-mcp): <kbd>TypeScript/NodeJS</kbd> by [Baruch Odem](https://github.com/baruchiro)<br>
   A community-driven fork of nloui’s MCP server, fully open source and migrated to TypeScript. Enables AI clients (like Claude Desktop) to manage Paperless-ngx via MCP, with a focus on extensibility and community contributions.
 - [paperless-nextcloud-sync](https://github.com/Flo-R1der/paperless-nextcloud-sync): <kbd>bash</kbd> by [Florian Frei](https://github.com/Flo-R1der)<br>
   Real-time synchronization from Paperless-ngx to Nextcloud (or any other WebDAV location, like ownCloud or OpenCloud).
 - [PaperPull](https://github.com/rheeloaded/paperpull): <kbd>Python</kbd> by [Rheeloaded](https://github.com/rheeloaded)<br> Local, open-source tool for collecting available years of statements and receipts from banks, credit cards, retailers, utilities, government sites, and other providers. Saves organized PDFs locally for use with Paperless-ngx and can export supported transactions and purchase histories to spreadsheets.
 - [PaperTree](https://github.com/sommer79/papertree): <kbd>Python</kbd> <kbd>JavaScript</kbd> by [Sascha Sommer](https://github.com/sommer79)<br>
   A read-only folder tree over Paperless-ngx: nested views with inherited filters, subfolders that build themselves from your documents' values, and OR across subfolders the API cannot express alone. Own list, tile view and PDF viewer. Five languages, taken from your Paperless settings. No token of its own — it passes your session cookie through.
 - [plasn](https://github.com/peterthepeter/plasn): <kbd>TypeScript</kbd> by [peterthepeter](https://github.com/[peterthepeter](https://github.com/peterthepeter))<br>
   Browser-based ASN label and separator sheet generator for Paperless-ngx.

 - [Seekloft](https://github.com/aortmannm/seekloft): <kbd>Python</kbd> <kbd>TypeScript</kbd> by [aortmannm](https://github.com/aortmannm)<br>
   Search Paperless-ngx documents together with Nextcloud files, mail, Mealie recipes and Home Assistant entities. Combines keyword search with a local multilingual model, only reads from Paperless-ngx, and links each result to the document. Runs in Docker. Code and this description were written by AI (Claude).
 - [Tagvico](https://github.com/arturict/tagvico-ai): <kbd>TypeScript/NodeJS</kbd> by [Artur](https://github.com/arturict)<br>
   Self-hosted automation and companion for Paperless-ngx that classifies document metadata, supports archive search and chat, tracks document actions, and proposes controlled tag cleanup. Works with local Ollama and configured hosted or subscription-backed model providers.

# Scripts
_List in alphabetical order_
 - [Paperless ASN List Exporter](https://github.com/jimmy-ck/paperless-asn-list): <kbd>Python</kbd> by [Christopher](https://github.com/jimmy-ck)<br>
   Python script that fetches documents within a specified ASN range via API from Paperless-ngx, optionally group them by custom fields (e.g., "StorageBox"), and export the results to tab-separated CSV files.
 - [Paperless Scripts Collection](https://github.com/marcelbrueckner/paperless.sh): <kbd>Shell</kbd> <kbd>Python</kbd> by [Marcel Brückner](https://github.com/marcelbrueckner) & Others<br>
   A community-sourced collection of (not only) Shell scripts around Paperless-ngx.
 - [paperless-ngx-postprocessor](https://github.com/jgillula/paperless-ngx-postprocessor): <kbd>Python</kbd> by [Jeremy Gillula](https://github.com/jgillula)<br>
   A powerful and customizable postprocessing script to automatically set titles, ASNs, and created dates based on data extracted from the contents of your documents.
 - [paperless-tsa](https://github.com/Butanal/paperless-tsa): <kbd>Shell</kbd> by [Butanal](https://github.com/Butanal)<br>
   Post-consume script for Paperless-ngx, allowing to automatically timestamp uploaded documents against an RFC 3161 timestamping authority (TSA).

- [PaperSnap](https://github.com/miya1434/PaperSnap): <kbd>Powershell 5.1</kbd> by [Miya1434](https://github.com/miya1434)<br>
  A lightweight tool to upload images directly from your Windows clipboard to Paperless-ngx with dynamic tag auto-completion, automatic tag creation, notes support, and a background AutoHotkey global launcher.

# Hosting Providers
> As noted above, the Paperless-ngx team does not explicitly verify or endorse any of the products listed here.  

_List in alphabetical order_

- [Cloudron](https://www.cloudron.io/store/com.paperlessng.cloudronapp.html)
- [DigitizerSpace](https://www.digitizerspace.com/solutions/paperless)
- [Elestio](https://elest.io/open-source/paperless-ngx)
- [Hostim.dev](https://hostim.dev/docs/templates/paperless-ngx/)
- [Hostinger](https://www.hostg.xyz/aff_c?offer_id=815&aff_id=243456&url_id=6814)
- [JinBuilds](https://jinbuilds.de/hosting/paperless-ngx/)
- [NUXOA](https://nuxoa.de/paperless-ngx-server)
- [Paperless anywhere](https://paperless.le-space.de/en/)
- [Paperless-home](https://paperless-home.com)
- [Paperless-Hosting.de](https://paperless-hosting.de)
- [Pethost](https://console.pethost.dev/?template=paperless-ngx)
- [podway](https://podway.io/start?app=paperless-ngx&ref=docs-paperless-ngx)
- [Selfhost.dev](https://selfhost.dev/deploy/paperless/?utm_source=paperless-ngx&utm_medium=wiki&utm_campaign=oss_partnerships)
- [Weeny.Cloud](https://weeny.cloud/deploy/paperless-ngx)
- [Zenith](https://zenith.hosting/host/paperless-ngx)
- [PikaPods](https://www.pikapods.com/apps/paperless-ngx)