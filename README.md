# CloudVerg Console

**One console for running servers, people, AI agents and client work. Take one product, a package for the job, or everything.**

[Live site](https://cloudverg.com/products/console/) · [Nineteen minute demo](https://youtu.be/9mhQgLNtUVw) · Built and run by [Mark DeLeap King](https://markdeleapking.com) at [CloudVerg](https://cloudverg.com/)

![CloudVerg Console: single sign-on, workspaces, the audit log and the API in one place](screenshots/desktop.png)

## The problem

Teams with servers in several clouds, an office and a few laptops end up with a different tool for every job: a VPN here, firewall rules edited server by server there, a monitoring service that cannot see private machines, and screenshots collected by hand when an auditor asks. The pieces never agree with each other, so nobody can say what changed just before something broke or what is really enforced today.

## What I built

[CloudVerg Console](https://cloudverg.com/products/console/) is the workspace that holds the Verg products. They share one set of nodes, one policy and one change log, which is what lets each one use the facts of the others.

### Four packages

| Package | For | What is in it |
|---|---|---|
| [Verg Servers](https://cloudverg.com/products/verg-servers/) | A team that runs its own servers | VergMesh, VergMind, VergDomains, VergKeep, VergShip |
| [Verg People](https://cloudverg.com/products/verg-people/) | A company that hires and faces an audit | VergCrew, VergSafe, VergProof |
| [Verg Agents](https://cloudverg.com/products/verg-agents/) | A team that lets AI agents work | VergGate, VergSafe, VergAI |
| [Verg Work](https://cloudverg.com/productivity/) | An agency or a service firm | Fourteen apps for client work, with VergVideo meetings, also sold as [VergSuite](https://vergsuite.com/) |

### The products

- **[VergMesh](https://cloudverg.com/products/vergmesh/).** One private WireGuard network across clouds, offices, laptops and phones. One command per server, keys made on each machine and never sent to the console, and tunnels that stay up if the console is down.
  - [VergShield](https://cloudverg.com/products/vergshield/), the policy part: one readable policy turned into nftables rules on every node, tested as you type, tried in watch mode first and easy to undo.
  - [VergRail](https://cloudverg.com/products/vergrail/), the data lanes: measures the path to your GPUs with real traffic, then plans the transfer with its time and egress cost.
  - [VergForge](https://cloudverg.com/products/vergforge/), the blueprints: OpenTofu you can read, for cloud networks that join the mesh by themselves on first boot.
- **[VergMind](https://cloudverg.com/products/vergmind/).** Watches sites, ports, certificates, cron jobs and private services, learns what normal looks like and lists what changed just before an incident. On-call, escalation and status pages are included.
  - [VergVitals](https://cloudverg.com/products/vergvitals/), server health: disk, memory, load and failed services, with a warning days before a disk fills.
  - [VergFit](https://cloudverg.com/products/vergfit/), server sizes: whether each server is idle, oversized or right-sized, and which plan would hold it.
  - [VergPerf](https://cloudverg.com/products/vergperf/), site speed: measures your live sites every hour.
- **[VergDomains](https://cloudverg.com/products/vergdomains/).** Certificates, mail records and what ends soon for every name you own.
  - [VergCert](https://cloudverg.com/products/vergcert/), certificates: warns when a renewal fails and watches the public certificate logs for anything issued in your name.
  - [VergMail](https://cloudverg.com/products/vergmail/), mail records: checks them every day and gives the exact record to publish for each problem.
- **[VergKeep](https://cloudverg.com/products/vergkeep/).** Databases and folders backed up, encrypted, to two or more of your own machines. The key is made on the source and never leaves it. Restore tests prove that the copies come back.
  - [VergVault](https://cloudverg.com/products/vergvault/), source code: git repositories on more than one of your own machines, copied by fast-forward only, never forced and never deleted, and checked every week.
- **[VergShip](https://cloudverg.com/products/vergship/).** Deploys a commit to your own servers, switches with no downtime and rolls back, with sealed secrets. The console can run no command on its own: root on each server allows the verbs, and every request is signed on your own computer.
  - [Verg Command](https://cloudverg.com/products/vergcommand/), pipelines: a work board for test, build, deploy, verify and rollback, run by small runners on your own machines. None of it needs AI.
  - [Verg Plan](https://cloudverg.com/products/vergplan/), hand-off plans: a list of steps written once runs to the end, even with the laptop shut.
  - [VergApps](https://cloudverg.com/products/vergapps/), the app shelf: open source business apps on your own servers, with sign-in, a monitor, a certificate watch and backups.
  - [VergWatchdog](https://cloudverg.com/products/vergwatchdog/): each server decides every 20 seconds how much test, build and deploy work it takes.
  - [VergCache](https://cloudverg.com/products/vergcache/): purges Cloudflare's edge cache from the command line.
- **[VergCrew](https://cloudverg.com/products/vergcrew/).** One click to bring a person in or take them out across Google Workspace, Microsoft 365, GitHub, Slack, the private network and your servers, with one evidence record for the auditor.
  - [VergSSO](https://cloudverg.com/products/vergsso/), app sign-in: people open your other business apps with the account they already have. Take someone out and their next sign-in to every app is refused.
- **[VergSafe](https://cloudverg.com/products/vergsafe/).** Passwords, cards, notes, API tokens, SSH keys and env files, sealed on your own devices. The console cannot read them. Servers, CI and AI agents use secrets without being shown them.
- **[VergProof](https://cloudverg.com/products/vergproof/).** Audit controls read from what the workspace really runs and mapped to five frameworks, with answers to security questionnaires, access reviews, an evidence pack and a trust center.
- **[VergGate](https://cloudverg.com/products/verggate/).** Gives an AI coding agent its own identity and read-only access to your servers: logs, app status and SQL. The servers enforce it, and one button stops every agent.
  - [VergGovernor](https://cloudverg.com/products/verggovernor/), spending: allows, asks or denies by your rules and budgets, and keeps one ledger.
- **[VergAI](https://cloudverg.com/products/vergai/).** Watches every Verg product, explains an incident in plain words, fixes what a tested playbook can fix safely, proves the fix worked and hands the rest to a person with the steps written out. Ask answers questions from your live data, with a link to every source.
- **[Verg Work](https://cloudverg.com/productivity/).** Fourteen apps on one client list, sold together from $34.99 a month for the whole team, also on their own site as [VergSuite](https://vergsuite.com/): [VergForms](https://cloudverg.com/productivity/vergforms/), [VergDeals](https://cloudverg.com/productivity/vergdeals/), [VergSign](https://cloudverg.com/productivity/vergsign/), [VergTasks](https://cloudverg.com/productivity/vergtasks/), [VergTime](https://cloudverg.com/productivity/vergtime/), [VergInvoice](https://cloudverg.com/productivity/verginvoice/), [VergFiles](https://cloudverg.com/productivity/vergfiles/), [VergTables](https://cloudverg.com/productivity/vergtables/), [VergBoards](https://cloudverg.com/productivity/vergboards/), [VergChat](https://cloudverg.com/productivity/vergchat/), [VergVideo](https://cloudverg.com/productivity/vergvideo/), [VergWiki](https://cloudverg.com/productivity/vergwiki/) and [VergInbox](https://cloudverg.com/productivity/verginbox/), every mailbox in one window. VergVideo adds meetings in the browser, with a room on every VergCalendar booking, live captions, notes and action items that become tasks.

Every workspace also has a setup checklist, API keys for your own customers, VergMail, VergCache and VergPerf at no charge.

The console itself adds single sign-on and SCIM provisioning, workspace time zones, an audit log delivered to your own system as signed JSON, and an API with an OpenAPI description.

Beside the console, [Verg-GOD](https://cloudverg.com/products/verg-god/) does admin work on your own computer when Claude or a script asks, under your rules, from $12 a month. [VergCalendar](https://cloudverg.com/productivity/verg-calendar/) is a booking page that knows when you are free, from $12 a month. [VergStandby](https://cloudverg.com/products/vergstandby/) keeps a second server ready to take over, from $29 a month. [VergMail Hosting](https://vergone.com/software/email/) runs hosted mailboxes on your own domain or a CloudVerg address, from $4.99 a month. [VergRoyalties](https://cloudverg.com/products/vergroyalties/) licenses our content to AI companies, with a fixed price, payment before delivery and a signed receipt for every text.

## Pricing and getting started

Three prices, in US dollars a month for the whole workspace. A year costs ten months. The private network comes with anything you buy.

| Per month | Starter | Team | Business |
|---|---|---|---|
| Any one product | $19 | $59 | $179 |
| Verg Servers, Verg People or Verg Agents | $39 | $129 | $379 |
| Verg Work (VergSuite) | $34.99 | $98.99 | $198.99 |
| Everything, VergAI included | $99 | $349 | $999 |

- **Try it first.** 14 days of every product, with no card. After the trial a small private network (1 network, 10 nodes, 3 people), copies of 3 code repositories and certificate checks for 5 names stay free.
- **Start.** [Create a workspace](https://console.cloudverg.com/signup), name your network, and run the join command it gives you on each server.

See [console pricing](https://cloudverg.com/pricing/console/) and the [docs](https://console.cloudverg.com/docs).

## Watch it

A nineteen minute walk through the console on a real multi-region network, with a chapter for each part.

<a href="https://youtu.be/9mhQgLNtUVw"><img src="screenshots/demo-film.jpg" alt="CloudVerg Console demo film on YouTube" width="640"></a>

## Architecture

```mermaid
flowchart LR
  P[Person in the console] --> W[Workspace<br/>nodes, policy, change log]
  subgraph mesh [VergMesh]
    M[WireGuard network]
    S[VergShield<br/>policy to nftables]
    R[VergRail<br/>lane measurements]
    F[VergForge<br/>OpenTofu blueprint]
  end
  subgraph mind [VergMind]
    I[Incidents and on-call]
    V[VergVitals<br/>server health]
  end
  W --> M
  W --> S
  F -- gateway joins on first boot --> M
  M --> N[Node agent<br/>reports every 30 s]
  S -- rules per node --> N
  N --> V
  N --> R
  V --> I
  R --> I
  W -- what changed just before --> I
  W --> K[VergKeep<br/>backups and code copies]
  K -- late, failed or stale --> I
  W --> D[VergDomains<br/>certificates and mail records]
  D -- expiring or unexpected --> I
  W --> SH[VergShip<br/>deploys and signed operations]
  SH -- per node --> N
  W --> O[VergProof<br/>controls and evidence pack]
  I --> O
  W -- signed JSON --> A[Your audit system]
  AI[VergAI<br/>explains and fixes] -. watches .-> I
  AI -. audited actions .-> W
```

## Engineering highlights

- **Keys stay on the machine.** Each node makes its own WireGuard keys and never sends them to the console, so the console cannot read the traffic.
- **The data plane outlives the control plane.** If the console is down nothing changes: tunnels that are up stay up.
- **Safe to enforce.** A policy is tested as you type, runs in watch mode first, and before enforcing it checks the last day of connections against the new text and lists any it would drop. Changes are versioned with a way back.
- **Incidents carry their cause.** Each incident lists the policy change, route approval or node outage that came just before it, because the same console recorded both.
- **Alerts wait for a real change.** A monitor is down after two failed checks in a row, and a public failure is confirmed from a second location before anyone is paged.
- **Forecasts, not thresholds.** Disk warnings come from a trend fitted to the last three days, with one big copy or restore set aside so it cannot fake a trend.
- **Measured transfer plans.** VergRail, part of VergMesh, pings 20 times, finds the largest packet that passes whole, sends real traffic for ten seconds, then picks the fewest parallel streams that fill about 95 percent of the measured speed.
- **Evidence from the system itself.** Controls come from people, keys, nodes, the published policy, the audit log and monitoring, not from forms filled in by hand.

## Stack

WireGuard · nftables · OpenTofu and cloud-init · iperf3 · Single sign-on and SCIM · OpenAPI · signed JSON webhooks · SHA-256 evidence manifests

## Screens

<p>
  <img src="screenshots/phone.png" alt="CloudVerg Console on a phone" width="300">
</p>

---

<sub>The product source is private. This repository documents the product and the engineering decisions behind it. © 2026 [CloudVerg](https://cloudverg.com/) LLC. All rights reserved.</sub>
