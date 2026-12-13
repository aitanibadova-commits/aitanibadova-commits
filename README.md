<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Hi, I'm Maga — security, backend, Python">
</p>

<p align="center">
  <a href="https://github.com/aitanibadova-commits?tab=repositories"><img src="https://img.shields.io/badge/repositories-22-00d4a0?style=flat-square&labelColor=0d1117" alt="repositories"></a>
  <img src="https://img.shields.io/badge/focus-security%20%C2%B7%20backend-38bdf8?style=flat-square&labelColor=0d1117" alt="focus">
  <img src="https://img.shields.io/badge/open%20to-freelance-3fb950?style=flat-square&labelColor=0d1117" alt="open to freelance">
  <a href="https://t.me/cyber0_0M"><img src="https://img.shields.io/badge/Telegram-@cyber0__0M-26A5E4?style=flat-square&logo=telegram&logoColor=white&labelColor=0d1117" alt="Telegram"></a>
  <a href="https://aitanibadova-commits.github.io"><img src="https://img.shields.io/badge/blog-reverse%20engineering%20notes-bc8cff?style=flat-square&labelColor=0d1117" alt="blog"></a>
  <a href="mailto:aitanibadova@gmail.com"><img src="https://img.shields.io/badge/email-aitanibadova%40gmail.com-ea4335?style=flat-square&logo=gmail&logoColor=white&labelColor=0d1117" alt="email"></a>
</p>

```yaml
name: Maga
role: Cybersecurity engineer & Python backend developer
focus:
  - detecting attacks in logs and traffic
  - reverse engineering: disassembly, emulation, binary diffing
  - static analysis of malicious documents and executables
  - detection rules (YARA, Sigma) with tests
  - secure REST APIs (auth, roles, rate limiting)
  - how databases and protocols work under the hood
  - bots and small tools that save people time
languages: [C++, Python, JavaScript, SQL, Bash]
```

## 🛡 Security

<table>
<tr>
<td width="50%" valign="top">

### [log-sentinel](https://github.com/aitanibadova-commits/log-sentinel)
Finds brute force, password spraying, compromised logins, web scanners, SQLi / XSS / path traversal / Log4Shell
in SSH and nginx logs. Streams gigabyte logs, live `watch` mode, HTML / JSON reports, CI-friendly exit codes.

`Python` `zero deps` `blue team` `26 tests`

</td>
<td width="50%" valign="top">

### [taskflow-api](https://github.com/aitanibadova-commits/taskflow-api)
Team task API built security-first: JWT access + refresh tokens with global revoke, scrypt hashing,
timing-safe login, per-project roles, 404-not-403 against enumeration, token-bucket rate limiting.

`FastAPI` `SQLAlchemy 2` `PostgreSQL` `Docker`

</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top">

### [exposure-check](https://github.com/aitanibadova-commits/exposure-check)
What your own domain and repositories reveal: SPF / DMARC / DKIM, hosts in certificate logs, TLS and
security headers, and secrets anywhere in git history (masked in the report, false positives handled).

`Python` `attack surface` `secret scanning`

</td>
<td width="50%" valign="top">

</td>
</tr>
</table>

## 🔬 Reverse engineering & malware analysis

<table>
<tr>
<td width="50%" valign="top">

### [x64dis](https://github.com/aitanibadova-commits/x64dis)
x86-64 disassembler and CFG builder from scratch: legacy, SSE, VEX/AVX2, EVEX/AVX-512 and XOP decoding,
ELF and Windows PE loaders (PLT / IAT imports, `.eh_frame` / `.pdata` discovery), jump-table recovery,
Graphviz output. **99.995% agreement with objdump on 8.6M instructions.**

`C++20` `table-driven decoder` `differential testing`

</td>
<td width="50%" valign="top">

### [x64emu](https://github.com/aitanibadova-commits/x64emu)
User-mode emulator for analyzing untrusted code without running it: shellcode, static ELF and
**Windows PE** (TEB/PEB, loader lists, fake DLLs, ~250 hooked APIs), decoded stages captured as layers.
Semantics checked against the real CPU on ~680k random executions.

`C++20` `emulation` `unpacking` `sandbox`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [cfgdiff](https://github.com/aitanibadova-commits/cfgdiff)
Structural binary diffing for patch analysis: matches functions of two builds even when stripped
(MD index, normalized hashes, call-graph propagation) and shows the instructions a fix added.
**99.85% precision on stripped Lua releases.**

`C++20` `patch diffing` `BinDiff-style`

</td>
<td width="50%" valign="top">

### [filescope](https://github.com/aitanibadova-commits/filescope)
Static analyzer for suspicious files: VBA macro extraction from OLE2/OOXML, PDF JavaScript and embedded files,
zip bombs, encoded PowerShell, PE/ELF triage. Own DEFLATE, MS-OVBA, MD5/SHA; fuzzed under ASan.

`C++20` `malware triage` `no dependencies`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [triage-lab](https://github.com/aitanibadova-commits/triage-lab)
One report for a suspicious file from all of the above: static analysis, YARA, disassembly and emulation,
with an explainable score. CLI plus a hardened FastAPI service in a read-only Docker container.

`Python` `FastAPI` `Docker` `pipeline`

</td>
<td width="50%" valign="top">

### [detection-rules](https://github.com/aitanibadova-commits/detection-rules)
17 YARA and 10 Sigma rules (ATT&CK-tagged), each tested on samples, near misses and ~1,500 benign
system files. Sigma converted to Splunk and Elasticsearch in CI.

`YARA` `Sigma` `detection engineering`

</td>
</tr>
</table>

Every tool above ships **prebuilt static binaries for Linux and Windows** on its Releases page, and every
repository runs CodeQL and Dependabot.

## ✍️ Writing

Notes on how these tools work, at [aitanibadova-commits.github.io](https://aitanibadova-commits.github.io):

- [Testing a disassembler against objdump, 8.6 million instructions at a time](https://aitanibadova-commits.github.io/posts/testing-a-disassembler-against-objdump.html)
- [Finding the patched function in two stripped binaries](https://aitanibadova-commits.github.io/posts/finding-the-patched-function-in-stripped-binaries.html)
- [Emulating Windows without Windows: TEB, PEB and fake DLLs in x64emu](https://aitanibadova-commits.github.io/posts/emulating-windows-without-windows.html)

## 🧬 Security tools in C++

<table>
<tr>
<td width="50%" valign="top">

### [pcap-sentry](https://github.com/aitanibadova-commits/pcap-sentry)
Offline IDS for packet captures. Hand-written, bounds-checked decoders (Ethernet/VLAN, IPv4/6, TCP/UDP, ARP, DNS);
detects port scans (SYN/NULL/FIN/XMAS), ARP spoofing, DNS tunneling, SYN floods, cleartext logins.

`C++20` `no libpcap` `ASan + UBSan` `libFuzzer`

</td>
<td width="50%" valign="top">

### [sigscan](https://github.com/aitanibadova-commits/sigscan)
Signature scanner with its own YARA-like rule language (hex wildcards, nocase, wide, `at`, `N of them`).
Aho–Corasick DFA, multithreaded, ~270 MB/s on 2 cores. Rules for webshells, reverse shells, miners, leaked keys.

`C++20` `Aho–Corasick` `recursive-descent parser`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [binscope](https://github.com/aitanibadova-commits/binscope)
Security triage for ELF and PE binaries: PIE / NX / RELRO / canary / FORTIFY, ASLR / DEP / CFG / GS,
section entropy, packer detection, suspicious imports, explainable risk score.

`C++20` `ELF` `PE` `checksec-like`

</td>
<td width="50%" valign="top">

### [integrity-guard](https://github.com/aitanibadova-commits/integrity-guard)
File integrity monitor (a small Tripwire / AIDE). SHA-256 and HMAC written from scratch and checked against
NIST / RFC vectors, signed baselines, parallel hashing, setuid / world-writable alerts.

`C++20` `crypto` `multithreading`

</td>
</tr>
</table>

## 📘 Guides

### [linux-hardening-handbook](https://github.com/aitanibadova-commits/linux-hardening-handbook)
A step-by-step guide to securing an Ubuntu / Debian server: SSH, nftables, sysctl, auditd, systemd sandboxing,
fail2ban, backups and incident response, with configs validated in CI and a read-only `audit.sh` that checks it all.

## ⚙️ Systems & backend

<table>
<tr>
<td width="50%" valign="top">

### [mini-redis](https://github.com/aitanibadova-commits/mini-redis)
A Redis-compatible database from scratch on asyncio: RESP protocol, 50+ commands, TTL with active expiry,
transactions, pub/sub, append-only persistence with rewrite. Works with the real `redis-cli`.

`Python` `asyncio` `networking` `38 tests`

</td>
<td width="50%" valign="top">

### [ai-academy](https://github.com/aitanibadova-commits/ai-academy)
Learning platform: 10 courses, 170+ lessons with quizzes and audio, RU/EN, accounts,
progress sync, offline mode. Deployed on Cloudflare and Netlify.

`JavaScript` `Node.js` `Cloudflare D1` `PWA`

</td>
</tr>
</table>

## 🧰 Tools, bots & web

| | Project | |
|---|---|---|
| 🤖 | [telegram-notes-bot](https://github.com/aitanibadova-commits/telegram-notes-bot) | notes and reminders that survive restarts · aiogram 3, SQLite, Docker |
| 🗂 | [python-automation-toolkit](https://github.com/aitanibadova-commits/python-automation-toolkit) | sort folders, find duplicates, bulk rename, summarize CSV |
| ₼ | [azn-converter](https://aitanibadova-commits.github.io/azn-converter/) | manat converter with live rates, offline mode, AZ / RU / EN |
| ✅ | [task-board](https://aitanibadova-commits.github.io/task-board/) | kanban board in plain JavaScript, drag and drop |

## 🛠 Stack

<p>
  <img src="https://img.shields.io/badge/C%2B%2B20-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white" alt="CMake">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/asyncio-3776AB?style=for-the-badge&logo=python&logoColor=FFD43B" alt="asyncio">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white" alt="Wireshark">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare">
</p>

## 🐍 Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aitanibadova-commits/aitanibadova-commits/output/snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/aitanibadova-commits/aitanibadova-commits/output/snake.svg">
  <img alt="contribution snake" src="https://raw.githubusercontent.com/aitanibadova-commits/aitanibadova-commits/output/snake-dark.svg">
</picture>

## 💼 Work with me

| What I do | Examples |
|---|---|
| **Suspicious file and malware triage** | Office macros, PDFs, scripts and executables analyzed statically and in emulation, with a written report |
| **Security review of backends and APIs** | Authentication, roles, rate limiting, injection risks, secrets, logging |
| **Log and traffic analysis** | Finding brute force, scans and intrusions in server logs and packet captures |
| **Detection engineering** | YARA and Sigma rules with tests, tuned to your environment |
| **Python backends, bots and automation** | FastAPI services, Telegram bots, scripts that save hours |

**Contact:** Telegram [@cyber0_0M](https://t.me/cyber0_0M) · [aitanibadova@gmail.com](mailto:aitanibadova@gmail.com)

---

<p align="center"><sub>Open to freelance and remote work.</sub></p>
