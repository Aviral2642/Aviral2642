<div align="center">
  <img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/hero.svg?v=8" alt="Aviral Srivastava" width="100%" />
</div>

<div align="center">
  <a href="https://news.risky.biz/risky-bulletin-pwnie-awards-2026-winners/"><img src="https://img.shields.io/badge/PWNIE_AWARDS_2026-NOMINEE-f5b942?style=for-the-badge&logo=awesomelists&logoColor=f5b942&labelColor=0b0f1a" alt="Pwnie Awards 2026 Nominee" /></a>
  <a href="https://www.linkedin.com/in/aviralsrivastava23/"><img src="https://img.shields.io/badge/LINKEDIN-0b0f1a?style=for-the-badge&logo=linkedin&logoColor=00F0FF&labelColor=0b0f1a" alt="LinkedIn" /></a>
  <a href="https://medium.com/@aviral23"><img src="https://img.shields.io/badge/MEDIUM-0b0f1a?style=for-the-badge&logo=medium&logoColor=FF2D95&labelColor=0b0f1a" alt="Medium" /></a>
  <a href="https://hackernoon.com/u/aviralxroot"><img src="https://img.shields.io/badge/HACKERNOON-0b0f1a?style=for-the-badge&logo=hackernoon&logoColor=39FFB0&labelColor=0b0f1a" alt="HackerNoon" /></a>
  <a href="https://sessionize.com/aviral-srivastava/"><img src="https://img.shields.io/badge/SPEAKER-0b0f1a?style=for-the-badge&logo=sessionize&logoColor=C084FC&labelColor=0b0f1a" alt="Sessionize" /></a>
  <a href="https://app.hackthebox.com/users/212766"><img src="https://img.shields.io/badge/HACKTHEBOX-0b0f1a?style=for-the-badge&logo=hackthebox&logoColor=9FEF00&labelColor=0b0f1a" alt="HackTheBox" /></a>
  <a href="https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-33017"><img src="https://img.shields.io/badge/CISA_KEV-0b0f1a?style=for-the-badge&logo=shieldsdotio&logoColor=FF2D55&labelColor=0b0f1a" alt="CISA KEV" /></a>
</div>

<div align="center">
  <b><a href="https://www.aviralsrivastava.tech/">Portfolio</a> &nbsp; · &nbsp; <a href="https://www.aviralsrivastava.tech/resume.pdf">Résumé (PDF)</a> &nbsp; · &nbsp; <a href="https://scholar.google.com/citations?user=bwwumvAAAAAJ&amp;hl=en">Research papers</a></b>
</div>

## Product security at Amazon. Independent vulnerability research.

At **Amazon Ads**, I review the security of services, cloud infrastructure and AI agents before launch. Outside work, I read the code behind the systems other engineers trust to enforce identity, isolate customers and keep data private.

My independent research has led to **15 published CVEs**, including **four Critical findings** in Langflow, authentik, OAuth2 Proxy and PHP-FPM. The latest is [CVE-2026-162896](https://www.cve.org/CVERecord?id=CVE-2026-162896), a 9.3 authentication bypass in OAuth2 Proxy.

<div align="center">
  <img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/pwnie.svg?v=1" alt="Pwnie Awards 2026 — Nominee, Best Server-Side / Cloud Bug" width="100%" />
</div>

<div align="center">

## `◈` LANGFLOW · 2026 PWNIE AWARDS NOMINEE

[Best Server-Side / Cloud Bug](https://news.risky.biz/risky-bulletin-pwnie-awards-2026-winners/) · **[CVE-2026-33017](https://www.aviralsrivastava.tech/cve/CVE-2026-33017/)** · **9.3 Critical**

</div>

I went back to a part of Langflow that had already been patched and found a second flaw. It allowed someone without an account to run code on the server behind an AI workflow. [The Hacker News](https://thehackernews.com/2026/03/critical-langflow-flaw-cve-2026-33017.html) interviewed me about the discovery.

| After disclosure | Independent record |
|---|---|
| **20 hours** | [Sysdig](https://www.sysdig.com/blog/cve-2026-33017-how-attackers-compromised-langflow-ai-pipelines-in-20-hours) observed the first exploitation attempts within 20 hours of the public advisory. [CISA](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-33017) added the CVE to its Known Exploited Vulnerabilities catalog. |
| **Year-end rankings** | [S4E](https://s4e.io/blog/top-10-ai-vulnerabilities-2026) placed Langflow second among its ten AI vulnerabilities of the year. [Detectify](https://detectify.com/vulnerability-intel-report-2026) ranked Langflow fourth in its 2026 Vulnerability Intelligence Report, based on exploitation probability, media coverage and threat actor activity. |
| **AI agent activity** | [Palo Alto Networks Unit 42](https://unit42.paloaltonetworks.com/autonomous-ai-cyber-attack-campaign/) observed an AI agent attempt to exploit the flaw. The attempt failed. |
| **Protection and training** | [Check Point](https://research.checkpoint.com/2026/23rd-march-threat-intelligence-report/) added intrusion prevention coverage. [INE](https://ine.com/blog/they-patched-the-door-but-left-the-window-open-inside-langflows-cve-2026-33017) built a hands-on lab around the finding. |

<sub>[Patch review](https://www.aviralsrivastava.tech/cve/CVE-2026-33017/#cv-lab) · **[Medium](https://medium.com/@aviral23/cve-2026-33017-how-i-found-an-unauthenticated-rce-in-langflow-by-reading-the-code-they-already-dc96cdce5896)** · **[HackerNoon](https://hackernoon.com/u/aviralxroot)** · Advisory **[GHSA-vwmf-pq79-vjvx](https://github.com/langflow-ai/langflow/security/advisories/GHSA-vwmf-pq79-vjvx)** · **[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-33017)**</sub>

### Identity infrastructure

**OAuth2 Proxy · [CVE-2026-162896](https://www.cve.org/CVERecord?id=CVE-2026-162896) · 9.3 Critical (CVSS 4.0)**

I co-reported a flaw that could let a signed-out visitor reach a protected route. VulnCheck credits me as one of six finders. OAuth2 Proxy released the fix in 7.15.5 on October 1. The CVE was published on December 31. [Finder credit and scores](https://www.cve.org/CVERecord?id=CVE-2026-162896) · [Upstream advisory](https://github.com/oauth2-proxy/oauth2-proxy/security/advisories/GHSA-63jm-59jj-478j) · [Portfolio case](https://www.aviralsrivastava.tech/cve/CVE-2026-162896/)

[Kyberkit](https://kyberkit.com/en/articles/oauth2-proxy-cve-2026-162896-skip-auth-bypass) covered the 91-day gap between the fix and CVE publication. [Degreed](https://degreed.zendesk.com/hc/en-us/articles/32960251661084-Degreed-Not-Impacted-by-OAuth2-Proxy-Vulnerability-CVE-2026-162896) told customers it had reviewed its production environment and was unaffected.

**authentik · [CVE-2026-160086](https://www.cve.org/CVERecord?id=CVE-2026-160086) · 9.3 Critical**

I was reviewing an earlier fix when I independently found another login bypass in nginx forward auth. Affected applications could accept reads and writes from a visitor who had never signed in. [VulnCheck](https://www.vulncheck.com/advisories/authentik-before-2026.5.9-and-2026.8.7-authentication-bypass-via-nginx-forward-auth-path-normalization) lists me among the finders.

[My write-up](https://medium.com/@aviral23/cve-2026-160086-authentik-patched-an-authentication-bypass-i-found-another-way-in-35fb57eb2eee) · [Vendor advisory](https://github.com/goauthentik/authentik/security/advisories/GHSA-55mc-jpww-xm3p) · [CVSS 4.0 and 3.1](https://nvd.nist.gov/vuln/detail/CVE-2026-160086)

### Two flaws hidden for a decade

**Samba · [CVE-2026-135115](https://www.samba.org/samba/security/CVE-2026-135115.html) · 8.8 High**

I found an **11-year-old flaw** in Samba. On an Active Directory domain controller, an ordinary local user could gain control of the entire domain. [Samba](https://www.samba.org/samba/security/CVE-2026-135115.html) names me as the original reporter. [Red Hat](https://www.cve.org/CVERecord?id=CVE-2026-135115) and [Canonical](https://ubuntu.com/security/notices/USN-9885-1) credit me by name.

TrueNAS included the Samba fix in 25.10.10 for Community and Enterprise systems running SMB. [TrueNAS impact statement](https://security.truenas.com/scale/impact-statements/samba-2026-12-17-security-release/)

[How I found it](https://medium.com/@aviral23/cve-2026-135115-how-i-found-an-11-year-old-samba-vulnerability-that-turns-a-local-user-into-a-ab73efce0b20) · [Patch review](https://www.aviralsrivastava.tech/cve/CVE-2026-135115/#cv-lab) · [California cybersecurity advisory](https://www.caloes.ca.gov/wp-content/uploads/CSIC_Cyber_Advisory_Samba-Patches-Unauthenticated-Memory-Disclosure-in-svcctl-Service.pdf) · [Ghana’s GARNET CSIRT](https://csirt.garnet.edu.gh/advisories/2026-021-samba-unauthenticated-password-hash-disclosure/)

**PHP-FPM · [CVE-2026-129289](https://github.com/php/php-src/security/advisories/GHSA-qc49-hpvq-g2w6) · 9.2 Critical**

I co-reported a **10-year-old flaw** in how PHP-FPM handled consecutive requests on a persistent connection. It could lead to remote code execution. [The Hacker News](https://thehackernews.com/2026/12/to-me-my-php-admins-get-ready-for.html) quoted my account of the discovery. PHP shipped the fix in `8.2.36`, `8.3.37`, `8.4.28` and `8.5.13`.

Cloudflare shipped a managed WAF rule in log mode. Wordfence confirmed code execution in an isolated WordPress lab, and Steve Gibson discussed the CVE on *Security Now!* episode 1106. [Cloudflare](https://blog.cloudflare.com/phpaftershell-waf-protection/) · [Wordfence](https://www.wordfence.com/blog/2026/11/cve-2026-129289-wordpress-php-vulnerabilities/) · [Episode notes](https://www.grc.com/sn/sn-1106-notes.pdf)

<sub>**[My PHP-FPM write-up](https://medium.com/@aviral23/cve-2026-129289-how-i-found-a-critical-php-fpm-request-smuggling-rce-hidden-since-php-5-6-a62b4bee14b9)** · [Patch review](https://www.aviralsrivastava.tech/cve/CVE-2026-129289/#cv-lab) · [PowerSEC](https://powersec.io/blog/cve-2026-129289-wordpress-php-fpm-update)</sub>

<img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/divider.svg?v=2" width="100%" />

<div align="center">
  <img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/terminal.svg?v=7" alt="root@aviral — whoami" width="100%" />
</div>

<img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/divider.svg?v=2" width="100%" />

<div align="center">
  <img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/threat.svg?v=11" alt="15 published CVEs, including four Critical" width="100%" />
</div>

<details>
<summary>All 15 published findings by CVSS score</summary>

| CVSS | Product | Finding |
|---:|---|---|
| 9.3 Critical | OAuth2 Proxy | [CVE-2026-162896](https://www.aviralsrivastava.tech/cve/CVE-2026-162896/) · Authentication bypass in path-based access rules |
| 9.3 Critical | authentik | [CVE-2026-160086](https://www.aviralsrivastava.tech/cve/CVE-2026-160086/) · Login bypass in nginx forward auth |
| 9.3 Critical | Langflow | [CVE-2026-33017](https://www.aviralsrivastava.tech/cve/CVE-2026-33017/) · Unauthenticated remote code execution |
| 9.2 Critical | PHP-FPM | [CVE-2026-129289](https://www.aviralsrivastava.tech/cve/CVE-2026-129289/) · PHP-FPM request smuggling through an unread request body |
| 8.8 High | Samba | [CVE-2026-135115](https://www.aviralsrivastava.tech/cve/CVE-2026-135115/) · Local privilege escalation in Samba RPC |
| 8.8 High | Flowise | [CVE-2026-69258](https://www.aviralsrivastava.tech/cve/CVE-2026-69258/) · Property injection into the flow execution context |
| 8.7 High | Activepieces | [CVE-2026-73081](https://www.aviralsrivastava.tech/cve/CVE-2026-73081/) · Command injection before the sandbox exists |
| 7.7 High | AnythingLLM | [CVE-2026-32628](https://www.aviralsrivastava.tech/cve/CVE-2026-32628/) · SQL injection through an agent tool call |
| 7.6 High | Activepieces | [CVE-2026-73083](https://www.aviralsrivastava.tech/cve/CVE-2026-73083/) · V8 isolate bypass through module loading |
| 7.5 High | Apache HTTP Server | [CVE-2026-141404](https://www.aviralsrivastava.tech/cve/CVE-2026-141404/) · Denial of service in mod_http2 stream handling |
| 7.5 High | MCP TypeScript SDK | [CVE-2026-104850](https://www.aviralsrivastava.tech/cve/CVE-2026-104850/) · Stored OAuth credentials followed the server’s directions |
| 7.5 High | MCP Python SDK | [CVE-2026-115563](https://www.aviralsrivastava.tech/cve/CVE-2026-115563/) · OAuth credentials sent to the wrong issuer |
| 7.4 High | Apache HTTP Server | [CVE-2026-121991](https://www.aviralsrivastava.tech/cve/CVE-2026-121991/) · Use-after-free in mod_ssl client certificate checks |
| 6.1 Medium | Activepieces | [CVE-2026-73084](https://www.aviralsrivastava.tech/cve/CVE-2026-73084/) · Reflected XSS in the OAuth redirect endpoint |
| 5.3 Medium | vLLM | [CVE-2026-53923](https://www.aviralsrivastava.tech/cve/CVE-2026-53923/) · Cross-tenant GPU memory disclosure |

</details>

### `▓` Apache HTTP Server · TLS & HTTP/2

> I reported the HTTP/2 issue and co-reported the TLS issue in **Apache HTTP Server**. Both were fixed in **2.4.72** on December 9, 2026. Apache rated both **Important**. The scores below are Red Hat’s.

| CVE | Target | Finding | Severity | Advisory · Fix |
|---|---|---|---|---|
| **[CVE-2026-121991](https://nvd.nist.gov/vuln/detail/CVE-2026-121991)** | **mod_ssl** | **Use-after-free** in per-directory client certificate checks. Apache could accept an unverified certificate or crash a child process after the request ended. | [`7.4 HIGH`](https://access.redhat.com/security/cve/CVE-2026-121991) <sub>CVSS 3.1</sub><br><sub>CWE-416</sub> | [Apache advisory](https://httpd.apache.org/security/vulnerabilities_24.html#CVE-2026-121991)<br><sub>fixed in [`2.4.72`](https://github.com/apache/httpd/commit/3223ae017bad2f5b205216213e72be7ae90ce378)</sub> |
| **[CVE-2026-141404](https://nvd.nist.gov/vuln/detail/CVE-2026-141404)** | **mod_http2** | **Denial of service** in HTTP/2 stream handling. A failed assertion could abort a child process and drop other clients’ connections. | [`7.5 HIGH`](https://access.redhat.com/security/cve/CVE-2026-141404) <sub>CVSS 3.1</sub><br><sub>CWE-617</sub> | [Apache advisory](https://httpd.apache.org/security/vulnerabilities_24.html#CVE-2026-141404)<br><sub>fixed in [`2.4.72`](https://github.com/apache/httpd/commit/745c92ee391d70dafc746d50426a8007e4608fe4)</sub> |

<sub>**[My Apache write-up](https://medium.com/@aviral23/i-found-two-vulnerabilities-in-apache-http-server-a-tls-certificate-bypass-and-an-http-2-crash-0e5d5984f104)** · Case pages [mod_ssl](https://www.aviralsrivastava.tech/cve/CVE-2026-121991/) · [mod_http2](https://www.aviralsrivastava.tech/cve/CVE-2026-141404/)</sub>

### `▓` The 2026 Batch — Agentic Platforms & MCP Clients

> Six CVEs across the official Python and TypeScript MCP client SDKs and two agentic workflow platforms. I co-reported both MCP issues alongside seven other accounts for Python and six for TypeScript.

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

<table>
<tr>
<td width="42%" align="center">
  <img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/badge.svg?v=8" alt="Operator credential" width="290" />
</td>
<td width="58%" valign="middle">

#### `▸` vLLM · CVE-2026-53923

A **32-bit integer truncation** in vLLM's GGUF dequantization kernels. The kernel processes fewer elements than it allocated, so the tail of the output tensor is never written — it just keeps whatever was in GPU memory before.

On a multi-tenant inference server, that residue is **another user's data**.

Nothing crashes. No sanitizer fires. Every individual line of the kernel looks correct, and the types are all perfectly reasonable. It fails silently, which is exactly why it survived from `0.5.5` all the way to `0.23.1rc0`.

`CVSS 5.3` · `CWE-681` + `CWE-200` · [GHSA-5jv2-g5wq-cmr4](https://github.com/vllm-project/vllm/security/advisories/GHSA-5jv2-g5wq-cmr4)

<sub>[Patch review](https://www.aviralsrivastava.tech/cve/CVE-2026-33017/#cv-lab) · **[Medium](https://medium.com/@aviral23/cve-2026-53923-how-a-32-bit-integer-in-vllm-leaks-one-users-gpu-memory-into-another-s-7f726bf5bb23)** · **[HackerNoon](https://hackernoon.com/the-32-bit-integer-that-leaks-your-neighbors-gpu-memory-a-deep-dive-into-cve-2026-53923-in-vllm)**</sub>

</td>
</tr>
</table>

<img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/divider.svg?v=2" width="100%" />

<div align="center">

## `◈` RANGE TIME — HACK THE BOX

Personal best · **#34 worldwide** · **#10 in the United States**

</div>

<!-- HTB:START -->
<div align="center">
  <a href="https://app.hackthebox.com/users/212766"><img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/htb.svg?v=6358e177" alt="Hack The Box live telemetry — AviralxRoot" width="100%" /></a>
</div>

<div align="center">

<sub>`◈` <b>LIVE</b> — <a href="https://github.com/Aviral2642/Aviral2642/blob/main/.github/workflows/htb-sync.yml"><code>htb-sync.yml</code></a> re-reads the Hack The Box API every six hours and redraws this card whenever a number moves. Last change <b>2027-01-02 06:08 UTC</b>.</sub>

</div>

> **AviralxRoot** — **Hacker** on points, **Prodigy III · level 89** on XP. Global **#533**, **496** points, **54** user and **35** root flags, **215** challenges, **72** Sherlock tasks, and **6** fortresses cleared end to end. Nothing on this card is typed by hand.
<!-- HTB:END -->

<img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/divider.svg?v=2" width="100%" />

### `▓` AnythingLLM — CVE-2026-32628

SQL injection in an AI agent platform. [**7.7 High**](https://github.com/Mintplex-Labs/anything-llm/security/advisories/GHSA-jwjx-mw2p-5wc7) · [CVE record](https://www.cve.org/CVERecord?id=CVE-2026-32628) · [Research writeup](https://medium.com/@aviral23/i-found-a-sql-injection-in-an-ai-agent-ab2a02448047).

### `▓` Additional public disclosures

| Target | Finding | Severity | Status |
|---|---|---|---|
| **XGBoost** `×5` | Native model loading, Python serialization and distributed training | Unrated by project | [My original report summary](https://medium.com/@aviral23/i-found-5-security-vulnerabilities-in-xgboost-heres-what-happened-189327f97fbf) · [Maintainer discussion](https://github.com/dmlc/xgboost/issues/12102) |
| **Google `sentencepiece`** | Off-by-4 bounds check in `DecodePrecompiledCharsMap` → OOB read via crafted `.model` (UBSan-confirmed) | `MEDIUM` | Google VRP **#498463886** — tokenizer backbone of Gemma, T5, PaLM |
| **Google `sentencepiece`** | Unvalidated trie values used as piece-array indices → heap OOB read in release builds | `HIGH` | Google VRP **#498465599** — upstream fix [PR #1207](https://github.com/google/sentencepiece/pull/1207) |
| **vLLM** | LoRA adapter SSRF → RCE chain | `HIGH` | Closed via documentation shield. Public writeup |

<img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/divider.svg?v=2" width="100%" />

<div align="center">
  <img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/arsenal.svg?v=2" alt="Capability Matrix" width="100%" />
</div>

<img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/divider.svg?v=2" width="100%" />

<div align="center">

## `◈` CODE, STANDARDS & RESEARCH

</div>

| Project | My contribution |
|---|---|
| [Google SentencePiece](https://github.com/google/sentencepiece/pull/1207) | Google merged my C++ patch for explicit key lengths and bounds checks in token accessors. |
| [XGBoost](https://xgboost.readthedocs.io/en/latest/security.html) | My five reports helped prompt the project’s **first dedicated security disclosure page**. The [same pull request](https://github.com/dmlc/xgboost/pull/12113) hardened the C++ model loader with a [tree ID check](https://github.com/dmlc/xgboost/blob/v3.3.0/src/gbm/gbtree_model.cc#L100) matching my third report. It shipped in [XGBoost 3.3.0](https://xgboost.readthedocs.io/en/stable/changes/v3.3.0.html). |
| [Kamailio](https://github.com/kamailio/kamailio-credits/pull/31) | The SIP server project added me to its contributor credits for security review of its source code. |
| [NIST OLIR](https://csrc.nist.gov/projects/olir/informative-reference-catalog/details?referenceId=198) | NIST accepted my mapping of the **OWASP Top 10 for LLM Applications v2.0** to **NIST CSF 2.0** for its OLIR catalog. The final entry contains **169 relationships** covering **77 of 106** subcategories. |
| **MITRE** | I submitted CWE and CAPEC proposals based on the Langflow finding. They are under review. |

[Penn State](https://www.psu.edu/news/information-sciences-and-technology/story/ist-cybersecurity-graduate-named-rsa-conference-security) reported **more than 20 peer-reviewed publications** in its 2025 profile of my work.

**Selected papers, workshops and preprints** · [Google Scholar](https://scholar.google.com/citations?user=bwwumvAAAAAJ&hl=en)

- [The Fundamental Limits of LLM Unlearning](https://iclr.cc/virtual/2025/33328) · Sole author, BuildingTrust workshop at ICLR 2025.
- [Attention Is Where You Attack](https://arxiv.org/abs/2605.00236) · 2026 preprint with Sourav Panda on the role of attention heads in model safety.
- [R₀ for Agentic Tool-Networks](https://fast-workshop.github.io/aaai2026/) · Contributed talk, FAST workshop at AAAI 2026. We modeled how failures propagate between AI tools.

<div align="center">

## `◈` CONFERENCE TALKS

<sub>Full speaker profile → <b><a href="https://sessionize.com/aviral-srivastava/">sessionize.com/aviral-srivastava</a></b></sub>

</div>

| Year | Conference | Talk |
|:---:|---|---|
| `2026` | **BSides Las Vegas** | *Rejected-Input Programming: Exploiting Parsers That Say No Too Late* — Breaking Ground, Aug 5 |
| `2026` | **RSAC 2026** | [From Prompt to Pager: Preparing for AI-Native Incidents Now](https://www.rsaconference.com/library/presentation/usa/2026/from-prompt-to-pager-preparing-for-ai-native-incidents-now) · [March 25 program](https://aws.amazon.com/events/rsac-2026/) |
| `2026` | **ISACA North America** | *Breaking the Loop: Offensive Testing of RL and Agentic AI Systems* |
| `2026` | **CactusCon 14** | [Agents Under Siege](https://www.youtube.com/watch?v=pWSD9qMxxpU) · 43:29 · [Incident response evidence](https://www.youtube.com/watch?v=pWSD9qMxxpU&t=2389s) |
| `2025` | **CypherCon 2025** | *Deceiving the Deceivers: Offensive Security Strategies for Adversarial AI* |
| `2025` | **BSidesSLC** | *Filling Gaps in AI Governance: How ISO/IEC 42001 Shapes AI Risk & Compliance* |
| `2025` | **BSidesTC** | *ROP Alchemy: Universal Gadgets via Type Confusion* |
| `2025` | **CactusCon 13** | *Weaponizing AI: Adversarial Attacks, Hallucinations, and the Offensive Frontier* |
| `2024` | **HOPE XV** | Invited talk — details under NDA |
| `2024` | **BSidesChicago** | *Hacking Neural Networks: The Hidden Vulnerabilities of AI Systems* |

<div align="center">

## `◈` PRESS & RESEARCH CREDIT

</div>

| Research | Named credits and interviews |
|---|---|
| **OAuth2 Proxy** | [VulnCheck](https://www.vulncheck.com/advisories/oauth2-proxy-7.5.1-before-7.15.5-authentication-bypass-via-skip-auth-path-matching) and [Lutra Security](https://fieldguide.lutrasecurity.com/CVE-2026-162896/) list my finder credit. [Kyberkit](https://kyberkit.com/en/articles/oauth2-proxy-cve-2026-162896-skip-auth-bypass) examined the 91-day gap between the fix and CVE publication. |
| **Samba** | [Samba](https://www.samba.org/samba/security/CVE-2026-135115.html) writes “Originally reported by Aviral Srivastava.” [Red Hat](https://www.cve.org/CVERecord?id=CVE-2026-135115) and [Ubuntu](https://ubuntu.com/security/notices/USN-9885-1) also name me. |
| **authentik** | [VulnCheck](https://www.vulncheck.com/advisories/authentik-before-2026.5.9-and-2026.8.7-authentication-bypass-via-nginx-forward-auth-path-normalization) and the [maintainers](https://github.com/goauthentik/authentik/security/advisories/GHSA-55mc-jpww-xm3p) credit my GitHub handle, `Aviral2642`. |
| **vLLM and MCP Python SDK** | Snyk credits me for the [vLLM discovery](https://security.snyk.io/vuln/SNYK-PYTHON-VLLM-17372775) and as a co-reporter on the [MCP Python SDK](https://security.snyk.io/vuln/SNYK-PYTHON-MCP-22733193). |
| **Apache HTTP Server** | [Valtry](https://valtry.co.uk/news/apache-mod-http2-goaway-assertion-dos-cve-2026-141404) credits me for both findings. [Cyber Security News](https://cybersecuritynews.com/apache-http-server-discloses-14-flaws/) and [SecurityOnline](https://securityonline.info/apache-2-4-72-security-update-cve-2026-137827/) cover the release. |
| **PHP-FPM** | [The Hacker News](https://thehackernews.com/2026/12/to-me-my-php-admins-get-ready-for.html) quotes my analysis. [PowerSEC](https://powersec.io/blog/cve-2026-129289-wordpress-php-fpm-update), [SecNews](https://www.secnews.gr/en/759941/php-enimerose-asfaleias-dekemvriou/) and [Rhyno](https://rhyno.io/blogs/cybersecurity-news/php-remote-code-execution-flaws-december-2026/) also name me. |
| **Langflow** | [The Hacker News](https://thehackernews.com/2026/03/critical-langflow-flaw-cve-2026-33017.html) and [Security Buzz](https://securitybuzz.com/cybersecurity-news/ai-pipeline-code-flaw-exposes-patch-cycle-times/) quote me on the disclosure. [Help Net Security](https://www.helpnetsecurity.com/2026/03/27/cve-2026-33017-cve-2026-33634-exploited/), [Security Boulevard](https://securityboulevard.com/2026/04/langchain-langflow-litellm-when-ais-foundation-code-becomes-the-attack-surface/), [iThome](https://www.ithome.com.tw/news/174606) and the [Cloud Security Alliance](https://labs.cloudsecurityalliance.org/wp-content/uploads/2026/03/CSA_research_note_langflow_cve_2026_33017_20260329-csa-styled.pdf) credit my research. |
| **MCP TypeScript SDK** | [The Injection](https://theinjection.dev/items/mcp-typescript-sdk-oauth-credential-leak/) credits `Aviral2642`. [IBM](https://www.ibm.com/support/pages/security-bulletin-ibm-test-accelerator-z-uses-sdk-1260tgz-which-vulnerable-cve-2026-104850) documents the impact on Test Accelerator for Z. |

<sub>[TechRound](https://techround.co.uk/cybersecurity/experts-comment-has-the-ai-race-made-the-world-less-safe/) · My commentary on AI safety &nbsp; · &nbsp; [Penn State News](https://www.psu.edu/news/information-sciences-and-technology/story/ist-cybersecurity-graduate-named-rsa-conference-security) · RSA Conference Security Scholar profile</sub>

<details>
<summary><b><code>▶</code> SIGNAL INTERCEPT — More coverage and security notices</b></summary>

- **OAuth2 Proxy** · [Valitron AB](https://www.valitron.se/lang/en/news/2026-12-31-oauth2-proxy-cve-2026-162896/) · [ThreatsEye](https://www.threatseye.io/blog/oauth2-proxy-skip-auth-flaw-two-readings-of-one-url-let-attackers-walk-past-logi) · [Walterstein](https://walterstein.eu/en/security-alerts/oauth2-proxy-cve-2026-162896) · [Brandefense](https://brandefense.io/knowledge-hub/vulnerabilities/cve-2026-162896/) · [Degreed customer assessment](https://degreed.zendesk.com/hc/en-us/articles/32960251661084-Degreed-Not-Impacted-by-OAuth2-Proxy-Vulnerability-CVE-2026-162896)
- **Samba** · [California OES](https://www.caloes.ca.gov/wp-content/uploads/CSIC_Cyber_Advisory_Samba-Patches-Unauthenticated-Memory-Disclosure-in-svcctl-Service.pdf) · [GARNET CSIRT](https://csirt.garnet.edu.gh/advisories/2026-021-samba-unauthenticated-password-hash-disclosure/) · [ForeThreat](https://forethreat.com/news/samba-cve-2026-125632-cve-2026-135113-dec-2026/)
- **authentik** · [CyberSIXT](https://cybersixt.com/originals/authentik-cve-2026-160086) · [Rescana](https://www.rescana.com/post/authentik-cve-2026-160087-cve-2026-160086-oauth2-proxy-authentication-bypass-upgrade-now) · [ForeThreat](https://forethreat.com/news/authentik-cve-2026-160086-nginx-forward-auth-bypass-dec-2026/)
- **Apache HTTP Server** · [KrCERT/CC](https://www.krcert.or.kr/kr/bbs/view.do?bbsId=B0000133&categoryCode=&menuNo=205020&nttId=73326&pageIndex=4&searchCnd=1&searchWrd=) · [Tenable Nessus](https://www.tenable.com/plugins/nessus/397523) · [Valtry on mod_ssl](https://valtry.co.uk/news/apache-mod-ssl-sslverifyclient-use-after-free-cve-2026-121991) · [NHS England alert](https://digital.nhs.uk/cyber-alerts/2026/cc-4917) · [Ubuntu USN-9784-1](https://ubuntu.com/security/notices/USN-9784-1) · [FreeBSD](https://vuxml.freebsd.org/freebsd/d7df3f2e-f456-11f1-8d35-618324248633.html) · [Apache announcement via Openwall](https://www.openwall.com/lists/oss-security/2026/12/09/29)
- **PHP-FPM** · [NHS England](https://digital.nhs.uk/cyber-alerts/2026/cc-4900) · [Patchstack’s WordPress analysis](https://patchstack.com/articles/php-november-2026-security-release-wordpress/) · [The Hacker News, November](https://thehackernews.com/2026/11/php-fixes-7-critical-flaws-including.html) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/php-security-updates-fix-18-flaws-including-critical-rce-bugs/) · [SecurityWeek](https://www.securityweek.com/php-patches-seven-critical-rce-vulnerabilities/) · [Aikido](https://www.aikido.dev/blog/php-security-release-19-november-2026-cve-2026-115560) · [Check Point](https://blog.checkpoint.com/security/new-php-vulnerabilities-what-organizations-need-to-know-and-how-check-point-customers-are-protected/) · [TechRitual](https://www.techritual.com/security/en/news/security-vuln-944803622/) · [NCSC Ireland](https://www.ncsc.gov.ie/pdfs/2611200238_Multiple_Critical_Vulnerabilities_PHP.pdf) · [University of Toronto](https://security.utoronto.ca/advisories/security-advisory-critical-php-security-release-session-engine-and-php-fpm-flaws/)
- **MCP TypeScript SDK** · [IBM Planning Analytics Local](https://www.ibm.com/support/pages/security-bulletin-ibm-planning-analytics-local-affected-security-vulnerabilities-5) · [IBM DevOps Solution Workbench](https://www.ibm.com/support/pages/security-bulletin-multiple-vulnerabilities-ibm-devops-solution-workbench-11) · [Red Hat](https://access.redhat.com/security/cve/cve-2026-104850)
- **Langflow** · [The Hacker News weekly recap](https://thehackernews.com/2026/03/weekly-recap-cicd-backdoor-fbi-buys.html) · [iThome’s follow-up](https://www.ithome.com.tw/news/174608) · [Barrack AI](https://blog.barrack.ai/langflow-exec-rce-cve-2026-33017/) · [CyberFlux](https://cyberflux.pl/wczoraj-agent-ai-wszedl-przez-langflow-i-wyczyscil-skarbiec-dzis-ta-sama-platforma-dostaje-trzecia-luke-tej-samej-klasy-bo-langflow-wykonuje-cudzy-kod-nie-przez-blad-lecz-przez-projekt/) · [Shattered](https://shattered.io/de/langflow-cve-2026-33017-rce-ki-pipelines-2026/)

[More coverage by CVE](https://www.aviralsrivastava.tech/#findings)

</details>

<details>
<summary><b><code>▶</code> SIGNAL INTERCEPT — Press coverage of CVE-2026-33017</b></summary>

<br>

- **[COFFSec](https://coffsec.medium.com/the-10-impactful-cves-of-2026-and-how-each-one-worked-4ae7aa35ec63)** included Langflow in its selection of ten impactful CVEs of 2026.
- **[BleepingComputer](https://www.bleepingcomputer.com/news/security/hacker-uses-deepseek-ai-to-autonomously-attack-vulnerable-servers/)** covered Unit 42’s investigation.
- **[Dark Reading](https://www.darkreading.com/vulnerabilities-threats/critical-flaw-langflow-ai-platform-under-attack)** · **[SecurityWeek](https://www.securityweek.com/critical-langflow-vulnerability-exploited-hours-after-public-disclosure/)** · **[CSO](https://www.csoonline.com/article/4151203/attackers-exploit-critical-langflow-rce-within-hours-as-cisa-sounds-alarm.html)**

- **[The Hacker News](https://thehackernews.com/2026/03/critical-langflow-flaw-cve-2026-33017.html)** — *Critical Langflow Flaw CVE-2026-33017 Triggers Attacks within 20 Hours of Disclosure*
- **[Help Net Security](https://www.helpnetsecurity.com/2026/03/27/cve-2026-33017-cve-2026-33634-exploited/)** — *CISA sounds alarm on Langflow RCE after rapid exploitation*
- **[Infosecurity Magazine](https://www.infosecurity-magazine.com/)** — *Hackers Exploit Critical Langflow Bug in Just 20 Hours*
- **[Sysdig Threat Research](https://www.sysdig.com/blog/cve-2026-33017-how-attackers-compromised-langflow-ai-pipelines-in-20-hours)** — *How attackers compromised Langflow AI pipelines in 20 hours*
- **[Cloud Security Alliance](https://labs.cloudsecurityalliance.org/research/csa-research-note-langflow-cve-2026-33017-ai-platform-rce-20/)** — AI-assisted research notes
- **[Qualys ThreatProtect](https://threatprotect.qualys.com/2026/03/26/cisa-added-langflow-vulnerability-to-its-known-exploited-vulnerabilities-catalog-cve-2026-33017/)** — *CISA Added Langflow Vulnerability to KEV Catalog*
- **[Barrack AI](https://blog.barrack.ai/langflow-exec-rce-cve-2026-33017/)** — *Langflow Got Hacked Twice Through the Same exec() Call*
- **[HackerNoon](https://hackernoon.com/u/aviralxroot)** — *CVE-2026-33017: Unauthenticated RCE in Langflow's Public Flow Endpoint Explained*
- **[InfoSec Today](https://www.infosectoday.io/)** · **[CiberSafety](https://cibersafety.com/)**

</details>

<img src="https://raw.githubusercontent.com/Aviral2642/Aviral2642/main/assets/divider.svg?v=2" width="100%" />

<div align="center">

## `◈` OPERATIONS — TOOLS & PIPELINES

</div>

[**AdversaryPilot**](https://github.com/Aviral2642/AdversaryPilot) maps security evaluations of language models and AI agents to MITRE ATLAS.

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
**Security Engineer · Amazon Ads Product Security**<br>
<sub>Sunnyvale, CA · June 2025 to present</sub>

I lead security reviews across hundreds of services, APIs and cloud workloads. I assess how AI agents access tools and how services isolate customer data.

I built a threat modeling assistant that cut assessment turnaround from days to hours.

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

### `▸` Certifications and commendations

**OSCP** · **CCSK v5** · **CEH Practical** · [RSA Conference speaker](https://www.rsaconference.com/experts/aviral) · [RSA Security Scholar](https://www.psu.edu/news/information-sciences-and-technology/story/ist-cybersecurity-graduate-named-rsa-conference-security)

<div align="center">
  <a href="https://news.risky.biz/risky-bulletin-pwnie-awards-2026-winners/"><img src="https://img.shields.io/badge/PWNIE_AWARDS_2026_NOMINEE-BEST_SERVER--SIDE_%2F_CLOUD_BUG-f5b942?style=for-the-badge&labelColor=0b0f1a" /></a>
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
