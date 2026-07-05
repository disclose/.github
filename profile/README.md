<div align="center">

<img src="https://raw.githubusercontent.com/disclose/.github/main/profile/marquee.png" alt="The disclose.io Project — making it safe to report a vulnerability" width="860">

# The disclose.io Project

### The open, vendor-neutral infrastructure that powers vulnerability disclosure and security reporting — safe, simple, and standardized for everyone.

<p>
<a href="https://disclose.io"><img src="https://img.shields.io/badge/home-disclose.io-5B3AB6" alt="disclose.io"></a>
<a href="https://community.disclose.io"><img src="https://img.shields.io/badge/community-forum-5B3AB6" alt="Community forum"></a>
<a href="https://disclose.io/framework/"><img src="https://img.shields.io/badge/read-the%20framework-5B3AB6" alt="The framework"></a>
<img src="https://img.shields.io/badge/license-CC0%20%C2%B7%20open%20source-5B3AB6" alt="CC0 / open source">
<a href="https://twitter.com/disclose_io"><img src="https://img.shields.io/badge/%40disclose__io-follow-5B3AB6" alt="Follow on X"></a>
</p>

</div>

---

> **Mission** — Make vulnerability disclosure **safe, simple, and standardized** for everyone. We're the open, vendor-neutral infrastructure that powers disclosure and security reporting.
>
> **Vision** — Every organization welcomes good-faith security research under safe harbor, and no researcher risks legal harm for helping.

Vulnerabilities are inevitable; the *response* is what matters. **disclose.io** is the open-source layer between raw standards (ISO 29147, CISA CVD) and commercial platforms — a vendor-neutral, practitioner-first community of researchers, legal experts, and program owners building the shared **language**, **tools**, and **open record** that make good-faith disclosure the default. Free for anyone, mostly public domain, forever.

## How it fits together

One movement, three connected jobs — the language you adopt, the tools that publish and find it, and the open record that keeps everyone honest.

```mermaid
flowchart LR
    S["📜 STANDARDS<br/><i>dioterms · dioseal · dnssecuritytxt</i>"]:::a
    T["🛠️ TOOLS<br/><i>policymaker · lookup · extension</i>"]:::b
    R["🗄️ THE RECORD<br/><i>directory · platforms · threats</i>"]:::c
    S -->|adopted via| T
    T -->|new programs| R
    R -->|evidence informs| S
    classDef a fill:#5B3AB6,stroke:#43289C,color:#fff;
    classDef b fill:#efe9fc,stroke:#5B3AB6,color:#2c2148;
    classDef c fill:#e8f6ef,stroke:#0f7a4f,color:#123f2c;
```

## The ecosystem

### 📜 Standards — the language & the marks
| Project | What it is |
|---------|-----------|
| **[dioterms](https://github.com/disclose/dioterms)** | The canonical, CC0, lawyer-reviewed **policy language** — VDP, bug bounty, safe harbor, regional variants — plus the **diostatus** L0–L5 maturity model. |
| **[dioseal](https://github.com/disclose/dioseal)** | The recognizable **seal** that tells researchers a program welcomes them, and tells customers it takes security seriously. |
| **[dnssecuritytxt](https://github.com/disclose/dnssecuritytxt)** | A standard for publishing your **security contact via DNS TXT records** — discoverable before a researcher even loads your site. |

### 🛠️ Tools — publish, find, verify
| Project | What it is |
|---------|-----------|
| **[policymaker](https://github.com/disclose/policymaker)** → [policymaker.disclose.io](https://policymaker.disclose.io) | Generate a complete VDP, safe-harbor clause, `security.txt` and DNS Security TXT in minutes — no lawyer required. |
| **[lookup.disclose.io](https://lookup.disclose.io)** | Turn any asset (domain, IP, package, repo…) into a **security-disclosure contact**. CLI & IDE plugins: [dio-lookup](https://github.com/disclose/dio-lookup) · [caido-lookup](https://github.com/disclose/caido-lookup) · [burp-lookup](https://github.com/disclose/burp-lookup). |
| **[diosts](https://github.com/disclose/diosts)** | A Go scraper that validates `security.txt` files at Internet scale. |
| **[chrome-extension-v2](https://github.com/disclose/chrome-extension-v2)** | See any website's disclosure posture — safe harbor, VDP, maturity — at a glance from your toolbar. |

### 🗄️ Data & the record — the open evidence base
| Project | What it is |
|---------|-----------|
| **[directory.disclose.io](https://directory.disclose.io)** | The open **system of record** for disclosure programs and their safe-harbor status. |
| **[bug-bounty-platforms](https://github.com/disclose/bug-bounty-platforms)** | Every known bug-bounty & VDP platform, in one community-powered list. |
| **[research-threats](https://github.com/disclose/research-threats)** → [threats.disclose.io](https://threats.disclose.io) | The open archive of **legal threats against good-faith researchers** — a record, so it stops happening. |
| **[state-of-disclosure](https://github.com/disclose/state-of-disclosure)** | A living one-page snapshot of the whole ecosystem. |

### 🌐 The movement
| | |
|-|-|
| **[disclose.io](https://disclose.io)** ([website](https://github.com/disclose/website)) | The front door and the framework. |
| **[community.disclose.io](https://community.disclose.io)** | The forum — where the work gets debated and decided. |

## 🙌 Contribute — there's a way in for everyone

**This is a community project, and it only works because people show up.** You don't need to be a lawyer or a hacker to help:

- 🐛 **Saw a company threaten a researcher?** Add it to **[research-threats](https://github.com/disclose/research-threats/issues/new/choose)**.
- 🏴 **Know a bug-bounty platform we're missing?** Add it to **[bug-bounty-platforms](https://github.com/disclose/bug-bounty-platforms/edit/main/README.md)**.
- ⚖️ **Lawyer or policy person?** Sharpen the **[terms](https://github.com/disclose/dioterms)** or contribute a regional variant for your jurisdiction.
- 🌍 **Speak another language?** **Translate** the terms — the whole world reports vulnerabilities.
- 💻 **Developer?** Pick up an issue on **[policymaker](https://github.com/disclose/policymaker/issues)**, the **[lookup integrations](https://github.com/disclose/dio-lookup)**, or the **[extension](https://github.com/disclose/chrome-extension-v2/issues)**.
- 🏢 **Run a program?** Adopt the **[terms](https://github.com/disclose/dioterms)** and the **[seal](https://github.com/disclose/dioseal)**, then **[list it in the directory](https://directory.disclose.io)**.
- 💬 **Just want to talk it through?** Join **[community.disclose.io](https://community.disclose.io)**.

Every repository is **open source and mostly [CC0](https://creativecommons.org/publicdomain/zero/1.0/)** — public domain. Fork it, adopt it, adapt it, ship it. Each repo's `CONTRIBUTING` and issue templates show the specifics, and new contributors are always welcome — look for **`good first issue`**.

## Get involved

**[disclose.io](https://disclose.io)** · **[the framework](https://disclose.io/framework/)** · **[community forum](https://community.disclose.io)** · **[@disclose_io](https://twitter.com/disclose_io)**

<div align="center">
<sub>The infrastructure that powers vulnerability disclosure and security reporting, Internet-wide. · Vendor-neutral · Community-run · Est. 2018</sub>
</div>
