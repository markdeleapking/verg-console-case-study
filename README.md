# Cloudverg Console

**One agent and one console for small teams that run their own servers: the network, the rules, monitoring and on-call, server health, server sizing, certificates, backups, git copies, deploys and audit evidence.**

[Live site](https://cloudverg.com/products/console/) · [Ten minute demo](https://youtu.be/O629VyUkZgk) · Built and run by [Mark King](https://markdeleapking.com) at [CloudVerg](https://cloudverg.com/)

![Cloudverg Console product page](screenshots/desktop.png)

## The problem

Teams with servers in several clouds, an office and a few laptops end up with a different tool for every job: a VPN here, firewall rules edited server by server there, a monitoring service that cannot see private machines, and screenshots collected by hand when an auditor asks. The pieces never agree with each other, so nobody can say what changed just before something broke or what is really enforced today.

## What I built

[Cloudverg Console](https://cloudverg.com/products/console/) is the workspace that holds the Verg products. They share one set of nodes, one policy and one change log, which is what lets each one use the facts of the others.

- **[VergLaunch](https://console.cloudverg.com/docs/launch).** A first-day checklist for a new company: DNS, email authentication, GitHub org rules, the private network and monitors, with guided steps for the parts that must stay with a person.
- **[VergAI](https://console.cloudverg.com/docs/vergai).** Watches every Verg product, finds issues and applies safe fixes on its own. It starts in tell-me mode, and every action is audited.
- **[VergAI Command](https://cloudverg.com/products/vergcommand/).** The work board that comes with VergAI. Test, build, deploy, verify and rollback run on small runners on your own machines, with rules and approvals, and the built-in pipelines need no AI credit.
- **[VergAI Plan](https://cloudverg.com/products/vergplan/).** Hand-off plans that come with VergAI. A thread or a person writes a list of steps once, and it runs to the end on your own machines: tests, a merge that only moves main forward, a ship through the normal gate and a check that the site works, even with the laptop shut.
- **[VergMesh](https://cloudverg.com/products/vergmesh/).** One WireGuard network across clouds, offices and laptops. One command per server, keys made on each machine and never sent to the console, and tunnels that stay up if the console is down. Routes carry traffic only after a person approves them.
- **[VergShield](https://cloudverg.com/products/vergshield/).** One readable policy turned into nftables rules on every node. Rules are tested as you type, tried in watch mode first, versioned, and easy to undo. Before enforcing, it lists the connections it would drop.
- **[VergMind](https://cloudverg.com/products/vergmind/).** Monitoring for websites, ports, certificates, DNS, cron jobs by check-in, and private services from inside the network. It learns what is normal for each hour of the week and opens an incident only on a real change, listing what changed just before. It runs on-call and escalation and keeps status pages, and it imports monitors from UptimeRobot and Better Stack and on-call schedules from Opsgenie and PagerDuty.
- **[VergVitals](https://cloudverg.com/products/vergvitals/).** Disk, memory, load, failed services, containers and waiting updates, read by the agent already running for VergMesh. A trend over the last three days warns when a disk will fill, days ahead.
- **[VergRail](https://cloudverg.com/products/vergrail/).** Measures the path between the server next to your data and the server next to your GPUs with real traffic, then plans the transfer: how many streams, how long it takes and what the egress costs. A traffic meter counts what each link carries.
- **[VergFit](https://cloudverg.com/products/vergfit/).** Shows whether each server is the right size, and what a smaller plan at Hetzner, Contabo, OVHcloud or DigitalOcean would save.
- **[VergForge](https://cloudverg.com/products/vergforge/).** Blueprints as OpenTofu you can read and keep in your own repository, for six clouds, plus a cloud-init file and script for any other Linux server. The gateway joins the mesh by itself on first boot, with its route ready to approve.
- **[VergCert](https://cloudverg.com/products/vergcert/).** Every certificate your names serve, with renewal warnings and a watch on the public certificate logs for your domains.
- **[VergShip](https://cloudverg.com/products/vergship/).** Deploys apps from git onto your own servers with a health-checked switch and one-command rollback, and imports Heroku apps from their Procfile and app.json, previewed first. It also runs signed operations and keeps sealed secrets. The console can run no command on its own.
- **[VergCloud](https://cloudverg.com/cloud/).** Cloud servers with a bill you can read: one price for the month, paid before it starts, and no charge per request. An unpaid server stops and runs up no debt. The waitlist is open.
- **[VergStandby](https://cloudverg.com/products/vergstandby/).** A second server kept ready to take over. It follows your Postgres database seconds behind and your files every two minutes. Five witnesses watch, and three must agree before anything moves. From $29 a month.
- **[VergKeep](https://cloudverg.com/products/vergkeep/).** Backups of PostgreSQL databases (one dump per database, native or Docker) and folders on Linux machines. Copies stay on your own machines in at least two places, reached over the private mesh with one login per source. Each backup is encrypted with a key made on the source that never leaves it, so the console never holds it. It keeps daily, weekly and monthly copies with a 7-day hold on the storage machines against deletion, opens a VergMind incident when a backup is late or fails, and restores copies into a throwaway server or folder with no network access, on a schedule or on demand, reporting the tables, rows or files that came back. A VergProof control reads the result from live state.
- **[VergVault](https://cloudverg.com/products/vergvault/).** Keeps git repositories on two or more of your own Linux machines on a VergMesh network: a primary and copies. Copies travel over the private network every five minutes by fast-forward only, never forced and never deleted, and a diverged branch is left alone and reported. Push keys can run git and nothing else. Every copy gets a weekly git fsck, and a stale, behind, diverged, damaged or mirror problem opens a VergMind incident. "Verify a restore" clones every repository into a temporary folder, runs git fsck, matches it with the copy and deletes the clone. Push-only mirrors to GitHub or GitLab are available. A VergProof control covers source code kept in two or more places and checked weekly.
- **[VergProof](https://cloudverg.com/products/vergproof/).** Audit controls read from live state and mapped to SOC 2, ISO 27001, PCI DSS, HIPAA, the CIS Controls, NIST CSF 2.0 and CISA CPG 2.0. An auditor gets a read-only link or an evidence pack checked against a SHA-256 manifest.
- **[VergCrew](https://cloudverg.com/products/vergcrew/).** One page to bring a person in or take them out across Google Workspace, Microsoft 365, GitHub, Slack and your own servers, with one record of what changed.
- **[VergGate](https://cloudverg.com/products/verggate/).** Safe access for AI coding agents over MCP: each agent gets scoped, logged and revocable access to the servers, logs and read-only database queries you allow, off until you allow it.
- **[VergSafe](https://cloudverg.com/products/vergsafe/).** Team passwords, API tokens, SSH keys and env files, sealed on your own device before they leave it, with browser fill, health checks and keys for servers and agents.
- **[VergApps](https://cloudverg.com/products/vergapps/).** Open-source business apps installed on your own servers, each with single sign-on, a monitor, a certificate and backups.
- **[VergSSO](https://cloudverg.com/products/vergsso/).** People open your business apps with the one account they already have. It speaks OpenID Connect, lets you choose who may open each app, can ask for two steps, and ends access in one place.
- **[VergWatchdog](https://cloudverg.com/products/vergwatchdog/).** Every server decides every 20 seconds how much test, build and deploy work it takes, so live sites stay fast and a stopped runner restarts itself.
- **[VergGovernor](https://cloudverg.com/products/verggovernor/).** Apps, agents and scripts ask before they spend. Your rules and budgets answer allow, ask or deny with the reason, and say which AI model a kind of work gets.
- **[VergSign](https://cloudverg.com/productivity/vergsign/).** Sends contracts and gets them signed on any device, with no account for the signer. Everybody gets a sealed PDF with the full record, and there is no cap on documents.
- **[VergForms](https://cloudverg.com/productivity/vergforms/).** Makes forms and surveys to share as a link, a QR code or on a website. Each answer can save a client, open a task or send a contract to sign.
- **[VergWiki](https://cloudverg.com/productivity/vergwiki/).** Holds how a team does things, with versions and check dates, and publishes the parts customers need as a help center with your own brand.
- **[VergTasks](https://cloudverg.com/productivity/vergtasks/).** Plans work as a list, a board, a calendar or a timeline, and shows a client a page they can follow without an account.
- **[VergDeals](https://cloudverg.com/productivity/vergdeals/).** A sales pipeline that opens on the people who need you today, with a next step on every deal and a forecast. Imports from Pipedrive, HubSpot or CSV.
- **[VergTime](https://cloudverg.com/productivity/vergtime/).** Tracks hours with a timer or a week grid, warns before a budget runs out, and turns approved hours into an invoice. It takes no screenshots.
- **[VergInvoice](https://cloudverg.com/productivity/verginvoice/).** Sends proposals people accept online, turns them into invoices and reminds politely. The money goes straight to your bank.
- **[VergFiles](https://cloudverg.com/productivity/vergfiles/).** Shares files by link with a password and an end date, asks clients for papers with a list they fill in, and gives each client one page with files, papers to sign, invoices and progress.
- **[VergTables](https://cloudverg.com/productivity/vergtables/).** Keeps clients, stock, content and other lists in tables with typed columns, links and formulas, seen as a grid, a board, a calendar or a gallery. Imports CSV and Excel, with no price per editor.
- **[VergBoards](https://cloudverg.com/productivity/vergboards/).** An endless whiteboard for notes, shapes and drawing that a team works on at the same time, with templates, votes, a timer and guests who join from a link.
- **[VergChat](https://cloudverg.com/productivity/vergchat/).** Team chat with channels, threads, search over every message and quiet hours that are on from the start. A client joins one channel with a code by email and no account. Open channels move over from a Slack export.
- **[VergKeys](https://cloudverg.com/products/vergkeys/).** The API keys your product gives its own customers: make, rotate and revoke them, set monthly limits and allowed sites, and see calls by day. Only a fingerprint of a key is kept.
- **[VergMail](https://cloudverg.com/products/vergmail/).** Watches the mail records of up to 25 domains: MX, SPF, DMARC and DNSSEC every hour, and DKIM, MTA-STS, TLS-RPT, BIMI and DANE every day. It gives the exact record to publish and alerts when one gets weaker.
- **[VergCache](https://cloudverg.com/products/vergcache/).** Purges Cloudflare's edge cache after a deploy, the whole site or by path, tag, folder or host, then fetches the pages to prove the old copy is gone. It says why any page is not cached, on Cloudflare or another CDN, and reads and writes Cache Rules. Every command runs on your own computer with your own token.
- **[VergPerf](https://cloudverg.com/products/vergperf/).** Measures up to 10 pages, hourly by default: time to first byte, whether the edge caches the page, and its weight. It learns what is usual for each page and opens an incident when one slows down or falls out of the cache. One line of script adds Core Web Vitals from real visitors, with no cookies.

The console itself adds single sign-on and SCIM provisioning, workspace time zones, an audit log delivered to your own system as signed JSON, and an API with an OpenAPI description.

Two more products are sold on their own. [Verg-GOD](https://cloudverg.com/products/verg-god/) runs on your own computer and does the admin work an AI agent asks for, under your rules: $12 a computer a month or $120 a year. [Verg Calendar](https://cloudverg.com/productivity/verg-calendar/) is a booking page that also books from pasted times: $12 a month or $120 a year. Both are free for 14 days.

## Pricing and getting started

- **Pay for what you use.** Pick a size and pay one of three prices. At Starter, Team and Business size, any one product is $19, $59 or $179 a month, a package is $39, $129 or $379, and All products, VergAI included, is $99, $349 or $999. VergStandby has its own price: $29, $99 or $299. The eleven Verg Work apps (VergSign, VergForms, VergWiki, VergTasks, VergDeals, VergTime, VergInvoice, VergFiles, VergTables, VergBoards and VergChat) come together at the package price. Pay yearly and get 2 months free. The setup checklist, VergMail, VergCache and VergPerf are free in every workspace.
- **Try it first.** The trial is 14 days with no card. After it, VergMesh, VergVault and VergCert stay free at a small size.
- **Start.** [Create a workspace](https://console.cloudverg.com/signup), name your network, and run the join command it gives you on each server. The products you pay for are on in the console, and the rest can be added from the billing page.

See [console pricing](https://cloudverg.com/pricing/console/) and the [docs](https://console.cloudverg.com/docs).

## Watch it

A ten minute walk through seven of the products on a real multi-region network, with chapters for each one.

<a href="https://youtu.be/O629VyUkZgk"><img src="screenshots/demo-film.jpg" alt="Cloudverg Console demo film on YouTube" width="640"></a>

## Architecture

```mermaid
flowchart LR
  P[Person in the console] --> W[Workspace<br/>nodes, policy, change log]
  W --> M[VergMesh<br/>WireGuard network]
  W --> S[VergShield<br/>policy to nftables]
  F[VergForge<br/>OpenTofu blueprint] -- gateway joins on first boot --> M
  M --> N[Node agent<br/>reports every 30 s]
  S -- rules per node --> N
  N --> V[VergVitals<br/>server health]
  N --> R[VergRail<br/>lane measurements]
  V --> I[VergMind<br/>incidents]
  R --> I
  W -- what changed just before --> I
  W --> K[VergKeep<br/>backups and restore tests]
  K -- late or failed --> I
  W --> T[VergVault<br/>git copies on your machines]
  T -- stale or damaged --> I
  W --> O[VergProof<br/>controls and evidence pack]
  I --> O
  W -- signed JSON --> A[Your audit system]
  N --> FI[VergFit<br/>right-size and savings]
  W --> C[VergCert<br/>certificates and CT logs]
  C -- expiring or unexpected --> I
  W --> SH[VergShip<br/>app deploys, signed operations]
  SH -- per node --> N
  AI[VergAI<br/>finds issues, safe fixes] -. watches .-> I
  AI -. audited actions .-> W
```

## Engineering highlights

- **Keys stay on the machine.** Each node makes its own WireGuard keys and never sends them to the console, so the console cannot read the traffic.
- **The data plane outlives the control plane.** If the console is down nothing changes: tunnels that are up stay up.
- **Safe to enforce.** A policy is tested as you type, runs in watch mode first, and before enforcing it checks the last day of connections against the new text and lists any it would drop. Changes are versioned with a way back.
- **Incidents carry their cause.** Each incident lists the policy change, route approval or node outage that came just before it, because the same console recorded both.
- **Alerts wait for a real change.** A monitor is down after two failed checks in a row, and a public failure is confirmed from a second location before anyone is paged.
- **Forecasts, not thresholds.** Disk warnings come from a trend fitted to the last three days, with one big copy or restore set aside so it cannot fake a trend.
- **Measured transfer plans.** VergRail pings 20 times, finds the largest packet that passes whole, sends real traffic for ten seconds, then picks the fewest parallel streams that fill about 95 percent of the measured speed.
- **Evidence from the system itself.** Controls come from people, keys, nodes, the published policy, the audit log and monitoring, not from forms filled in by hand.

## Stack

WireGuard · nftables · OpenTofu and cloud-init · iperf3 · Single sign-on and SCIM · OpenAPI · signed JSON webhooks · SHA-256 evidence manifests

## Screens

<p>
  <img src="screenshots/phone.png" alt="Cloudverg Console on a phone" width="300">
</p>

---

<sub>The product source is private. This repository documents the product and the engineering decisions behind it. © 2026 [CloudVerg](https://cloudverg.com/) LLC. All rights reserved.</sub>
