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
<a href="https://www.youtube.com/@discloseio"><img src="https://img.shields.io/badge/YouTube-%40discloseio-5B3AB6" alt="disclose.io on YouTube"></a>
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
    subgraph LANG["📜 THE LANGUAGE"]
        direction TB
        HIST["history.disclose.io<br/><i>where the terms came from</i>"]:::a
        DT["dioterms<br/><i>policy language +<br/>maturity model</i>"]:::a
        DNS["dnssecuritytxt<br/><i>contacts via DNS</i>"]:::a
        SEAL["dioseal<br/><i>the mark of adoption</i>"]:::a
    end
    subgraph TOOLS["🛠️ THE TOOLS"]
        direction TB
        PM["policymaker<br/><i>generate & publish</i>"]:::b
        LU["lookup.disclose.io<br/><i>any asset → a contact</i>"]:::b
        EXT["browser extension"]:::b
        INT["dio-lookup · caido-lookup<br/>· burp-lookup · zap-lookup<br/>· nuclei-templates"]:::b
        STS["diosts<br/><i>security.txt validation</i>"]:::b
    end
    subgraph RECORD["🗄️ THE RECORD"]
        direction TB
        DIR["directory.disclose.io<br/><i>system of record</i>"]:::c
        PLAT["bug-bounty-platforms<br/><i>the platform registry</i>"]:::c
        THR["research-threats<br/><i>when it goes wrong</i>"]:::c
        STATE["state.disclose.io<br/><i>the scoreboard</i>"]:::c
    end
    LANG ~~~ TOOLS
    TOOLS ~~~ RECORD
    HIST -.->|documents| DT
    DT -->|templates power| PM
    DNS -->|record format| PM
    DT -->|adoption earns| SEAL
    PM -->|publish, then list<br/>your program| DIR
    PM -->|what you publish is<br/>what researchers find| LU
    LU -->|powers| INT
    EXT -->|deep lookup| LU
    EXT -->|polls live data| DIR
    STS -.->|validates security.txt,<br/>in the record's format| DIR
    DIR -->|powers| STATE
    PLAT -->|mapped in| STATE
    THR -->|mapped in| STATE
    DT -.->|maturity model<br/>sets the scale| STATE
    LANG <-.->|evidence flows back:<br/>the threats archive is why<br/>safe harbor exists| RECORD
    classDef a fill:#5B3AB6,stroke:#43289C,color:#fff;
    classDef b fill:#efe9fc,stroke:#5B3AB6,color:#2c2148;
    classDef c fill:#e8f6ef,stroke:#0f7a4f,color:#123f2c;
```

**Follow the loop:**

1. **The language.** [history.disclose.io](https://history.disclose.io) records where the terms came from; **[dioterms](https://github.com/disclose/dioterms)** is that language today: CC0 policy templates, safe harbor clauses, and the maturity model. **[dnssecuritytxt](https://github.com/disclose/dnssecuritytxt)** standardizes contacts in DNS, and the **[dioseal](https://github.com/disclose/dioseal)** is the visible mark of adoption.
2. **Publish it.** **[policymaker](https://policymaker.disclose.io)** turns the language into a live policy, `security.txt`, and DNS record in minutes. Publish, fly the seal, and [list your program in the directory](https://directory.disclose.io).
3. **Find it.** What organizations publish is what researchers find: **[lookup](https://lookup.disclose.io)** resolves any asset to its disclosure contact, in the browser through the **[extension](https://github.com/disclose/chrome-extension-v2)** (live from the directory) and in recon pipelines and proxies through **[dio-lookup](https://github.com/disclose/dio-lookup)**, **[caido-lookup](https://github.com/disclose/caido-lookup)**, **[burp-lookup](https://github.com/disclose/burp-lookup)**, **[zap-lookup](https://github.com/disclose/zap-lookup)**, and **[nuclei-templates](https://github.com/disclose/nuclei-templates)**. **[diosts](https://github.com/disclose/diosts)** validates `security.txt` at Internet scale.
4. **Keep score.** The **[directory](https://directory.disclose.io)** is the system of record; **[bug-bounty-platforms](https://disclose.io/platforms)** and **[research-threats](https://disclose.io/threats)** keep the platform registry and the cautionary record; [state.disclose.io](https://state.disclose.io), powered by the directory, grades the whole ecosystem against the maturity model.
5. **Close the loop.** Every entry in the threats archive is a reason the safe-harbor language exists, and the scoreboard shows the movement what to sharpen next. [disclose.io](https://disclose.io) explains the framework; [community.disclose.io](https://community.disclose.io) is where it gets decided. And when you need the whole ecosystem in one place, **[go.disclose.io](https://go.disclose.io)** puts every property, repo, and install surface on a single page.

## The ecosystem

### 📜 Standards — the language & the marks
| Project | What it is |
|---------|-----------|
| **[dioterms](https://github.com/disclose/dioterms)** | The canonical, CC0, lawyer-reviewed **policy language** — VDP, bug bounty, safe harbor, regional variants — plus the **diostatus** L0–L5 maturity model. |
| **[dioseal](https://github.com/disclose/dioseal)** | The recognizable **seal** that tells researchers a program welcomes them, and tells customers it takes security seriously. |
| **[dnssecuritytxt](https://github.com/disclose/dnssecuritytxt)** | A standard for publishing your **security contact via DNS TXT records** — discoverable before a researcher even loads your site. |
| **[history.disclose.io](https://history.disclose.io)** ([repo](https://github.com/disclose/history.disclose.io)) | The sourced **provenance of the terms**: where the language came from, traced and cited back to its earliest ancestors. |

### 🛠️ Tools — publish, find, verify
| Project | What it is |
|---------|-----------|
| **[policymaker](https://github.com/disclose/policymaker)** → [policymaker.disclose.io](https://policymaker.disclose.io) | Generate a complete VDP, safe-harbor clause, `security.txt` and DNS Security TXT in minutes — no lawyer required. |
| **[lookup.disclose.io](https://lookup.disclose.io)** | Turn any asset (domain, IP, package, repo…) into a **security-disclosure contact**. CLI & IDE plugins: [dio-lookup](https://github.com/disclose/dio-lookup) · [caido-lookup](https://github.com/disclose/caido-lookup) · [burp-lookup](https://github.com/disclose/burp-lookup) · [zap-lookup](https://github.com/disclose/zap-lookup) · [nuclei-templates](https://github.com/disclose/nuclei-templates). |
| **[diosts](https://github.com/disclose/diosts)** | A Go scraper that validates `security.txt` files at Internet scale. |
| **[chrome-extension-v2](https://github.com/disclose/chrome-extension-v2)** | See any website's disclosure posture — safe harbor, VDP, maturity — at a glance from your toolbar. |

### 🗄️ Data & the record — the open evidence base
| Project | What it is |
|---------|-----------|
| **[directory.disclose.io](https://directory.disclose.io)** ([diodb](https://github.com/disclose/diodb)) | The open **system of record** for disclosure programs and their safe-harbor status. |
| **[bug-bounty-platforms](https://github.com/disclose/bug-bounty-platforms)** → [disclose.io/platforms](https://disclose.io/platforms) | Every known bug-bounty & VDP platform, in one community-powered list. |
| **[research-threats](https://github.com/disclose/research-threats)** → [disclose.io/threats](https://disclose.io/threats) | The open archive of **legal threats against good-faith researchers** — a record, so it stops happening. |
| **[state.disclose.io](https://state.disclose.io)** ([state-of-disclosure](https://github.com/disclose/state-of-disclosure)) | The living **scoreboard**: ~27,500 organisations graded against the maturity model. |

### 🌐 The movement
| | |
|-|-|
| **[disclose.io](https://disclose.io)** ([website](https://github.com/disclose/website)) | The front door and the framework. |
| **[community.disclose.io](https://community.disclose.io)** | The forum — where the work gets debated and decided. |
| **[go.disclose.io](https://go.disclose.io)** 🆕 | **Everything we make, on one page:** every live property, public repo, install surface, and social account. |

## 🎥 Watch

Talks and explainers on safe harbor, disclosure, and the disclose.io project — subscribe on **[YouTube @discloseio](https://www.youtube.com/@discloseio)**.

<table>
<tr>
<td width="50%" align="center">
<a href="https://www.youtube.com/watch?v=HJPLUqRT_yU"><img src="https://img.youtube.com/vi/HJPLUqRT_yU/mqdefault.jpg" width="320" alt="An intro to disclose.io and hacker safety"></a><br/>
<b><a href="https://www.youtube.com/watch?v=HJPLUqRT_yU">An intro to disclose.io &amp; hacker safety</a></b><br/>
<sub>@disclose_io · #HackerCon 2021</sub>
</td>
<td width="50%" align="center">
<a href="https://www.youtube.com/watch?v=0fMrZCcshyc"><img src="https://img.youtube.com/vi/0fMrZCcshyc/mqdefault.jpg" width="320" alt="Hacking the Law: Are Bug Bounties a True Safe Harbor?"></a><br/>
<b><a href="https://www.youtube.com/watch?v=0fMrZCcshyc">Hacking the Law: Are Bug Bounties a True Safe Harbor?</a></b><br/>
<sub>Amit Elazari · BSidesSF 2018</sub>
</td>
</tr>
<tr>
<td width="50%" align="center">
<a href="https://www.youtube.com/watch?v=IwI-m0dBrUA"><img src="https://img.youtube.com/vi/IwI-m0dBrUA/mqdefault.jpg" width="320" alt="Cybertalks 2017"></a><br/>
<b><a href="https://www.youtube.com/watch?v=IwI-m0dBrUA">Safe harbor &amp; coordinated disclosure — Cybertalks</a></b><br/>
<sub>Leonard Bailey · Casey Ellis · Marten Mickos · CyberScoop 2017</sub>
</td>
<td width="50%" align="center">
<a href="https://www.youtube.com/watch?v=Ms1CPV6dnU8"><img src="https://img.youtube.com/vi/Ms1CPV6dnU8/mqdefault.jpg" width="320" alt="Hacking Policy and Policy Hacking keynote"></a><br/>
<b><a href="https://www.youtube.com/watch?v=Ms1CPV6dnU8">Hacking Policy and Policy Hacking (Keynote)</a></b><br/>
<sub>Amit Elazari · BSidesSF 2023</sub>
</td>
</tr>
</table>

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

**[disclose.io](https://disclose.io)** · **[the framework](https://disclose.io/framework/)** · **[community forum](https://community.disclose.io)** · **[@disclose_io](https://twitter.com/disclose_io)** · **[YouTube](https://www.youtube.com/@discloseio)**

<div align="center">
<sub>The infrastructure that powers vulnerability disclosure and security reporting, Internet-wide. · Vendor-neutral · Community-run · Est. 2018</sub>
</div>
