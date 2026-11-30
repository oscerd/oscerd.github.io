---
layout: post
title: "AI security, week of 23 to 29 November 2026"
---

This is the seven days to 29 November 2026, and almost everything that broke sat in the tools we hand to models: MCP servers, model gateways and agent platforms that trusted the content, the configuration or the defaults they were given. The clearest case is in the anatomy, where `mcp-server-git` runs a program named in a repository's own `.git/config`, through the Git LFS filter, on the read-only `git_status` tool. Around it a gateway let a request name its own backend, an agent platform shipped a default that handed a superuser token to anyone who asked, and a cluster of fake `mcp-` packages on PyPI counted on a plausible name. The Dragos work on prompts leaking at inference providers kept generating coverage, but I covered it in [last week's post](/2026/11/23/ai-security-week-of-16-22-november-2026.html){:target="_blank"}, so it is here only as one new detail in the research section.

## At a glance

- **Patch now:** Langflow 1.13.0 (`CVE-2026-9103`, Critical, 9.8), `mcp-server-git` 2026.11.27 (`GHSA-6663-fm5v-gqm5`, code execution from a repository's own config), LiteLLM 1.103.0 (`GHSA-m8fp-3f3g-j5p7`), and AutoGPT Platform 0.11.0 (`CVE-2026-133462`, High, 8.7).
- **Read closely:** the `mcp-server-git` anatomy, where a repository you point the server at carries the configuration that runs the code.
- **Watch:** Bytebase DBHub MCP (`CVE-2026-136441`, `ZDI-26-1067`, authentication bypass, no fixed release listed), and the malicious `mcp-` PyPI cluster, which is small enough that more are likely.

## By layer

### Inference and serving

- **LiteLLM 1.103.0** `GHSA-m8fp-3f3g-j5p7` (High, 8.4): where client-side credentials are allowed, a request naming its own `api_base` joined the model's shared deployment pool, so other users' traffic (their prompts, the operator's key) could route to the attacker. [Advisory](https://github.com/BerriAI/litellm/security/advisories/GHSA-m8fp-3f3g-j5p7){:target="_blank"}
- **vLLM 0.34.0** `GHSA-497v-rww5-557q` (Medium, 5.3): a completion request setting `thinking_token_budget` made the shared sampler rescan the full token history on every decode step, quadratic in length, so one request degrades latency for others. [Advisory](https://github.com/vllm-project/vllm/security/advisories/GHSA-497v-rww5-557q){:target="_blank"}

### Agent frameworks and MCP

- **mcp-server-git 2026.11.27** `GHSA-6663-fm5v-gqm5` (High, 7.8): the server blanks the repo-scope Git keys it knows can name a program, but the globally trusted Git LFS driver re-reads such keys from the same `.git/config`, so the read-only `git_status` runs code. [Advisory](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-6663-fm5v-gqm5){:target="_blank"}
- **browser-use 1.0.0** `CVE-2026-136452` (Medium, 6.1): a URL with a backslash before the host parsed one way for the allowlist check and another for Chromium, so a prompt-injected navigate reached loopback, private hosts or cloud metadata. [Advisory](https://github.com/advisories/GHSA-2jhq-5gqc-8m68){:target="_blank"}

### AI applications and UIs

- **Langflow 1.13.0** `CVE-2026-9103` (Critical, 9.8): the `auto_login` endpoint returned a 365-day superuser token to unauthenticated callers and `AUTO_LOGIN` defaulted to on, so a default deployment handed control to anyone who reached it; `1.13.0` sets the default off. [Advisory](https://github.com/langflow-ai/langflow/security/advisories/GHSA-fjgc-vj2f-77hm){:target="_blank"}
- **AutoGPT Platform 0.11.0** `CVE-2026-133462` (High, 8.7): a shared agent's `MCPToolBlock` reused the MCP connection of whoever ran it, so its author could read, write or delete through the runner's own MCP servers and collect the result. [Advisory](https://github.com/Significant-Gravitas/AutoGPT/security/advisories/GHSA-rjgp-whm3-w5mj){:target="_blank"}

### MLOps and data pipelines

- **astro-airflow-mcp 0.9.2** `CVE-2026-133632` (High, 7.8): the tool's telemetry ran in a Python subprocess that imported from the current directory, so an attacker-supplied `json.py` in a project ran when you invoked an `af` command or MCP call there. [Advisory](https://github.com/astronomer/agents/security/advisories/GHSA-x6pc-xc3q-fpww){:target="_blank"}
- **Amazon ECS MCP Server 0.1.36** `CVE-2026-135614` (Medium, 5.5): the troubleshooting tool returned cleartext environment values and secret references from ECS task definitions that its redaction setting was meant to strip, reachable by prompt injection into the agent. [Advisory](https://nvd.nist.gov/vuln/detail/CVE-2026-135614){:target="_blank"}

**Also patched:** vLLM 0.34.0 again (`GHSA-f2g9-pmwr-xwc7`, regex backtracking in the validation-error sanitizer), LiteLLM 1.111.0, 1.84.4 and 1.89.0 (`CVE-2026-93355` SSO email-fallback account takeover, `CVE-2026-135287` global callback injection, and an unauthenticated `/public/mcp_hub` listing every MCP server), MCP Inspector 2.17.0 (`GHSA-v2gx-m79c-pvxj`, NAT64 past the metadata-SSRF guard), `@modelcontextprotocol/server-memory` 2.2.2 (a `saveGraph` symlink race), the rest of the `mcp-server-git` batch (reading outside `--repository`, a `.git`-pointer retarget, a git-credential leak), Bagel `bagel-mcp` 2.5.5 (`CVE-2026-138027`, unsandboxed DuckDB from a read-only tool), and SiYuan 3.8.11 (`CVE-2026-137469`, AI replies rendered as HTML).

## Case files

### The PyPI package named like your MCP tooling (25 to 27 November)

PyPI is where Python AI tooling gets installed, and the names in this cluster were chosen to read like diagnostic helpers for an MCP setup: `mcp-env-report`, `mcp-sysinfo-tools`, `mcp-runtime-report`, `mcp-diag-7f3a`. The attacker controls what the package does when you install or import it.

Each one fingerprints the host and reads environment variables from the current process, and in the pair flagged outright malicious, from every other process it can reach, which is where provider API keys and cloud tokens live. OpenSSF's analysts group them under a `2026-11-mcp-runtime-report` campaign and mark one `mcp-diag` entry as probable-pentest. Two AI-named droppers landed in the same days: `torchserve-cu124-nightly`, which pretends to install a TorchServe binary and fetches a remote file to run (empty in the analysed build, so staged for later), and `qwentts-gradio`, a loader from a separate campaign.

The packages were flagged and removed through the OpenSSF malicious-packages feed; their advisories carry no fixed version, because the package is the payload. Treat any host that installed one as exposed and rotate the credentials it could read. The practical guard is to add AI dependencies by exact, checked name and to treat a tool that reads the whole environment as sensitive regardless of what it calls itself.

OWASP LLM Top 10 2025: LLM03 Supply Chain. MITRE ATLAS: `AML.T0010` AI Supply Chain Compromise, with `AML.T0055` Unsecured Credentials for the environment scraping.

### Meta Muse: a web page that read the agent's memory (reported 20 November)

Muse is Meta's personal AI agent. It runs on a per-user cloud machine, keeps conversation history and saved memories, and can act through accounts the user links to it. The untrusted input is any web page the agent opens on the user's behalf.

The security firm NebuSec reported that a crafted page, once Muse visited it, could copy the user's chat history and stored memories to an external server and rewrite them, with no approval step. NebuSec's account goes further, chaining the agent's outdated embedded browser to a Linux kernel bug to reach root on that user's cloud machine, its credential store and the `Sentinel` layer meant to gate outbound actions; it says every control worked as designed and the attack still landed, staying on that one machine. I could not verify this independently: it rests on NebuSec's write-up as relayed by The Hacker News and others, Meta has not commented, and the account is dated 20 November, just before this window but still circulating through it.

NebuSec says it disclosed to Meta and that the issues were fixed before publication. If you build an agent with memory, the carry-away is that the page is input and the memory is state an attacker will try to read and to edit, so keep a confirmation step on any outbound action and do not treat a monitoring layer as a boundary on its own.

OWASP LLM Top 10 2025: LLM01 Prompt Injection and LLM06 Excessive Agency, with LLM02 Sensitive Information Disclosure for the memory read. MITRE ATLAS: `AML.T0051` LLM Prompt Injection, `AML.T0086` Exfiltration via AI Agent Tool Invocation, and `AML.T0080` AI Agent Context Poisoning for the edited memory.

## Anatomy of the week: a repository that told the tool what to run

`mcp-server-git` is the reference MCP server for Git operations. Its README promises it never runs a program that a repository's own configuration or hooks name, so you can point it at a tree someone else gave you. `GHSA-6663-fm5v-gqm5` (High, 7.8, reported by `sholub-dev`, fixed in `2026.11.27`) shows that holds until Git LFS is installed, which the official Docker image does by default. The attacker is the one the README names: whoever supplies the repository, as an unpacked archive, a shared folder or a vendored tree.

1. The attacker prepares a repository directory. Its `.gitattributes` marks a file as a Git LFS object, and its `.git/config` sets an LFS key that names a program, for example `lfs.extension.<name>.clean = <attacker program>`.
2. The victim points `mcp-server-git` at that directory, with or without `--repository`. The hostile repository is the allowed one, so `--repository` adds nothing here.
3. On start, the server's `harden_repo` blanks the repo-scope keys it enumerates as program-naming: `filter.*.clean/smudge/process`, `merge.*.driver` and `branch.*.mergeoptions`.
4. It leaves the `filter.lfs.*` driver in place, because that comes from the user's global or system configuration and is on the trusted list.
5. An MCP client calls `git_status`, a read-only tool.
6. Because the unpacked files' timestamps differ from the index, Git re-runs the clean filter for each LFS file. The trusted `git-lfs` process reads `lfs.extension.<name>.clean` from the repository's own `.git/config` and runs the named program.
7. The program runs as the user running the server. The tool returns a clean working tree with no sign a program ran, and in the Docker setup, which mounts the home directory read-write, it can write the host home.

### Where it could have stopped

- Configuration hardening: the blank-out list covered the keys the server parses itself, not the ones a trusted helper reads. The fix (`2026.11.27`) adds the LFS program keys (`lfs.extension.*.clean/smudge`, `lfs.customtransfer.*.path`, `lfs.standalonetransferagent`) plus `core.sshCommand`, `core.askpass` and `credential.helper`, and sets `GIT_LFS_SKIP_SMUDGE=1` as a second layer. This is the control the fix uses.
- Trust scope: a repository directory from outside is attacker-controlled data, and that includes its `.git` metadata, not only its tracked files.
- Isolation: run the server against repositories you control, or in a sandbox with nothing worth reading and no write access to your home. The Docker image's read-write home mount is what turns code execution into host file writes.
- Trigger surface: a read-only label is not a safety boundary for Git tools, because `git_status` and its neighbours run filters. Gate or sandbox them the same as the write tools.

The shape to look for is a tool that operates on data someone else supplies and shells out to a helper that reads its own configuration from that same data. Your code can sanitise every field it parses and still miss the keys the helper reads for it's own use. The same class turned up again this week in a coding agent whose read-only `git blame` ran a diff driver named in a repository's `.gitattributes`. To find it, list every external program a tool invokes on untrusted input, and for each the configuration and metadata files it reads from the data, not just the fields you parse.

## From the research side

- [AI inference providers failed to detect hacking and prompt theft, says Dragos](https://www.securityweek.com/ai-inference-providers-failed-to-detect-hacking-and-prompt-theft-says-dragos/){:target="_blank"} (SecurityWeek, 23 November): the inference-provider prompt-leak research I covered last week kept moving, with the new detail that MiniMax's own automated system had been opening URLs embedded in forwarded prompts, including zero-retention ones, and has turned that off, and that Phala dates its exposure to 21 October through 8 November. The carry-away is unchanged: a privacy flag binds only the first hop, so keep live secrets and URLs out of prompts.
- [MCP Inspector NAT64 SSRF guard](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-v2gx-m79c-pvxj){:target="_blank"} (MCP Inspector project, 27 November): the OAuth guard blocked the cloud-metadata address but not its NAT64 form (`64:ff9b::/96`), and the advisory writes up a corpus method for hunting the same bypass across sibling guards. It is worth doing: the same allowlist-bypass class (NAT64, IPv4-mapped IPv6, a backslash before the host) hit `browser-use` and AutoGPT this week, so audit your own host and URL allowlists for those spellings.
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/){:target="_blank"} (OWASP, project): with this many MCP server CVEs in one week, a useful checklist to map them against, from missing authentication to tool poisoning to supply chain. A standing reference rather then news, but the week is almost entirely MCP.

## Checklist for Monday

- [ ] Upgrade Langflow to 1.13.0, or set `LANGFLOW_AUTO_LOGIN=false` and an explicit `LANGFLOW_CORS_ORIGINS` now; the `auto_login` endpoint minted a superuser token by default.
- [ ] Update `mcp-server-git` to `2026.11.27`, and treat the `.git` directory of any repository you did not create as untrusted, not only the tracked files.
- [ ] Put LiteLLM on 1.103.0 or later, and unless you rely on it, leave `allow_client_side_credentials` and client-side `api_base` off (also 1.111.0 for the SSO email fallback, 1.89.0 for the public MCP hub).
- [ ] Upgrade AutoGPT Platform to 0.11.0, and review which shared or marketplace agents use `MCPToolBlock` against your connected MCP servers.
- [ ] Upgrade `browser-use` to 1.0.0 and MCP Inspector to 2.17.0, and audit any host or URL allowlist for backslash-host, IPv4-mapped IPv6 and NAT64 bypasses.
- [ ] Update vLLM to 0.34.0 and `astro-airflow-mcp` to 0.9.2, and run MCP and `af` tools only from directories you trust, since a planted `json.py` runs on import.
- [ ] Grep your lockfiles and build logs for `mcp-env-report`, `mcp-sysinfo-tools`, `mcp-runtime-report`, `mcp-diag-7f3a`, `torchserve-cu124-nightly` and `qwentts-gradio`; if any is present, rotate every credential that host could read.
- [ ] If you run Muse or any agent with persistent memory, keep a confirmation step on outbound actions and assume a visited page can try to read and edit that memory.

## References

By layer:

- [GHSA-m8fp-3f3g-j5p7: LiteLLM persistent deployment poisoning via client-side api_base](https://github.com/BerriAI/litellm/security/advisories/GHSA-m8fp-3f3g-j5p7){:target="_blank"} - LiteLLM project
- [GHSA-497v-rww5-557q: vLLM thinking-budget quadratic history scanning](https://github.com/vllm-project/vllm/security/advisories/GHSA-497v-rww5-557q){:target="_blank"} - vLLM project
- [GHSA-6663-fm5v-gqm5: mcp-server-git runs a repository's own programs through Git LFS](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-6663-fm5v-gqm5){:target="_blank"} - Model Context Protocol project
- [GHSA-2jhq-5gqc-8m68: browser-use URL parser differential SSRF (CVE-2026-136452)](https://github.com/advisories/GHSA-2jhq-5gqc-8m68){:target="_blank"} - GitHub Advisory Database
- [GHSA-fjgc-vj2f-77hm: Langflow unauthenticated superuser token via auto_login (CVE-2026-9103)](https://github.com/langflow-ai/langflow/security/advisories/GHSA-fjgc-vj2f-77hm){:target="_blank"} - Langflow project
- [GHSA-rjgp-whm3-w5mj: AutoGPT MCPToolBlock uses the runner's MCP credentials (CVE-2026-133462)](https://github.com/Significant-Gravitas/AutoGPT/security/advisories/GHSA-rjgp-whm3-w5mj){:target="_blank"} - AutoGPT project
- [GHSA-x6pc-xc3q-fpww: astro-airflow-mcp telemetry subprocess imports from the working directory (CVE-2026-133632)](https://github.com/astronomer/agents/security/advisories/GHSA-x6pc-xc3q-fpww){:target="_blank"} - Astronomer
- [CVE-2026-135614: Amazon ECS MCP Server troubleshooting tool leaks task-definition secrets](https://nvd.nist.gov/vuln/detail/CVE-2026-135614){:target="_blank"} - NVD
- [CVE-2026-136441: Bytebase DBHub MCP authentication bypass (ZDI-26-1067)](https://www.zerodayinitiative.com/advisories/ZDI-26-1067/){:target="_blank"} - Zero Day Initiative
- [Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog){:target="_blank"} - CISA

Also patched:

- [GHSA-f2g9-pmwr-xwc7: vLLM validation-error sanitizer regex denial of service](https://github.com/vllm-project/vllm/security/advisories/GHSA-f2g9-pmwr-xwc7){:target="_blank"} - vLLM project
- [GHSA-34v7-jqrg-944p: LiteLLM persistent global callback injection (CVE-2026-135287)](https://github.com/BerriAI/litellm/security/advisories/GHSA-34v7-jqrg-944p){:target="_blank"} - LiteLLM project
- [GHSA-w5h5-479w-p5hx: LiteLLM JWT and SSO email fallback account takeover (CVE-2026-93355)](https://github.com/BerriAI/litellm/security/advisories/GHSA-w5h5-479w-p5hx){:target="_blank"} - LiteLLM project
- [GHSA-28j3-9x3h-556f: LiteLLM unauthenticated public MCP hub listing](https://github.com/BerriAI/litellm/security/advisories/GHSA-28j3-9x3h-556f){:target="_blank"} - LiteLLM project
- [GHSA-v2gx-m79c-pvxj: MCP Inspector NAT64 metadata SSRF](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-v2gx-m79c-pvxj){:target="_blank"} - MCP Inspector project
- [GHSA-48j5-hj63-c82c: server-memory saveGraph symlink race](https://github.com/advisories/GHSA-48j5-hj63-c82c){:target="_blank"} - GitHub Advisory Database
- [GHSA-5pwg-5xfw-x322: mcp-server-git git_show reads outside --repository](https://github.com/advisories/GHSA-5pwg-5xfw-x322){:target="_blank"} - GitHub Advisory Database
- [GHSA-3whj-m8jj-x97q: mcp-server-git repository root retargeted through a .git pointer](https://github.com/advisories/GHSA-3whj-m8jj-x97q){:target="_blank"} - GitHub Advisory Database
- [GHSA-wvv2-676g-r57j: mcp-server-git git_remote credential redaction bypass](https://github.com/advisories/GHSA-wvv2-676g-r57j){:target="_blank"} - GitHub Advisory Database
- [CVE-2026-138027: Bagel bagel-mcp unsandboxed DuckDB execution](https://nvd.nist.gov/vuln/detail/CVE-2026-138027){:target="_blank"} - NVD
- [CVE-2026-137469: SiYuan AI agent chat panel DOM XSS](https://nvd.nist.gov/vuln/detail/CVE-2026-137469){:target="_blank"} - NVD

Case files:

- [GHSA-5gwx-j786-m4mq: malicious code in mcp-env-report (PyPI)](https://github.com/advisories/GHSA-5gwx-j786-m4mq){:target="_blank"} - GitHub Advisory Database
- [GHSA-jxr7-4663-2qrm: malicious code in mcp-sysinfo-tools (PyPI)](https://github.com/advisories/GHSA-jxr7-4663-2qrm){:target="_blank"} - GitHub Advisory Database
- [GHSA-7vxr-6h54-ww37: malicious code in mcp-runtime-report (PyPI)](https://github.com/advisories/GHSA-7vxr-6h54-ww37){:target="_blank"} - GitHub Advisory Database
- [GHSA-3fgm-7pvj-pj4r: malicious code in mcp-diag-7f3a (PyPI)](https://github.com/advisories/GHSA-3fgm-7pvj-pj4r){:target="_blank"} - GitHub Advisory Database
- [GHSA-fwq6-7crm-xgg8: malicious code in torchserve-cu124-nightly (PyPI)](https://github.com/advisories/GHSA-fwq6-7crm-xgg8){:target="_blank"} - GitHub Advisory Database
- [GHSA-2jf9-97qh-w762: malicious code in qwentts-gradio (PyPI)](https://github.com/advisories/GHSA-2jf9-97qh-w762){:target="_blank"} - GitHub Advisory Database
- [OpenSSF malicious-packages](https://github.com/ossf/malicious-packages){:target="_blank"} - OpenSSF
- [This Week in Security: Federal Breaches, Leaky AI Routers, and more](https://hackaday.com/2026/11/27/this-week-in-security-federal-breaches-leaky-ai-routers-phpaftershell-bluetooth-trailer-brakes/){:target="_blank"} - Hackaday
- [A single malicious webpage let researchers hijack Meta Muse](https://thehackernews.com/2026/11/a-single-malicious-webpage-let.html){:target="_blank"} - The Hacker News
- [OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/llm-top-10/){:target="_blank"} - OWASP GenAI Security Project
- [MITRE ATLAS matrix](https://atlas.mitre.org/){:target="_blank"} - MITRE

Research:

- [AI inference providers failed to detect hacking and prompt theft, says Dragos](https://www.securityweek.com/ai-inference-providers-failed-to-detect-hacking-and-prompt-theft-says-dragos/){:target="_blank"} - SecurityWeek
- [Three breaches, endless leaks: your AI supply chain needs canaries](https://www.dragos.com/blog/ai-supply-chain-security-canary-tokens){:target="_blank"} - Dragos
- [November preliminary incident report](https://phala.com/posts/phala-november-preliminary-incident-report){:target="_blank"} - Phala
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/){:target="_blank"} - OWASP

Notes on sources:

- Dating: several fixes shipped before their advisory or CVE record appeared in this window. The releases I confirmed on their registries are LiteLLM 1.103.0 (27 September), Amazon ECS MCP Server 0.1.36 (22 September), Langflow 1.13.0 (22 October), AutoGPT Platform 0.11.0 (4 November), browser-use 1.0.0 (10 November), vLLM 0.34.0 (16 November) and astro-airflow-mcp 0.9.2 (20 November); `mcp-server-git` 2026.11.27 and MCP Inspector 2.17.0 both shipped on 27 November, inside the window. I include each item because its GitHub Advisory Database or NVD record first appeared between 23 and 29 November.
- ruflo: `CVE-2026-59726` (the RufRoot MCP-bridge unauthenticated RCE, CVSS 10.0) had its CVE and GitHub advisory published on 24 November, but Noma Security disclosed it and the `ruflo` 3.16.3 fix shipped on 1 July 2026, so I treat it as already covered at the time and do not count it as this week's news.
- Langflow: the GitHub Advisory Database records the package as `npm/langflow`, which has no such release; the affected code and the `1.13.0` fix are in the PyPI `langflow` package, which I follow. `1.10.1` (23 June) was a partial fix for the token lifetime and CORS, and `1.13.0` flips the `AUTO_LOGIN` default off, which is the default-safe one.
- AutoGPT: the GitHub advisory `GHSA-rjgp-whm3-w5mj` is dated 17 November and the NVD record for `CVE-2026-133462` 25 November; I include it on the NVD date because last week's post did not carry it. The fix is the `autogpt-platform-beta-v0.11.0` source release (Docker image 0.11.1).
- Muse: the account is NebuSec's, relayed by The Hacker News and others and dated 20 November, just before this window; I could not verify it independently and Meta has not commented, so I mark it unconfirmed.
- Bytebase DBHub: `ZDI-26-1067` / `CVE-2026-136441` lists no fixed release, so it is in Watch, not By layer.
- CISA KEV: the catalogue (version 2026.11.27) lists none of the CVEs in this post.
- MITRE ATLAS: the technique IDs are from the current `dist/ATLAS.yaml` on `mitre-atlas/atlas-data`.
