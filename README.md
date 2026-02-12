# Nexthink Investigations

Pre-built investigations for Nexthink Infinity — structured troubleshooting paths for common IT problems, ready to import and use.

> **Part of [Butler DEX Enterprise](https://github.com/ButlerDEXEnterprise)** — At Your Enterprise's Service.

---

## 📋 Available Investigations

| Investigation | Category | Description | Tier |
|---|---|---|---|
| [Slow Login Root Cause](#slow-login-root-cause) | Performance | Step-by-step investigation to identify why specific users or devices have slow logins | 🟢 Free |
| [High CPU Consumers](#high-cpu-consumers) | Performance | Identifies processes and devices consistently consuming excessive CPU | 🟢 Free |
| [Application Crash Analysis](#application-crash-analysis) | Stability | Tracks application crashes by app, version, device, and user to find patterns | 🟢 Free |
| [Network Connectivity Issues](#network-connectivity-issues) | Connectivity | Investigates Wi-Fi drops, high latency, and DNS resolution failures | 🔵 Premium |
| [Migration Readiness Assessment](#migration-readiness-assessment) | Planning | Pre-migration investigation to identify compatibility issues and risk devices | 🔵 Premium |

<!-- Add rows as you publish more investigations -->

---

## 🟢 Free Investigations

### Slow Login Root Cause

**What it investigates:** Breaks down login time into its component phases — GPO processing, profile load, network authentication, script execution — to pinpoint exactly where the delay is happening.

**Why it matters:** "My login is slow" is the most common IT complaint, and the hardest to troubleshoot without the right data. This investigation gives you a structured path from symptom to root cause.

**Use case:** Helpdesk escalation support, proactive identification of login bottlenecks, before/after validation for GPO or profile changes.

<details>
<summary>📥 Setup Instructions</summary>

1. Import the investigation definition into your Nexthink instance
2. Run against a specific user, device, or department
3. Follow the structured investigation path to identify the bottleneck
4. Document findings and recommended remediation

</details>

---

### High CPU Consumers

**What it investigates:** Identifies devices with sustained high CPU usage and drills down to the specific processes responsible. Shows trends over time to distinguish between one-time spikes and chronic issues.

**Why it matters:** High CPU kills user experience — slow apps, fan noise, battery drain. This investigation finds the culprits so you can take targeted action instead of guessing.

**Use case:** Performance complaint triage, identifying rogue processes, validating that fixes actually worked.

<details>
<summary>📥 Setup Instructions</summary>

1. Import the investigation definition
2. Set your CPU threshold (default: 80% sustained for 15+ minutes)
3. Run against target scope
4. Review process-level breakdown

</details>

---

### Application Crash Analysis

**What it investigates:** Tracks application crashes across your environment — by application name, version, device model, OS version, and user. Identifies patterns that point to root cause (bad version, incompatible driver, specific hardware).

**Why it matters:** Crashes are often treated as one-off incidents, but patterns reveal systemic issues. One bad app version pushed to 5,000 devices creates 5,000 separate problems that look unrelated without this view.

**Use case:** Application reliability tracking, version rollback decisions, vendor escalation with data.

<details>
<summary>📥 Setup Instructions</summary>

1. Import the investigation definition
2. Filter by application, time range, or device scope
3. Look for patterns in version, OS, or hardware
4. Use findings to drive remediation or vendor conversations

</details>

---

## 🔵 Premium Investigations

### Network Connectivity Issues

**What it investigates:** A comprehensive investigation covering Wi-Fi signal strength, channel congestion, DNS resolution times, DHCP lease issues, and VPN connectivity. Correlates network metrics with user experience data to separate "the network is slow" from "the app is slow."

**Why it matters:** Network issues are the hardest to diagnose because everyone blames the network first. This investigation separates real network problems from everything else — saving your network team from chasing ghosts.

**Estimated impact:** Reduces mean time to resolution for connectivity complaints by providing structured, data-driven troubleshooting.

> **This is a premium solution.** The investigation methodology is documented here, but the production implementation is available through a consulting engagement. [Contact us](https://github.com/ButlerDEXEnterprise) to discuss your environment.

---

### Migration Readiness Assessment

**What it investigates:** Pre-migration or pre-upgrade assessment that checks hardware compatibility, software dependencies, driver readiness, and user impact. Identifies high-risk devices before you start the rollout.

**Why it matters:** Migrations fail when you discover compatibility issues mid-rollout. This investigation front-loads the risk assessment so you can plan around problems instead of reacting to them.

> **This is a premium solution.** [Contact us](https://github.com/ButlerDEXEnterprise) to discuss your environment.

---

## 📁 Repository Structure

```
nexthink-investigations/
├── README.md
├── LICENSE
├── free/
│   ├── slow-login-root-cause/
│   │   ├── README.md
│   │   └── investigation-definition.json
│   ├── high-cpu-consumers/
│   │   ├── README.md
│   │   └── investigation-definition.json
│   └── application-crash-analysis/
│       ├── README.md
│       └── investigation-definition.json
└── premium/
    ├── network-connectivity-issues/
    │   └── README.md
    └── migration-readiness-assessment/
        └── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- Nexthink Infinity with investigation access
- Appropriate permissions to create and run investigations
- Understanding of your environment's baseline metrics (the dashboards in [nexthink-dashboards](https://github.com/ButlerDEXEnterprise/nexthink-dashboards) can help establish these)

### Use an Investigation
1. Review the README in the specific investigation folder
2. Import the definition into your Nexthink instance
3. Run against the relevant scope (user, device, department)
4. Follow the structured investigation path
5. Document findings and take action

---

## ⚠️ Disclaimer

These investigations are provided as-is. Always test in a non-production environment first. The author is not responsible for any unintended effects. This is not affiliated with or supported by Nexthink S.A.

---

## 📄 License

MIT License — free to use, modify, and contribute.
