<div align="center">
  <img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/hero.svg?v=6" alt="Aviral Srivastava" width="100%" />
</div>

<div align="center">
  <a href="https://pwnies.com/"><img src="https://img.shields.io/badge/PWNIE_AWARDS_2026-NOMINEE-f5b942?style=for-the-badge&logo=awesomelists&logoColor=f5b942&labelColor=0b0f1a" alt="Pwnie Awards 2026 Nominee" /></a>
  <a href="https://www.linkedin.com/in/aviralsrivastava23/"><img src="https://img.shields.io/badge/LINKEDIN-0b0f1a?style=for-the-badge&logo=linkedin&logoColor=00F0FF&labelColor=0b0f1a" alt="LinkedIn" /></a>
  <a href="https://medium.com/@aviral23"><img src="https://img.shields.io/badge/MEDIUM-0b0f1a?style=for-the-badge&logo=medium&logoColor=FF2D95&labelColor=0b0f1a" alt="Medium" /></a>
  <a href="https://hackernoon.com/u/aviralxroot"><img src="https://img.shields.io/badge/HACKERNOON-0b0f1a?style=for-the-badge&logo=hackernoon&logoColor=39FFB0&labelColor=0b0f1a" alt="HackerNoon" /></a>
  <a href="https://sessionize.com/aviral-srivastava/"><img src="https://img.shields.io/badge/SPEAKER-0b0f1a?style=for-the-badge&logo=sessionize&logoColor=C084FC&labelColor=0b0f1a" alt="Sessionize" /></a>
  <a href="https://app.hackthebox.com/users/212766"><img src="https://img.shields.io/badge/HACKTHEBOX-0b0f1a?style=for-the-badge&logo=hackthebox&logoColor=9FEF00&labelColor=0b0f1a" alt="HackTheBox" /></a>
  <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-33017"><img src="https://img.shields.io/badge/CISA_KEV-0b0f1a?style=for-the-badge&logo=shieldsdotio&logoColor=FF2D55&labelColor=0b0f1a" alt="CISA KEV" /></a>
</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/pwnie.svg?v=1" alt="Pwnie Awards 2026 — Nominee, Best Server-Side / Cloud Bug" width="100%" />
</div>

<div align="center">

## `◈` PWNIE AWARDS 2026 — NOMINEE

<sub><b>BEST SERVER-SIDE / CLOUD BUG</b> · for <b>CVE-2026-33017</b> · announced at <b>DEF CON 34</b>, Las Vegas</sub>

</div>

> The Pwnies are the closest thing offensive security has to an industry ballot — the bugs your peers thought were the best work of the year. **CVE-2026-33017 was nominated for Best Server-Side / Cloud Bug in 2026.** It didn't take the statue at DEF CON 34. The nomination is the part I keep.

<table>
<tr>
<td width="33%" valign="top">

#### `▸` The bug
An unauthenticated `exec()` sink reachable from Langflow's **public flow endpoint**. No credentials, no chained primitive, no exotic preconditions — one request to a documented route and you are running code on the orchestrator.

</td>
<td width="33%" valign="top">

#### `▸` Why it mattered
Langflow sits *underneath* the AI stack — it holds model credentials, vector-store keys, and tool-call permissions. Compromising the orchestrator compromises everything it orchestrates. **CVSS 9.3 CRITICAL.**

</td>
<td width="34%" valign="top">

#### `▸` What happened next
Added to the **CISA KEV** catalog. Exploited in the wild **within 20 hours** of disclosure. Covered by The Hacker News, Help Net Security, Infosecurity, Sysdig, and Qualys — quoted by name as the discoverer.

</td>
</tr>
</table>

<sub>Writeups: **[Medium](https://medium.com/@aviral23/cve-2026-33017-how-i-found-an-unauthenticated-rce-in-langflow-by-reading-the-code-they-already-dc96cdce5896)** · **[HackerNoon](https://hackernoon.com/u/aviralxroot)** · Advisory **[GHSA-vwmf-pq79-vjvx](https://github.com/langflow-ai/langflow/security/advisories/GHSA-vwmf-pq79-vjvx)** · **[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-33017)**</sub>

<img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/divider.svg?v=2" width="100%" />

<div align="center">
  <img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/terminal.svg?v=4" alt="root@aviral — whoami" width="100%" />
</div>

<img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/divider.svg?v=2" width="100%" />

<div align="center">
  <img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/threat.svg?v=8" alt="Twelve assigned CVEs" width="100%" />
</div>

### `▓` Apache HTTP Server — TLS & HTTP/2

> Two findings in **Apache HTTP Server**, both fixed in **2.4.72** on December 9, 2026. Apache rated both **Important**. The scores below are Red Hat’s.

| CVE | Target | Finding | Severity | Advisory · Fix |
|---|---|---|---|---|
| **[CVE-2026-121991](https://nvd.nist.gov/vuln/detail/CVE-2026-121991)** | **mod_ssl** | **Use-after-free** in per-directory client certificate checks. Apache could accept an unverified certificate or crash a child process after the request ended. | [`7.4 HIGH`](https://access.redhat.com/security/cve/CVE-2026-121991) <sub>CVSS 3.1</sub><br><sub>CWE-416</sub> | [Apache advisory](https://httpd.apache.org/security/vulnerabilities_24.html#CVE-2026-121991)<br><sub>fixed in [`2.4.72`](https://github.com/apache/httpd/commit/3223ae017bad2f5b205216213e72be7ae90ce378)</sub> |
| **[CVE-2026-141404](https://nvd.nist.gov/vuln/detail/CVE-2026-141404)** | **mod_http2** | **Denial of service** in HTTP/2 stream handling. A failed assertion could abort a child process and drop other clients’ connections. | [`7.5 HIGH`](https://access.redhat.com/security/cve/CVE-2026-141404) <sub>CVSS 3.1</sub><br><sub>CWE-617</sub> | [Apache advisory](https://httpd.apache.org/security/vulnerabilities_24.html#CVE-2026-141404)<br><sub>fixed in [`2.4.72`](https://github.com/apache/httpd/commit/745c92ee391d70dafc746d50426a8007e4608fe4)</sub> |

<sub>**[My Apache write-up](https://medium.com/@aviral23/i-found-two-vulnerabilities-in-apache-http-server-a-tls-certificate-bypass-and-an-http-2-crash-0e5d5984f104)** · Case pages [mod_ssl](https://www.aviralsrivastava.tech/cve/CVE-2026-121991/) · [mod_http2](https://www.aviralsrivastava.tech/cve/CVE-2026-141404/)</sub>

### `▓` The 2026 Batch — Agentic Platforms & MCP Clients

> Six CVEs across the official Python and TypeScript MCP client SDKs and two agentic workflow platforms. Both MCP findings were **co-reported**; the advisories credit eight accounts for Python and seven for TypeScript.

| CVE | Target | Finding | Severity | Advisory · Fix |
|---|---|---|---|---|
| **[CVE-2026-69258](https://nvd.nist.gov/vuln/detail/CVE-2026-69258)** | **Flowise** | Unauthenticated **property injection** — the Prediction API spreads `overrideConfig` into the flow execution context with no allow-list, so an attacker controls internals the flow assumed were server-owned | `8.8 HIGH` <sub>CVSS 4.0</sub><br><sub>CWE-639 · CWE-915</sub> | [GHSA-6vh2-wg4h-4vwj](https://github.com/FlowiseAI/Flowise/security/advisories/GHSA-6vh2-wg4h-4vwj)<br><sub>fixed in `flowise@3.1.3`</sub> |
| **[CVE-2026-73081](https://nvd.nist.gov/vuln/detail/CVE-2026-73081)** | **Activepieces** | **OS command injection** — the worker builds a Code step's on-disk path from the step *name* and hands it to a shell-invoked build command. Shell metacharacters execute during compilation, **before any sandbox exists** | `8.7 HIGH` <sub>CVSS 4.0</sub><br><sub>CWE-78</sub> | [GHSA-3pfv-m69p-5fv5](https://github.com/activepieces/activepieces/security/advisories/GHSA-3pfv-m69p-5fv5)<br><sub>fixed in `0.80.0`</sub> |
| **[CVE-2026-73083](https://nvd.nist.gov/vuln/detail/CVE-2026-73083)** | **Activepieces** | **Sandbox escape** — in `SANDBOX_CODE_ONLY` mode the engine loads the compiled module via `importFresh()` (a `require()` wrapper) *before* the V8 isolate is applied. Top-level code reaches `child_process`, `fs`, and `AP_ENCRYPTION_KEY` | `7.6 HIGH` <sub>CVSS 4.0</sub><br><sub>CWE-693</sub> | [GHSA-gr3h-c2j7-r52g](https://github.com/activepieces/activepieces/security/advisories/GHSA-gr3h-c2j7-r52g)<br><sub>fixed in `0.80.0`</sub> |
| **[CVE-2026-115563](https://github.com/modelcontextprotocol/python-sdk/security/advisories/GHSA-qx49-fqc8-xw99)** | **MCP Python SDK** | **OAuth issuer confusion** — an untrusted MCP server could redirect an HTTP OAuth client's credentials to its chosen authorization server. **Co-reported.** | `7.5 HIGH` <sub>CVSS 3.1</sub><br><sub>CWE-345 · CWE-522</sub> | [GHSA-qx49-fqc8-xw99](https://github.com/modelcontextprotocol/python-sdk/security/advisories/GHSA-qx49-fqc8-xw99)<br><sub>fixed in `mcp@1.30.0` / `2.2.0`; issuer configuration and credential migration required</sub> |
| **[CVE-2026-104850](https://github.com/advisories/GHSA-6qxp-vccf-f47h)** | **MCP TypeScript SDK** | **OAuth issuer confusion** — an untrusted MCP server could direct an HTTP client's saved refresh token and client secret to an authorization server it controlled. **Co-reported.** | `7.5 HIGH` <sub>CVSS 3.1</sub><br><sub>CWE-345 · CWE-522</sub> | [GHSA-6qxp-vccf-f47h](https://github.com/advisories/GHSA-6qxp-vccf-f47h)<br><sub>fixed in `sdk@1.31.0` / `client@2.2.0`</sub> |
| **[CVE-2026-73084](https://nvd.nist.gov/vuln/detail/CVE-2026-73084)** | **Activepieces** | **XSS in the OAuth callback** — `/api/redirect` embeds the attacker-supplied `code` parameter into an inline `<script>` unescaped. Unauthenticated script execution in the app origin against any logged-in victim | `6.1 MEDIUM` <sub>CVSS 3.1</sub><br><sub>CWE-79</sub> | [GHSA-hc39-cm5m-q8g7](https://github.com/activepieces/activepieces/security/advisories/GHSA-hc39-cm5m-q8g7)<br><sub>fixed in `0.83.0`</sub> |

<sub>MCP Python SDK [disclosure notes](https://github.com/Aviral2642/ai-infra-security/tree/main/CVE-2026-115563) cover issuer configuration and stored registrations. MCP TypeScript SDK [disclosure notes](https://github.com/Aviral2642/ai-infra-security/tree/main/CVE-2026-104850) include affected versions and the `expectedIssuer` / persisted-credential caveats. Flowise writeup: **[Flowise patched `overrideConfig`. I found the two places the patch never reached.](https://medium.com/@aviral23/cve-2026-69258-flowise-patched-overrideconfig-i-found-the-two-places-the-patch-never-reached-cb907387cbbe)**</sub>

<sub>Research writing: [Two OAuth flaws in the official MCP SDKs](https://medium.com/@aviral23/i-found-two-oauth-security-flaws-in-the-official-mcp-sdks-038e377dc992) · [Three CVEs in Activepieces](https://medium.com/@aviral23/three-cves-in-activepieces-the-sandbox-was-real-the-code-just-didnt-run-inside-it-13cc2b4cda85)</sub>

### `▓` PHP-FPM — CVE-2026-129289

> Request smuggling in PHP's FastCGI Process Manager. **Co-reported**; the advisory credits three reporters.

| CVE | Target | Finding | Severity | Advisory · Fix |
|---|---|---|---|---|
| **[CVE-2026-129289](https://github.com/php/php-src/security/advisories/GHSA-qc49-hpvq-g2w6)** | **PHP-FPM** | **Request smuggling**: when a script leaves the HTTP request body unread, FPM does not drain it, so on a kept-alive FastCGI connection the leftover bytes are parsed as a new request | `9.2 CRITICAL` <sub>CVSS 4.0</sub><br><sub>CWE-444 · CWE-670</sub> | [GHSA-qc49-hpvq-g2w6](https://github.com/php/php-src/security/advisories/GHSA-qc49-hpvq-g2w6)<br><sub>fixed in `8.2.36` / `8.3.37` / `8.4.28` / `8.5.13`</sub> |

<sub>**[My PHP-FPM write-up](https://medium.com/@aviral23/cve-2026-129289-how-i-found-a-critical-php-fpm-request-smuggling-rce-hidden-since-php-5-6-a62b4bee14b9)** · [The Hacker News](https://thehackernews.com/2026/12/to-me-my-php-admins-get-ready-for.html) · [PowerSEC](https://powersec.io/blog/cve-2026-129289-wordpress-php-fpm-update)</sub>

<table>
<tr>
<td width="42%" align="center">
  <img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/badge.svg?v=6" alt="Operator credential" width="290" />
</td>
<td width="58%" valign="middle">

#### `▸` CVE-2026-53923 — the one I like most

A **32-bit integer truncation** in vLLM's GGUF dequantization kernels. The kernel processes fewer elements than it allocated, so the tail of the output tensor is never written — it just keeps whatever was in GPU memory before.

On a multi-tenant inference server, that residue is **another user's data**.

Nothing crashes. No sanitizer fires. Every individual line of the kernel looks correct, and the types are all perfectly reasonable. It fails silently, which is exactly why it survived from `0.5.5` all the way to `0.23.1rc0`.

`CVSS 5.3` · `CWE-681` + `CWE-200` · [GHSA-5jv2-g5wq-cmr4](https://github.com/vllm-project/vllm/security/advisories/GHSA-5jv2-g5wq-cmr4)

<sub>Writeups: **[Medium](https://medium.com/@aviral23/cve-2026-53923-how-a-32-bit-integer-in-vllm-leaks-one-users-gpu-memory-into-another-s-7f726bf5bb23)** · **[HackerNoon](https://hackernoon.com/the-32-bit-integer-that-leaks-your-neighbors-gpu-memory-a-deep-dive-into-cve-2026-53923-in-vllm)**</sub>

</td>
</tr>
</table>

<img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/divider.svg?v=2" width="100%" />

<div align="center">

## `◈` RANGE TIME — HACK THE BOX

</div>

<!-- HTB:START -->
<div align="center">
  <a href="https://app.hackthebox.com/users/212766"><img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/htb.svg?v=aafc7197" alt="Hack The Box live telemetry — AviralxRoot" width="100%" /></a>
</div>

<div align="center">

<sub>`◈` <b>LIVE</b> — <a href="https://github.com/Aviral2642/Aviral2642/blob/main/.github/workflows/htb-sync.yml"><code>htb-sync.yml</code></a> re-reads the Hack The Box API every six hours and redraws this card whenever a number moves. Last change <b>2026-12-24 13:50 UTC</b>.</sub>

</div>

> **AviralxRoot** — **Hacker** on points, **Prodigy III · level 89** on XP. Global **#508**, **496** points, **54** user and **35** root flags, **215** challenges, **72** Sherlock tasks, and **6** fortresses cleared end to end. Nothing on this card is typed by hand.
<!-- HTB:END -->

<img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/divider.svg?v=2" width="100%" />

### `▓` AnythingLLM — CVE-2026-32628

SQL injection in an AI agent platform. **High severity.** [CVE record](https://www.cve.org/CVERecord?id=CVE-2026-32628) · [Research writeup](https://medium.com/@aviral23/i-found-a-sql-injection-in-an-ai-agent-ab2a02448047).

### `▓` Independent Bug Reports — Disclosed Without CVE

> Valid, reproducible findings where the vendor declined assignment (often behind a retroactive documentation shield). Published anyway.

| Target | Finding | Severity | Status |
|---|---|---|---|
| **XGBoost** `×5` | Heap OOB in tree node access · UBJSON parser memory corruption · Parallel tree double-free · Unsafe `pickle.loads()` on network data (CWE-502) · Hardcoded `0xff99` magic as Rabit tracker auth (CWE-798) | `CRITICAL` / `HIGH` | Vendor declined — "performance + resourcing". Full writeup on [Medium](https://medium.com/@aviral23/i-found-5-security-vulnerabilities-in-xgboost-heres-what-happened-189327f97fbf) |
| **Google `sentencepiece`** | Off-by-4 bounds check in `DecodePrecompiledCharsMap` → OOB read via crafted `.model` (UBSan-confirmed) | `MEDIUM` | Google VRP **#498463886** — tokenizer backbone of Gemma, T5, PaLM |
| **Google `sentencepiece`** | Unvalidated trie values used as piece-array indices → heap OOB read in release builds | `HIGH` | Google VRP **#498465599** — upstream fix [PR #1207](https://github.com/google/sentencepiece/pull/1207) |
| **vLLM** | LoRA adapter SSRF → RCE chain | `HIGH` | Closed via documentation shield. Public writeup |

<sub>Separate from the twelve assigned CVEs above.</sub>

<img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/divider.svg?v=2" width="100%" />

<div align="center">
  <img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/arsenal.svg?v=2" alt="Capability Matrix" width="100%" />
</div>

<img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/divider.svg?v=2" width="100%" />

<div align="center">

## `◈` STANDARDS BODY CONTRIBUTIONS

</div>

| Body | Contribution | Detail |
|---|---|---|
| **NIST** | OLIR Catalog Mapping — **live** | First AI-security framework mapping in the NIST Online Informative References catalog: **OWASP LLM Top 10 v2.0 → NIST CSF 2.0**, with **169 relationship entries** covering 77 of 106 CSF subcategories. Listed Point of Contact on the NIST CSRC website. |
| **MITRE** | CWE / CAPEC submissions | Weakness submissions in Phase-03 review, derived from CVE-2026-33017 (AI workflow definition injection). |

<div align="center">

## `◈` TRANSMISSIONS — INVITED TALKS

<sub>Full speaker profile → <b><a href="https://sessionize.com/aviral-srivastava/">sessionize.com/aviral-srivastava</a></b></sub>

</div>

| Year | Conference | Talk |
|:---:|---|---|
| `2026` | **BSides Las Vegas** | *Rejected-Input Programming: Exploiting Parsers That Say No Too Late* — Breaking Ground, Aug 5 |
| `2026` | **RSAC 2026** | *From Prompt to Pager: Preparing for AI-Native Incidents Now* |
| `2026` | **ISACA North America** | *Breaking the Loop: Offensive Testing of RL and Agentic AI Systems* |
| `2026` | **CactusCon 14** | *Agents Under Siege: Live Attacks from RAG to Tool Calls* |
| `2025` | **CypherCon 2025** | *Deceiving the Deceivers: Offensive Security Strategies for Adversarial AI* |
| `2025` | **BSidesSLC** | *Filling Gaps in AI Governance: How ISO/IEC 42001 Shapes AI Risk & Compliance* |
| `2025` | **BSidesTC** | *ROP Alchemy: Universal Gadgets via Type Confusion* |
| `2025` | **CactusCon 13** | *Weaponizing AI: Adversarial Attacks, Hallucinations, and the Offensive Frontier* |
| `2024` | **HOPE XV** | Invited talk — details under NDA |
| `2024` | **BSidesChicago** | *Hacking Neural Networks: The Hidden Vulnerabilities of AI Systems* |

<div align="center">

## `◈` IN THE NEWS

</div>

| Research | Selected coverage |
|---|---|
| **Apache HTTP Server** | [Valtry](https://valtry.co.uk/news/apache-mod-http2-goaway-assertion-dos-cve-2026-141404) credits me for both findings. [Cyber Security News](https://cybersecuritynews.com/apache-http-server-discloses-14-flaws/) and [SecurityOnline](https://securityonline.info/apache-2-4-72-security-update-cve-2026-137827/) cover the release. |
| **PHP-FPM** | [The Hacker News](https://thehackernews.com/2026/12/to-me-my-php-admins-get-ready-for.html) quotes my analysis. [PowerSEC](https://powersec.io/blog/cve-2026-129289-wordpress-php-fpm-update), [SecNews](https://www.secnews.gr/en/759941/php-enimerose-asfaleias-dekemvriou/) and [Rhyno](https://rhyno.io/blogs/cybersecurity-news/php-remote-code-execution-flaws-december-2026/) also name me. |
| **Langflow** | [The Hacker News](https://thehackernews.com/2026/03/critical-langflow-flaw-cve-2026-33017.html) and [Security Buzz](https://securitybuzz.com/cybersecurity-news/ai-pipeline-code-flaw-exposes-patch-cycle-times/) quote me on the disclosure. [Help Net Security](https://www.helpnetsecurity.com/2026/03/27/cve-2026-33017-cve-2026-33634-exploited/), [iThome](https://www.ithome.com.tw/news/174608) and [Trend Micro Taiwan](https://blog.trendmicro.com.tw/?p=91523) credit my research. |
| **MCP TypeScript SDK** | [The Injection](https://theinjection.dev/items/mcp-typescript-sdk-oauth-credential-leak/) credits `Aviral2642`. [IBM](https://www.ibm.com/support/pages/security-bulletin-ibm-test-accelerator-z-uses-sdk-1260tgz-which-vulnerable-cve-2026-104850) documents the impact on Test Accelerator for Z. |

<sub>[TechRound](https://techround.co.uk/cybersecurity/experts-comment-has-the-ai-race-made-the-world-less-safe/) · My commentary on AI safety &nbsp; · &nbsp; [Penn State News](https://www.psu.edu/news/information-sciences-and-technology/story/ist-cybersecurity-graduate-named-rsa-conference-security) · RSA Conference Security Scholar profile</sub>

<details>
<summary><b><code>▶</code> SIGNAL INTERCEPT — More coverage and security notices</b></summary>

- **Apache HTTP Server** · [Valtry on mod_ssl](https://valtry.co.uk/news/apache-mod-ssl-sslverifyclient-use-after-free-cve-2026-121991) · [NHS England alert](https://digital.nhs.uk/cyber-alerts/2026/cc-4917) · [Ubuntu USN-9784-1](https://ubuntu.com/security/notices/USN-9784-1) · [FreeBSD](https://vuxml.freebsd.org/freebsd/d7df3f2e-f456-11f1-8d35-618324248633.html) · [Apache announcement via Openwall](https://www.openwall.com/lists/oss-security/2026/12/09/29)
- **PHP-FPM** · [The Hacker News, November](https://thehackernews.com/2026/11/php-fixes-7-critical-flaws-including.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/php-security-updates-fix-18-flaws-including-critical-rce-bugs/) · [SecurityWeek](https://www.securityweek.com/php-patches-seven-critical-rce-vulnerabilities/) · [Aikido](https://www.aikido.dev/blog/php-security-release-19-november-2026-cve-2026-115560) · [Check Point](https://blog.checkpoint.com/security/new-php-vulnerabilities-what-organizations-need-to-know-and-how-check-point-customers-are-protected/) · [TechRitual](https://www.techritual.com/security/en/news/security-vuln-944803622/) · [NCSC Ireland](https://www.ncsc.gov.ie/pdfs/2611200238_Multiple_Critical_Vulnerabilities_PHP.pdf) · [University of Toronto](https://security.utoronto.ca/advisories/security-advisory-critical-php-security-release-session-engine-and-php-fpm-flaws/)
- **MCP TypeScript SDK** · [IBM Planning Analytics Local](https://www.ibm.com/support/pages/security-bulletin-ibm-planning-analytics-local-affected-security-vulnerabilities-5) · [IBM DevOps Solution Workbench](https://www.ibm.com/support/pages/security-bulletin-multiple-vulnerabilities-ibm-devops-solution-workbench-11) · [Red Hat](https://access.redhat.com/security/cve/cve-2026-104850)
- **Langflow** · [The Hacker News weekly recap](https://thehackernews.com/2026/03/weekly-recap-cicd-backdoor-fbi-buys.html) · [iThome’s disclosure story](https://www.ithome.com.tw/news/174606) · [Barrack AI](https://blog.barrack.ai/langflow-exec-rce-cve-2026-33017/) · [CyberFlux](https://cyberflux.pl/wczoraj-agent-ai-wszedl-przez-langflow-i-wyczyscil-skarbiec-dzis-ta-sama-platforma-dostaje-trzecia-luke-tej-samej-klasy-bo-langflow-wykonuje-cudzy-kod-nie-przez-blad-lecz-przez-projekt/) · [Shattered](https://shattered.io/de/langflow-cve-2026-33017-rce-ki-pipelines-2026/)

[More coverage by CVE](https://www.aviralsrivastava.tech/#findings)

</details>

<details>
<summary><b><code>▶</code> SIGNAL INTERCEPT — Press coverage of CVE-2026-33017</b></summary>

<br>

> Quoted by name as the discoverer across major security press. This is the bug that went on to be nominated for a Pwnie.

- **[The Hacker News](https://thehackernews.com/2026/03/critical-langflow-flaw-cve-2026-33017.html)** — *Critical Langflow Flaw CVE-2026-33017 Triggers Attacks within 20 Hours of Disclosure*
- **[Help Net Security](https://www.helpnetsecurity.com/2026/03/27/cve-2026-33017-cve-2026-33634-exploited/)** — *CISA sounds alarm on Langflow RCE after rapid exploitation*
- **[Infosecurity Magazine](https://www.infosecurity-magazine.com/)** — *Hackers Exploit Critical Langflow Bug in Just 20 Hours*
- **[Sysdig Threat Research](https://www.sysdig.com/blog/cve-2026-33017-how-attackers-compromised-langflow-ai-pipelines-in-20-hours)** — *How attackers compromised Langflow AI pipelines in 20 hours*
- **[Cloud Security Alliance](https://labs.cloudsecurityalliance.org/research/csa-research-note-langflow-cve-2026-33017-ai-platform-rce-20/)** — AI-assisted research notes
- **[Qualys ThreatProtect](https://threatprotect.qualys.com/2026/03/26/cisa-added-langflow-vulnerability-to-its-known-exploited-vulnerabilities-catalog-cve-2026-33017/)** — *CISA Added Langflow Vulnerability to KEV Catalog*
- **[Barrack AI](https://blog.barrack.ai/)** — *Langflow Got Hacked Twice Through the Same exec() Call*
- **[HackerNoon](https://hackernoon.com/u/aviralxroot)** — *CVE-2026-33017: Unauthenticated RCE in Langflow's Public Flow Endpoint Explained*
- **[InfoSec Today](https://www.infosectoday.io/)** · **[CiberSafety](https://cibersafety.com/)**

</details>

<img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/divider.svg?v=2" width="100%" />

<div align="center">

## `◈` OPERATIONS — TOOLS & PIPELINES

</div>

<table>
<tr>
<td width="50%" valign="top">

#### `▸` ZeroDayForge
Full-spectrum adversary emulation and exploit automation framework.

</td>
<td width="50%" valign="top">

#### `▸` Autonomous n-day Kernel Exploit Pipeline
Apple-silicon toolchain (radare2 · lldb · Ghidra headless) running
`RECON → AUTO-PICK → 12-POINT SAFETY GATE → PATCH ANALYSIS → ROOT CAUSE → EXPLOIT STRATEGY → COMPILE VERIFY`,
emitting Exploit-DB-format `exploit.c`.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### `▸` Multi-Agent CVE Hunting Pipeline
Agent team — *Recon · Auditor · Exploiter · Reporter* — governed by a 14-rule submission framework and a 4-gate filter (unauthenticated · default config · no doc shield · core feature).

</td>
<td width="50%" valign="top">

#### `▸` LLM-Driven Cryptographic CTF Generator
Automated cryptographic challenge generation. MS thesis, Penn State.

</td>
</tr>
</table>

<img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/divider.svg?v=2" width="100%" />

<div align="center">

## `◈` DOSSIER

</div>

<table>
<tr>
<td width="50%" valign="top">

### `▸` Experience
**Security Engineer (L4)** — Amazon Ads Security
<sub>Sunnyvale, CA · 2025 – Present</sub>

AppSec reviews · threat modeling · penetration testing · AI/ML security · agentic workflows · prompt injection · RAG hardening

**Security Internships** `×6`
<sub>Malware RE · secure DevOps · GRC</sub>

**Teaching Assistant — Red Teaming & CTFs**
<sub>The Pennsylvania State University</sub>

</td>
<td width="50%" valign="top">

### `▸` Education
**MS, Cybersecurity Analytics & Operations**
<sub>The Pennsylvania State University · GPA 4.0</sub>

<sub>Research Assistant · RSA Security Scholar</sub>
<sub>Thesis: <i>AI-Generated Cryptographic CTF Challenges</i></sub>

**BTech, Computer Science** — Amity University
<sub>Cryptography · Secure Systems · Network Security</sub>

</td>
</tr>
</table>

### `▸` Commendations

<div align="center">
  <a href="https://pwnies.com/"><img src="https://img.shields.io/badge/PWNIE_AWARDS_2026_NOMINEE-BEST_SERVER--SIDE_%2F_CLOUD_BUG-f5b942?style=for-the-badge&labelColor=0b0f1a" /></a>
  <br/>
  <img src="https://img.shields.io/badge/RSA_SECURITY_SCHOLAR-2025-FF2D95?style=for-the-badge&labelColor=0b0f1a" />
  <img src="https://img.shields.io/badge/CYBERSECURITY_INNOVATOR_OF_THE_YEAR-BSIDES_BLR-C084FC?style=for-the-badge&labelColor=0b0f1a" />
  <img src="https://img.shields.io/badge/ISSN_BEST_INTL_RESEARCH-AWARD-F5B942?style=for-the-badge&labelColor=0b0f1a" />
  <img src="https://img.shields.io/badge/YOUNG_RESEARCHER-AWARD-00F0FF?style=for-the-badge&labelColor=0b0f1a" />
  <br/>
  <br/>
  <a href="https://app.hackthebox.com/users/212766"><img src="https://www.hackthebox.com/badge/image/212766" alt="Hack The Box — AviralxRoot" height="50" /></a>
</div>

<img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/divider.svg?v=2" width="100%" />

<div align="center">
  <img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/footer.svg?v=2" alt="The future belongs to offensive AI" width="100%" />
</div>
