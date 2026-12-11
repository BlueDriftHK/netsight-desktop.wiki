# NetSight Desktop Wiki (English)

**Single-file, zero-dependency network diagnostics for Windows.** A 270 KB executable: latency, DNS, TLS certificates, HTTP phase timing, site audits. No runtime, no embedded browser, no telemetry.

> **English** ｜ [中文](Home)  ·  Version **1.4.0** · Windows 10/11 · .NET Framework 4.8 (built in)

Repository <https://github.com/BlueDriftHK/netsight-desktop> · Download [Releases](https://github.com/BlueDriftHK/netsight-desktop/releases)

This single page is the complete documentation: 9 sections, from installation to build, from all 14 pages in detail to troubleshooting.

---

## 目录

1. [Getting Started](#s1)
2. [Pages in Detail](#s2)
3. [CLI & Automation](#s3)
4. [Settings](#s4)
5. [Shortcuts](#s5)
6. [Troubleshooting](#s6)
7. [FAQ](#s7)
8. [Build & Signing](#s8)
9. [Changelog](#s9)

<a id="s1"></a>

## 1. Getting Started

### 1. Which file to download

Grab **`NetSight-x.y.z-portable.zip`** (about 250 KB) from [Releases](https://github.com/BlueDriftHK/netsight-desktop/releases).

```
NetSight-x.y.z-portable.zip
├── NetSight.exe              unsigned build (daily use)
├── 启动 NetSight.cmd         launcher that bypasses SmartScreen
├── 使用说明.txt              plain-language note for end users
└── signed-mode/
    ├── NetSight.exe          signed build
    ├── NetSight-Signing.cer  public certificate (no private key)
    └── 1-安装证书并运行.cmd   install cert → verify → launch
```

You can also build it yourself — see [Build & Signing](#s8).


### 2. How to launch

#### Three options

| Option | How | Upside | Downside |
|---|---|---|---|
| **Launcher** (recommended) | Double-click `启动 NetSight.cmd` | Bypasses SmartScreen, zero setup | Leaves a console window while running |
| Manual allow | Double-click `NetSight.exe` → **More info** → **Run anyway** | Nothing to install | Asked again for every new version |
| Local trust | Run `signed-mode/1-安装证书并运行.cmd` | No prompt afterwards | That machine then trusts anything signed by this certificate |

#### Why SmartScreen appears

The executable has no commercial code-signing certificate, so Windows Defender SmartScreen treats it as an "unrecognized app". It is not a malware warning — the full source is in this repository and you can build and compare hashes yourself. Details and distribution options: [Build & Signing](#s8).


### 3. First run checklist

#### Step 1 — Look at your machine

**Overview** → **Refresh**. Three things matter:

- **Adapters**: do you have an IPv4 address and a DNS server?
- **Gateway**: is ICMP reachable? (If not, either the local link is broken or ICMP is filtered by security software.)
- **Egress**: does the public IP's location match where you expect to be? (If not, you are likely behind a proxy.)

#### Step 2 — Run one health check

Press `F1`, or open **Health Check** → **Run**. After 6–10 seconds you get a score, a letter grade, six weighted line items and concrete advice.

#### Step 3 — Dig into what failed

| Advice mentions | Go to |
|---|---|
| High latency | Latency & Loss / Quality Monitor |
| DNS resolution failed | DNS Comparison |
| Certificate issue | TLS Certificate |
| Slow first byte | HTTP Timing |
| Missing security headers | Site Audit |

#### Shortcut

`Ctrl+K` opens the command palette: `dns bing.com`, `ssl example.com`, `check https://example.com` jump to the right page and run it.


### 4. Requirements

| Item | Requirement | Notes |
|---|---|---|
| OS | Windows 10 / 11 (64-bit) | .NET Framework 4.8 ships with Win10 1809+ |
| Runtime | .NET Framework 4.8 | **No download needed** |
| Privileges | Standard user | Manifest declares `asInvoker` |
| Disk | ~270 KB executable | Plus local data (a few KB) |
| Network | Outbound internet | See the egress list in the repository README |

Not supported: headless servers (no interactive desktop), Linux/macOS, Windows 7 and older.


### 5. Where data lives / how to uninstall

| Content | Location |
|---|---|
| History | `%APPDATA%\NetSight\history.jsonl` |
| Settings | `%APPDATA%\NetSight\settings.json` |
| Error log | `%APPDATA%\NetSight\error.log` (only created on failure) |

If `%APPDATA%` is not writable (enterprise policy, sandbox), the app falls back to a `history\` folder next to the executable — the **History** page shows the effective path.

**Full uninstall**

1. Delete the program folder
2. Delete `%APPDATA%\NetSight\`
3. If auto-start was enabled: open Settings, uncheck **Start with Windows**, save (this removes the `NetSightDesktop` value under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`)

The app installs no service, no driver, and does not modify system proxy settings.


### 6. Command line in one screen

```powershell
NetSight.exe --check bing.com            # single target, human readable
NetSight.exe --check a.com,b.com --json  # multiple targets, machine readable
NetSight.exe --tray                      # start minimized to tray
NetSight.exe --selftest                  # 38 assertions, report next to the exe
NetSight.exe --page 13                   # open the Settings page directly
```

Full reference: [CLI & Automation](#s3).


### 7. Launch troubleshooting

| Symptom | What to do |
|---|---|
| Nothing happens on double-click | Check Task Manager for a `NetSight` process — it may be sitting in the tray (expand hidden icons). If still invisible, remove `windowX`/`windowY` from `settings.json` |
| Window flashes and closes | Run `启动 NetSight.cmd`; the console shows the error. Also check `error.log` |
| "Missing .NET" | .NET Framework 4.8 is absent — install it via Windows Update |
| Auto-start does not work | Check the `Run` registry value; some security suites block registry writes |

More: [Troubleshooting](#s6).


Next: [Pages in Detail](#s2) · [Settings](#s4)

<a id="s2"></a>

## 2. Pages in Detail

14 pages grouped in the sidebar. Every page follows the same flow: **fill inputs → click the primary (accent) button → read the console**. `F5` re-runs the primary button.

- **Diagnose**: Overview · Latency & Loss · DNS Comparison · TLS Certificate · HTTP Timing
- **Audit & Monitor**: Site Audit · Health Check · Quality Monitor
- **Tools**: Bandwidth · Advanced Tools · Leaks & Nodes · Ports & Routes
- **Records / System**: History · Settings (see [Settings](#s4))

> Every host/domain box accepts a full URL and extracts the hostname. `a.com:8443` and `[::1]:443` also work.


### 1. Overview

**Input**: none — click **Refresh**.

**Output**

| Section | Content |
|---|---|
| Basics | Hostname, OS version, time and time zone |
| Adapters | Per enabled adapter: name, type, IPv4, IPv6, DNS, speed, MAC |
| Gateway | Default gateway + ICMP reachability and RTT |
| System DNS | Listed in order (IPv6 forms included) |
| Egress | Public IP + country/region/city/ISP/ASN (three-source fallback) |

**Reading it**

| Observation | Meaning |
|---|---|
| Gateway ICMP fails | Local link problem — or ICMP filtered by security software |
| Adapter shows `169.254.x.x` | DHCP did not get a lease |
| Egress location unexpected | You are behind a proxy / split tunnel |
| Egress IP changes between runs | Proxy switching or carrier NAT |


### 2. Latency & Loss

**Input**: target (defaults to the *Latency target* setting), method, count (default 10), interval (default 150 ms).

| Method | Use | Per-sample timeout |
|---|---|---|
| TCP 443 | Closest to real traffic | 2000 ms |
| TCP 80 | Same, for HTTP-only hosts | 2000 ms |
| ICMP Ping | Pure network layer, often filtered | 2000 ms |
| TLS handshake (443) | Includes TLS negotiation | 2500 ms |

**Output**: per-sample lines → success/loss → min/median/P95/max/jitter → grade.

**Grading**

| Condition | Grade |
|---|---|
| Loss > 5% | Poor |
| Any loss | "Has loss" |
| P95 < 40 ms | Excellent |
| P95 < 100 ms | Good |
| P95 < 200 ms | Fair |
| Otherwise | Poor |

**Common misreads**

- **Why the default target is `223.5.5.5`**: `1.1.1.1`/`8.8.8.8` are blocked on many networks; defaulting to them makes every first run look broken
- **TCP works, ICMP does not**: normal — ICMP is often rate-limited or dropped. Trust the TCP result
- **Median 200 ms but the app feels fine**: cross-border paths are 150–250 ms by nature; look at P95 and jitter instead


### 3. DNS Comparison

**Input**: domain, record type (A/AAAA/CNAME/MX/TXT/NS/SOA/CAA). Three buttons.

#### 3.1 Eight-resolver comparison

Queries Cloudflare / Google / AliDNS / Tencent / 360 / DNS.SB / Quad9 / AdGuard concurrently. **First to answer is shown first**; blocked resolvers time out after 5 s (no retry).

Each line: `resolver  latency  AD  answer|error`. At the end:

- **System resolution**: what the local resolver returns
- **Consensus**: majority vote, e.g. `3/8 个可用解析器结果一致（其余超时/被封锁，不计入）`; outliers are called out by name

| Observation | Meaning |
|---|---|
| Most agree, one or two differ | Likely GeoDNS / CDN locality / carrier caching |
| One resolver consistently returns something else | Suspicious — possible poisoning or split routing |
| All time out | DoH is blocked on this network |
| `AD=1` | DNSSEC validated (good) |

#### 3.2 Domain security audit

Ten checks: A record, DNSSEC, NS, MX, SPF, DMARC, DKIM (common selectors), CAA, MTA-STS, SOA.

Score: `100 − issues×14 − warnings×6`; grade A≥90 / B≥78 / C≥62 / D≥45 / F.

The audit **auto-selects a working resolver** (domestic first, or international if configured), so a single blocked DoH endpoint does not break it.

#### 3.3 DNSBL check

Reverses the resolved IPv4 addresses and queries three lists: `zen.spamhaus.org`, `bl.spamcop.net`, `b.barracudacentral.org`.

A `127.255.255.x` answer means "query refused / registration required" — **not** a listing.


### 4. TLS Certificate

**Input**: host, port (default 443).

**Output**

| Field | Notes |
|---|---|
| Handshake | Duration + negotiated TLS version |
| Subject / Issuer | Certificate names |
| Validity | Not before/after + days remaining (>45 green, 15–45 amber, <15 red) |
| Key / signature algorithm | e.g. RSA 2048 / sha256RSA |
| SAN | All covered names |
| Fingerprint | SHA-1 |
| Chain | Validation result and depth; reason when it fails |
| Host match | Whether SAN covers the host you typed |
| Verdict | Valid / expiring / untrusted chain / host mismatch / expired |

**Reading it**

| Observation | Meaning |
|---|---|
| Chain fails but the browser works | Missing intermediate (browsers fetch it) or root absent from the store |
| Host match = no | Certificate does not cover the hostname (SNI misconfiguration) |
| < 15 days left | Renew now or the site will break |
| Self-signed | Typical for internal test environments |

> Chain validation uses `RevocationMode.NoCheck` to avoid waiting on OCSP/CRL timeouts.


### 5. HTTP Timing

**Input**: URL, repeats (default 3).

**Output** — per request: status line, resolved IP, five phases:

```
DNS 0.62 ms   TCP 208 ms   TLS 201 ms   TTFB 458 ms   Total 2130 ms
```

Plus a share-of-total bar for the reference run:

```
DNS     ······························  0.6 ms   0%
TCP     ██████████████████████████████  208 ms  28%
TLS     ██████████████████████████████  201 ms  27%
TTFB    █████████████████·············  458 ms  21%
Body    ███████████████████···········  1263 ms 24%
```

| Dominant phase | Likely cause |
|---|---|
| DNS | Slow resolution (switch DNS or add caching) |
| TCP | Long path, cross-border, proxy handshake |
| TLS | Handshake cost (no session reuse, long chain, jitter) |
| TTFB | Server-side slowness (backend, DB, cold start) |
| Body | Large response or limited bandwidth |

#### Resource waterfall

Fetches the HTML (512 KB cap) → extracts `<script src>` / `<link href>` / `<img src>` → absolutizes and dedupes → measures the first 10 resources concurrently, listing DNS/connect/TLS/TTFB/total.

> JavaScript is not executed, so dynamically inserted resources are invisible.


### 6. Site Audit

**Input**: URL. Follows up to 6 redirect hops, recording status and location for each.

**12 checks**

| Check | Passes when |
|---|---|
| Transport encryption | Final response is HTTPS |
| Redirect chain | No plaintext hops |
| HSTS | `max-age ≥ 15552000` and includes `includeSubDomains` |
| CSP | Present, no `unsafe-inline`/`unsafe-eval`, restricts `default-src`/`script-src` |
| Clickjacking | `X-Frame-Options` or CSP `frame-ancestors` |
| MIME sniffing | `X-Content-Type-Options: nosniff` |
| Referrer-Policy | Present |
| Permissions-Policy | Present |
| COOP | Present (info-level by default) |
| Server header | No version disclosure |
| Protocol version | Info when h2/h3 can be determined |
| Certificate chain | Valid with > 45 days left |

Score: `100 − issues×12 − warnings×5`, grades as above.

**Common misread**: a low score does not mean the site is insecure — plenty of legitimate sites skip HSTS/CSP. This measures **header completeness**, not vulnerabilities.


### 7. Health Check

**Input**: URL (defaults to the *Site URL* setting), optional **Favorites** dropdown. Batch mode: put `a.com,b.com,c.com` in the URL box and click **Batch check**.

**Six weighted items (100 points total)**

| Item | Weight | Deduction rule |
|---|---|---|
| Connectivity | 18 | All 5 TCP attempts fail → issue |
| Latency | 12 | P50 ≥ 150 ms → issue; ≥ 60 ms or any loss → warning |
| DNS | 10 | Both system and DoH fail → issue |
| HTTP | 15 | Request error / 4xx / 5xx → issue; TTFB > 1.5 s → warning |
| TLS certificate | 20 | Not HTTPS / unreadable / untrusted / mismatch / < 15 days → issue; < 45 days → warning |
| Security headers | 25 | Site audit < 65 → issue; 65–84 → warning |

Total = `100 − (issue weights fully deducted + warning weights halved)`; grade A≥90 / B≥78 / C≥62 / D≥45 / F.

**Batch output**: a comparison table (target / score / grade / latency / TTFB / cert days), with problem rows highlighted.

| Score | Typical meaning |
|---|---|
| 90+ | Solid link and configuration |
| 78–89 | Usable, minor gaps (headers usually) |
| 62–77 | Clear weakness (high latency or 3+ missing headers) |
| < 62 | Read the item breakdown |


### 8. Quality Monitor

**Input**: target, port, duration seconds (default 15), interval ms (default 1000). **Stop** ends early.

**Output**: sample log (every 5th line, all failures) → samples/loss → P50/P95/P99/max/jitter → timeline → stall points → stability grade.

**Timeline** — one character per sample:

| Symbol | Meaning |
|---|---|
| `·` | Normal (≤ 1.5× P50) |
| `+` | Slow (1.5–3× P50) |
| `!` | Stall (> 3× P50, listed under stall points) |
| `x` | Failed |

**Grade**: Excellent (P95 < 60 and jitter < 15) / Good (P95 < 150) / Fair / Poor (P99 > 300 or loss > 5%).

**Reading it**: a good P50 with a bad P99 means intermittent stalls — look at whether `!` marks are spread out or clustered (clustered usually means someone started a download).


### 9. Bandwidth

**Input**: download URL (default `https://speed.cloudflare.com/__down?bytes=25000000`), seconds (default 10).

**Output**: per-second samples (cumulative bytes + instantaneous Mbps) → downloaded/total time/average. Upload sends a fixed 4 MB.

**Notes**

- Cloudflare caps the `bytes` parameter: `100000000` returns 403. 25 MB is enough for 10 s
- Results are distorted behind a proxy (proxies serialise connections)
- To compare single-stream vs aggregate, use **Advanced Tools → Multi-stream**


### 10. Advanced Tools

| Tool | Input | Output | Reading |
|---|---|---|---|
| **WebSocket** | `wss://` URL (default `wss://ws.ifelse.io`) | Handshake time, subprotocol, echo round-trip | Handshake > 1 s means slow path or server; no echo is usually expected |
| **Multi-stream** | URL, concurrency (4), seconds (8) | Total bytes, duration, aggregate Mbps, per-stream | Per-stream low + aggregate high = per-connection limit |
| **Bufferbloat** | same (≤ 8 streams, ≥ 6 s) | Idle RTT, loaded RTT, delta, A–F | Delta < 30 ms = A, < 100 = B, < 200 = C, < 400 = D, else F. C or worse: enable SQM/QoS |
| **CPU benchmark** | — | Self-calibrated ~250 ms integer workload, ops/ms | Only for comparing the same machine over time |
| **Egress consistency** | — | Consensus IP across 4 independent sources | Disagreement = split tunneling / multi-homed / carrier NAT |


### 11. Leaks & Nodes

#### 11.1 WebRTC leak

**Input**: STUN server (default `stun.cloudflare.com`).

**How it works**: a hand-built RFC 5389 Binding Request is sent to UDP 3478; the `XOR-MAPPED-ADDRESS` attribute yields the UDP egress (srflx). That is compared with the HTTP egress IP.

| Case | Verdict |
|---|---|
| Same IP | No leak detected |
| Different IP | **Possible leak** — the proxy likely handles TCP only, so browsers can still reveal the real IP over WebRTC |
| No STUN response | Cannot determine (UDP 3478 blocked or WebRTC disabled); retried once automatically |

#### 11.2 Multi-node comparison

**Input**: node URLs, comma or space separated.

Requests `<node>/node-ping` for each node concurrently and reports TCP latency, HTTP latency, status code, version/extra info, a latency bar chart, and the fastest node.

> Nodes must implement `/node-ping` (e.g. another NetSight Worker deployment). A plain static site returns 404 — that is reported as-is.


### 12. Ports & Routes

**Input**: host, timeout ms (default 1500).

**Port probe**: 22 common ports concurrently (21/22/23/25/53/80/110/143/443/445/465/587/853/993/995/1433/3306/3389/5432/6379/8080/8443).

- The host is resolved first; **a resolution failure is reported as an error**, never as "all ports closed"
- Open ports are listed individually with timings; closed ones are grouped five per line
- States: open / closed / filtered (timeout)

**Traceroute**: runs the system `tracert -d -h 15`.

**Reading it**

- CDN targets "open" many ports (25/143/8080) — normal
- Everything filtered on a host that should be reachable: raise the timeout (1500 → 3000)
- The first hop shows `* * *`: the problem is between you and the gateway


### 13. History

| Button | Effect |
|---|---|
| **Refresh list** | Last 300 records (time / tool / target / result) |
| **Export CSV** | Full export, opens in Excel |
| **Export HTML report** | All pages with content, bundled into one dark-themed HTML file |
| **Compare last two** | Diff against the previous record of the same tool and target: value delta, better/worse verdict, time gap |
| **Clear records** | Deletes history (irreversible, asks for confirmation) |

**Trend chart**: pick a tool (latency / bandwidth / health check / site audit / quality / CPU / bufferbloat / multi-stream) → refresh. Shows count/min/average/max/first-to-last change plus a line chart.

> Only records with a numeric value enter the trend chart; records older than 1.2 have no such field and are skipped.


### 14. Settings

See [Settings](#s4).


Related: [Shortcuts](#s5) · [Troubleshooting](#s6) · [FAQ](#s7)

<a id="s3"></a>

## 3. CLI & Automation

Besides the GUI, `NetSight.exe` has a windowless command mode suitable for scripts, CI, monitoring and Task Scheduler.

### 1. Flags

| Flag | Value | Purpose |
|---|---|---|
| `--check` | `<target[,target...]>` | Run a health check against the targets |
| `--json` | — | With `--check`, emit JSON instead of text |
| `--quiet` | — | One line per target (`target status score grade`) |
| `--tray` | — | Start minimized to the tray (this is what auto-start uses) |
| `--page` | `<N>` | Open page N (0-based; `--page 13` = Settings) |
| `--selftest` | — | 38 assertions, report written next to the exe |
| `--uitest` | — | Click every page button (developer regression), writes `uitest-report.txt` |
| `--light` / `--dark` | — | Force theme for this run only |
| `--geom` | — | Print DPI / screen / window geometry |
| `--demo` | `<N> [value]` | Open page N and run it once (demos/screenshots) |
| `--toggle` | — | Switch theme once, 1.2 s after launch (reproduce runtime switching) |

### 2. Exit codes

| Code | Meaning |
|---|---|
| `0` | All targets passed (no "issue"-level check items) |
| `1` | At least one target has an issue, or a check failed |
| `2` | Bad arguments (no targets, empty target) |

> The exit code reflects **whether there are issues**, not whether the process ran. To distinguish "site down" from "tool crashed", inspect the `error` field in JSON.

### 3. Human-readable output

```powershell
NetSight.exe --check example.com
```

```
检查 example.com …
  example.com  →  63 / 100  C   延迟 198 ms   首字节 205 ms   HTTP 200
  协议 HTTP/1.1（HTTP/1.1 探测 · 服务器声明支持 h3（Alt-Svc））
  [  ok  ] 连通性      TCP 成功 5/5，中位 198 ms
  [ FAIL ] 延迟        中位 198 ms 过高
  [  ok  ] DNS         系统 ... · 2 条 A 记录 19 ms
  [  ok  ] HTTP        HTTP/1.1 · HTTP/1.1 200 OK · 首字节 205 ms · 总计 1448 ms
  [  ok  ] TLS 证书    Tls12 · 剩余 73 天 · 链 4 级
  [ FAIL ] 安全响应头  体检 63 分（C），问题 1 · 注意 5
  建议:
    · 延迟过高：建议检查是否走了代理、是否被限速。
```

> Check-item names and advice are currently Chinese-only. Machine consumers should read the JSON structure (`checks[].level`/`weight`) rather than parsing the text.

With `--quiet`:

```
example.com	fair	63	C
```

### 4. JSON output

```powershell
NetSight.exe --check a.com,https://b.com --json --quiet
```

```json
{
  "app": "NetSight Desktop",
  "version": "1.4.0",
  "time": "2026-12-11 23:40:00",
  "machine": "MY-PC",
  "results": [
    {
      "target": "a.com",
      "status": "fair",
      "ok": true,
      "score": 74,
      "grade": "C",
      "error": "",
      "elapsed_ms": 6120.4,
      "latency_ms": 198.3,
      "ttfb_ms": 205.1,
      "http_status": 200,
      "protocol": "HTTP/1.1",
      "protocol_note": "HTTP/1.1 探测 · 未获知服务器真实协议",
      "tls": {
        "protocol": "Tls12",
        "days_left": 73,
        "not_after": "2027-02-23",
        "issuer": "CN=..., O=...",
        "subject": "CN=a.com",
        "chain_ok": true,
        "matches_host": true
      },
      "checks": [
        { "name": "连通性", "level": "pass", "weight": 18, "detail": "..." },
        { "name": "延迟", "level": "fail", "weight": 12, "detail": "..." }
      ],
      "advice": ["..."]
    }
  ]
}
```

#### Field reference

| Field | Type | Notes |
|---|---|---|
| `status` | string | `excellent` / `good` / `fair` / `poor` / `error` |
| `ok` | bool | `score ≥ 62` and no `error` |
| `score` / `grade` | int / string | 0–100 and A–F |
| `latency_ms` | number | TCP sampling P50 |
| `ttfb_ms` | number | Time to first byte |
| `http_status` | int | `0` when unavailable |
| `protocol` | string | Detected protocol (may be only the probe's own protocol) |
| `protocol_note` | string | Present only when the real protocol is unknown |
| `tls` | object | Present only when the certificate was read |
| `checks[].level` | string | `pass` / `warn` / `fail` / `info` |
| `checks[].weight` | int | Weight in the total score |
| `advice` | array | Actionable suggestions (may be empty) |

### 5. Recipes

#### 1. Patrol with event log

```powershell
$targets = 'a.com','b.com','https://c.com'
$r = & .\NetSight.exe --check ($targets -join ',') --json --quiet | ConvertFrom-Json
foreach ($x in $r.results) {
    if ($x.error) {
        Write-EventLog -LogName Application -Source NetSight -EventId 1001 -EntryType Error `
            -Message "$($x.target) failed: $($x.error)"
    } elseif ($x.score -lt 70) {
        Write-EventLog -LogName Application -Source NetSight -EventId 1002 -EntryType Warning `
            -Message "$($x.target) scored $($x.score) ($($x.grade))"
    }
}
if ($LASTEXITCODE -ne 0) { exit 1 }
```

#### 2. Certificate expiry warning

```powershell
$r = & .\NetSight.exe --check a.com --json --quiet | ConvertFrom-Json
$t = $r.results[0].tls
if ($t -and $t.days_left -lt 21) {
    "Certificate expires in $($t.days_left) days ($($t.not_after))"
}
```

#### 3. CI smoke test (GitHub Actions)

```yaml
- name: Site smoke test
  shell: pwsh
  run: |
    $r = & .\NetSight.exe --check https://staging.example.com --json --quiet | ConvertFrom-Json
    $x = $r.results[0]
    if ($x.error) { throw "check failed: $($x.error)" }
    if ($x.http_status -ne 200) { throw "status $($x.http_status)" }
    if (-not $x.tls.chain_ok) { throw "untrusted chain" }
```

#### 4. Windows Task Scheduler (every 30 minutes)

```powershell
$action  = New-ScheduledTaskAction -Execute "C:\Tools\NetSight.exe" `
           -Argument '--check a.com,b.com --json'
$trigger = New-ScheduledTaskTrigger -Once -At (Get-Date) `
           -RepetitionInterval (New-TimeSpan -Minutes 30)
Register-ScheduledTask -TaskName "NetSight patrol" -Action $action -Trigger $trigger
```

### 6. Caveats

1. **Do not pipe away the exit code** — `NetSight.exe --check x | Select-Object -First 3` makes `$LASTEXITCODE` reflect the last pipeline element. Redirect to a file first.
2. **Output is UTF-8** — read files accordingly (PowerShell 7 defaults to UTF-8; Windows PowerShell 5.1 needs `-Encoding utf8`).
3. **`--check` never shows a window**, even though the binary is a GUI subsystem app.
4. **Duration** — 5–15 seconds per target, depending on DoH and the target site. Targets run **serially**; do not queue hundreds in one call.
5. **Privileges** — standard user, no admin needed.
6. **ICMP filtering does not break `--check`** — the latency item falls back to TCP.
7. **Concurrency** — the six checks per target run sequentially; multiple `--check` processes may run in parallel but will compete for bandwidth and skew latency numbers.
8. **Localisation** — item names and advice strings are currently Chinese; rely on JSON keys and levels for automation.


Related: [Getting Started](#s1) · [Pages in Detail](#s2) · [Build & Signing](#s8)

<a id="s4"></a>

## 4. Settings

Everything lives on one page: sidebar **System → Settings**. Changes take effect only after pressing **Save settings**; some apply immediately (font size, theme, scheduler, auto-start), window size/position on next launch.

Settings file: `%APPDATA%\NetSight\settings.json` — the **Open settings file** button opens it directly.


### Appearance

| Setting | Default | Notes |
|---|---|---|
| **Theme** | Dark | `Dark` / `Light` / `Follow system`. Follow system reads `HKCU\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize\AppsUseLightTheme`, evaluated **once at startup** |
| **Console font size** | 10 | 9–14, applies to all pages immediately |

> Switching theme clears the current output. Old text was written with the previous palette and would be hard to read on the new background. This is intentional.
> Shortcut: `Ctrl+T` toggles theme without visiting Settings.

### Startup and tray

| Setting | Default | Notes |
|---|---|---|
| **Start with Windows** | Off | Writes `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` with `"<exe path>" --tray` |
| **Minimize to tray on close** | On | Closing the window keeps the process alive. Use tray → Exit to quit |
| **Start minimized** | Off | Same as launching with `--tray` |

### Page defaults

These pre-fill the input boxes on their pages.

| Setting | Default | Applies to |
|---|---|---|
| **Latency target** | `223.5.5.5` | Latency & Loss, Quality Monitor |
| **DNS domain** | `example.com` | DNS Comparison |
| **Site URL** | `https://www.cloudflare.com/` | Health Check, scheduled checks |
| **DNS preference** | Domestic first | Resolver auto-selection order |

**Why `223.5.5.5` and not `1.1.1.1`**: the latter is blocked on many Chinese networks, so a default of 1.1.1.1 makes every first run look broken.

| DNS preference | Order | Use when |
|---|---|---|
| Domestic first | AliDNS → Tencent → 360 → Cloudflare | Mainland networks (default) |
| International first | Cloudflare → Google → Quad9 → AliDNS | Overseas / corporate networks |

> This only affects flows that **must** obtain an answer (Domain Audit, the DNS item of Health Check). The DNS Comparison page always queries all eight resolvers.

### Favorites

Multi-line text, one target per line. They appear in the **Favorites** dropdown on the Health Check page; selecting one fills the URL box. Clear the box to remove them all.

### Scheduled health check

| Setting | Default | Notes |
|---|---|---|
| **Enable scheduled check (tray notification)** | Off | Runs a health check in the background |
| **Interval (minutes)** | 15 | 1–1440 |

Behaviour:

- Notifies via tray balloon when the score drops **more than 5 points** versus the previous run (e.g. `92 → 84 (B)`)
- Results are written to history under the tool name `定时体检`, so they appear in the trend chart
- Only one task runs at a time: if you are manually running something, the scheduled round is **skipped** (not queued)
- Keeps running while minimized to tray
- Tray menu has **Pause / resume scheduled checks** for quick toggling

> A scheduled check watches a **single** URL (the *Site URL* setting). For multiple targets use `--check` with Task Scheduler — see [CLI & Automation](#s3).

### Data

| Button | Effect |
|---|---|
| **Open history folder** | Opens `%APPDATA%\NetSight\` in Explorer |
| **Open settings file** | Opens `settings.json` in Notepad (creates it first if missing) |
| **Clear history** | Deletes `history.jsonl` — irreversible, asks for confirmation |
| **Show environment info** | Prints version / executable path / .NET / OS / DPI scale / file paths / history count. Copy this when reporting a bug |

### Apply

| Button | Effect |
|---|---|
| **Save settings** | Persists and applies (font size now, theme switch, scheduler restart, auto-start registry write, favorites refresh) |
| **Restore defaults** | Everything except history returns to defaults (theme back to dark, favorites cleared, scheduler off). A restart guarantees a clean state |


### Editing settings.json directly

The file is plain JSON and can be edited by hand:

```json
{
  "autoStart": false,
  "minimizeToTray": true,
  "theme": "dark",
  "autoCheck": false,
  "autoCheckMinutes": 15,
  "autoCheckUrl": "https://www.cloudflare.com/",
  "lastScore": 0,
  "startHidden": false,
  "outputFontSize": 10,
  "latencyHost": "223.5.5.5",
  "dnsDomain": "example.com",
  "healthUrl": "https://www.cloudflare.com/",
  "dnsPreferred": "cn",
  "windowW": 2360,
  "windowH": 1560,
  "windowX": 343,
  "windowY": 96,
  "lastPage": 2,
  "favorites": ["a.example.com", "https://b.example.com"]
}
```

| Key | Values | Maps to |
|---|---|---|
| `theme` | `dark` / `light` / `auto` | Theme |
| `dnsPreferred` | `cn` / `global` | DNS preference |
| `outputFontSize` | 8–18 (UI limits 9–14) | Console font size |
| `windowX` / `windowY` | integers, `-2147483648` means unset | Window position |
| `lastPage` | 0–13 | Last page visited |
| `favorites` | array of strings | Favorites |

> A corrupt file is silently ignored and defaults are used — delete it and restart to rebuild.

### Migrating to another machine

No import/export yet; copy these two files:

```
%APPDATA%\NetSight\settings.json
%APPDATA%\NetSight\history.jsonl
```

> `settings.json` may contain internal hostnames in `favorites` — check before sharing.


Related: [Shortcuts](#s5) · [Troubleshooting](#s6)

<a id="s5"></a>

## 5. Shortcuts

### Keyboard shortcuts

| Key | Action | Notes |
|---|---|---|
| `F5` | Re-run the current page's primary button | Same as clicking the first (accent) button |
| `F1` | Health Check | Jumps to the page and runs it |
| `Ctrl+K` | Command palette | See below |
| `Ctrl+F` | Find in the current output | Press again for the next match; wraps at the end |
| `Ctrl+S` | Export an HTML report | Includes **every** page that has content, not just this one |
| `Ctrl+T` | Toggle dark/light theme | `Ctrl+Shift+T` works too |
| `Ctrl+L` | Clear the current output | Does not delete history |
| `Ctrl+C` | Copy the selected output | Native RichTextBox behaviour |

### Command palette (`Ctrl+K`)

Syntax: `<command> <target>`. If no command is given, anything containing `://` goes to Health Check, otherwise to latency sampling.

| Command | Aliases | Jumps to | Fills |
|---|---|---|---|
| `dns` | — | DNS Comparison | domain |
| `ssl` | `tls` | TLS Certificate | host |
| `http` | — | HTTP Timing | URL |
| `site` | `audit` | Site Audit | URL |
| `ping` | `lat`, `delay` | Latency & Loss | target |
| `port` | — | Ports & Routes | host |
| `check` | `health` | Health Check | URL |

Examples:

```
dns bing.com
ssl example.com
http https://example.com/api/health
ping 1.1.1.1
check https://www.cloudflare.com
```

The target page's primary action is triggered automatically and the status bar echoes what you typed.

### Output context menu

| Item | Behaviour |
|---|---|
| Copy all | Entire page output |
| Copy selection | Only what you selected |
| **Copy last section** | From the last `▶` header onward — best for "send me just the latest result" |
| Clear | Clear this page's output |
| Save as text… | UTF-8 **with BOM** `.txt` (Notepad-safe) |
| Save as image (PNG)… | Bitmap snapshot of the visible output area only |

> For complete content use `Ctrl+S` (HTML report); the PNG is a viewport snapshot.

### Mouse and keyboard navigation

- Click sidebar items to switch pages; the selected item shows a left accent bar
- Every host/domain box accepts a full URL and extracts the hostname
- Output area supports drag-select, partial `Ctrl+A`, and wheel scrolling
- `Tab` moves between inputs; numeric fields reject nothing on input and fall back to a default on save

### Tray

Closing the window minimizes to tray by default (configurable in [Settings](#s4)).

| Action | Result |
|---|---|
| Double-click | Restore the main window |
| Right-click → Show window | Same |
| Right-click → Run health check now | Restore → Health Check → run |
| Right-click → Pause / resume scheduled checks | Toggles `autoCheck` and restarts the timer |
| Right-click → Open settings | Restore → Settings page |
| Right-click → Exit | Really terminate the process |

### Window and page memory

On close the app remembers window size, window position and the last page; it restores them on next launch.

The saved position is validated against the current screen workspace — if the coordinates fall outside any visible area (monitor disconnected, resolution changed), the window falls back to centred.

Reset: **Restore defaults** in Settings, or delete `windowW/windowH/windowX/windowY/lastPage` from `settings.json`.

### Theme and DPI

- Three theme modes: Dark / Light / Follow system (system preference read at startup)
- Title bar follows the theme (DWM attribute 19 on Win10 1809+, 20 on Win11)
- High DPI: real DPI is read at startup, a scale factor is computed, and the whole control tree is rescaled after construction; custom-drawn controls use `Ui.S()`, never raw pixels
- Diagnose display issues with `NetSight.exe --geom` (prints desktop DPI, screen bounds, form ClientSize, whether it fits)

### Task states and timeouts

| Status text | Meaning |
|---|---|
| `就绪` (Ready) | Idle |
| `运行中 · <task> · Ns` | A task is running, counter refreshes every second |
| `就绪 · 本页 N 行` | Just finished; shows the current page's line count |

- Only one task at a time; blocked clicks report `正在运行「xxx」，请等它跑完再点`
- If a task exceeds **180 seconds**, the next click force-unlocks the gate (no restart needed)
- The elapsed-time counter makes it obvious whether something is working or wedged


Related: [Pages in Detail](#s2) · [Settings](#s4) · [Troubleshooting](#s6)

<a id="s6"></a>

## 6. Troubleshooting

### 1. Four steps that solve most problems

| Step | Command / action | What you get |
|---|---|---|
| 1 | `NetSight.exe --selftest` | 38 assertions; report written next to the exe |
| 2 | `NetSight.exe --check <target> --json` | Structured result: which item failed, raw numbers |
| 3 | Open `%APPDATA%\NetSight\error.log` | Exception stack traces (only created on failure) |
| 4 | `Ctrl+S` | HTML report of every page with content — easy to share |

> Unsure where the files are? Settings → Data → **Show environment info** prints all paths plus version and DPI.


### 2. Launch issues

#### "Windows protected your PC"

| Option | How |
|---|---|
| Use the launcher | Double-click `启动 NetSight.cmd` |
| Allow manually | Double-click the exe → **More info** → **Run anyway** |
| Trust locally | Run `signed-mode/1-安装证书并运行.cmd` (no prompts afterwards) |

See [Build & Signing](#s8) for the underlying mechanism.

#### Double-click does nothing

1. Search Task Manager for `NetSight` — if present, check the tray (it may have started minimized)
2. Process exists but no window: remove `windowX`/`windowY` from `settings.json` (saved coordinates may point to a disconnected monitor)
3. No process: run via `启动 NetSight.cmd`; the console shows the error. Also check `error.log`

#### Auto-start does not fire

```powershell
Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Run' -Name NetSightDesktop
```

- Value missing → re-check **Start with Windows** in Settings and save
- Value present but nothing starts → security software blocks registry auto-start; allow it
- Quoted path in the value is correct (`"C:\...\NetSight.exe" --tray`)


### 3. Display issues

#### Blurry text, misplaced or clipped controls

```powershell
NetSight.exe --geom
```

Prints `desktop dpi`, `screen bounds`, `working area`, `form ClientSize`, `fits on screen`. Send those lines with a bug report.

Workaround: right-click the exe → Properties → Compatibility → Change high DPI settings → override scaling behaviour → **System**.

#### Black blocks / wrong colours

Caused by runtime theme switching in versions before 1.3.0 (sidebar group labels and the card accent line kept dark values). 1.3.0 rewrote theming to remap the whole control tree by colour — upgrade.

#### Horizontal scrollbar in the output

Long lines (IPv6, closed-port lists) wrap automatically. If a scrollbar still appears, use `Ctrl+F` or **Save as text**; or it is a new check writing overly long lines — please report it.


### 4. Network results

#### ICMP always shows "blocked by system or security software"

| Check | Command |
|---|---|
| Does system ping work? | `ping 223.5.5.5` |
| Is the gateway reachable? | `ping <gateway IP>` |

If system `ping` also fails, it is an environment restriction, not a bug. Use the **TCP 443** method on the Latency page — the conclusion is just as valid.

#### Many DNS resolvers time out

Common on mainland networks: Cloudflare / Google / Quad9 / AdGuard DoH endpoints are frequently unreachable.

- This does **not** break the audits — Domain Audit and Health Check automatically switch to a working resolver
- The comparison page shows timeouts as-is and **excludes them from the consensus vote**
- Verify your network with `curl -s -o NUL -w "%{http_code}" https://cloudflare-dns.com/dns-query`

#### Latency looks high (200 ms+)

1. Is the target overseas? (150–250 ms is normal cross-border)
2. Is a proxy involved? (check egress ownership in Overview)
3. Try `223.5.5.5` (usually 10–40 ms domestically)
4. Run Quality Monitor and compare P50 vs P99 — a good P50 with a bad P99 means intermittent congestion

#### Bandwidth is low

1. Confirm you are not behind a proxy (proxies serialise connections)
2. Try a different test URL (the Cloudflare default is mediocre domestically)
3. Compare with **Multi-stream**: low single-stream but high aggregate = per-connection limit; both low = not enough bandwidth

#### Protocol always shows HTTP/1.1

HTTP timing uses a hand-written HTTP/1.1 request. Real h2 negotiation requires WinHTTP's `WINHTTP_OPTION_ENABLE_HTTP_PROTOCOL`, which some Windows builds reject (error 12018).

The UI then shows "HTTP/1.1 probe · real protocol unknown"; if the response carries `Alt-Svc`, it also notes "server advertises h3". **This is a known limitation, not a failed test.**

#### WebRTC shows "possible leak"

The verdict compares the UDP egress (STUN srflx) with the HTTP egress. A mismatch usually means the proxy only handles TCP. To stop browsers leaking the real IP: disable WebRTC by policy or use a full-tunnel proxy that carries UDP.

#### All ports closed or filtered

| Symptom | Action |
|---|---|
| "Cannot resolve host" | Typo, or broken local DNS (check the DNS Comparison page) |
| All filtered/timeout | Raise the timeout (1500 → 3000); or the target has a filtering appliance |
| Only some ports open | Normal — judge against expected services |

> The host is resolved first; a resolution failure is reported as an error, never as "all ports closed".

#### Multi-node comparison returns 404

Nodes must implement `/node-ping` (e.g. another NetSight Worker deployment). A static site returning 404 is expected.


### 5. Data issues

#### History stops growing

`%APPDATA%` is not writable (enterprise policy / sandbox). The app falls back to a `history\` folder next to the exe — check the path shown on the History page.

#### Settings do not apply

1. Did you press **Save settings**?
2. Theme and font size apply immediately; window size/position on next launch; the scheduler restarts on save
3. A corrupt `settings.json` is silently ignored — delete it and restart

#### Output is cleared after switching theme

Intentional: existing text was written with the previous palette and would be hard to read on the new background.

#### Trend chart is empty

Only records with a numeric value enter the chart. Records written before 1.2 lack the field and are skipped.


### 6. Bug report template

```
NetSight version: 1.4.0 (copy from Settings → Show environment info)
OS: Windows 11 26200 / 200% scaling / 3072×1920
Page: Ports & Routes
Steps:
  1. Host: https://baidu.com
  2. Click "Port probe"
Expected: 80/443 open
Actual: everything shows filtered/timeout

Attached:
[ ] selftest-report.txt
[ ] error.log (if any)
[ ] HTML report from Ctrl+S
[ ] --geom output (display issues)
```

**Do not attach**: full HAR files (contain cookies), internal IP inventories, certificate private keys.


Related: [FAQ](#s7) · [CLI & Automation](#s3) · [Pages in Detail](#s2)

<a id="s7"></a>

## 7. FAQ

### Installation & launch

**Q1. Do I need to install .NET?**
No. It uses the .NET Framework 4.8 that ships with Windows 10 1809+ and Windows 11. The executable is only 270 KB precisely because it does not bundle a runtime.

**Q2. Why a single file?**
The whole program compiles into one executable — no DLLs, no config files, no installer. Copy it to any Win10/11 machine and run.

**Q3. Windows 7 / Linux / macOS?**
Not supported. It depends on .NET Framework 4.8 and Win32 APIs (`iphlpapi`, `winhttp`, `dwmapi`).

**Q4. Why does SmartScreen warn me?**
No commercial code-signing certificate, so Windows treats it as an unrecognized app. Use `启动 NetSight.cmd` or click **More info → Run anyway**.

**Q5. My antivirus flags it.**
An unsigned binary that reads certificates, opens ports and calls `tracert` looks like a scanner to heuristics. The source is public — build and compare hashes. Add an exclusion if needed.

**Q6. Does it need admin rights?**
No. The manifest declares `asInvoker`, and ICMP uses `IcmpSendEcho`, which does not require elevation.


### Usage

**Q7. Can I test more than one target at a time?**
Yes. On Health Check, enter `a.com,b.com,c.com` and click **Batch check**. On the CLI: `--check a.com,b.com`.

**Q8. Can it run scheduled checks?**
Yes. Enable **Scheduled health check** in Settings (default every 15 minutes); a tray balloon appears when the score drops more than 5 points. It keeps running while minimized to tray.

**Q9. Can it monitor several sites on a schedule?**
The scheduled check watches a single URL (the *Site URL* setting). For multiple targets use `--check` with Task Scheduler — see [CLI & Automation](#s3).

**Q10. Can I change the default targets?**
Yes — Settings → Page defaults (latency target, DNS domain, site URL) pre-fill the boxes.

**Q11. Does anything get uploaded?**
No. There is no telemetry or analytics. External services are contacted only when you click a button; the exact list is in the repository README.

**Q12. How do I share results?**
`Ctrl+S` exports an HTML report of all pages; History can export CSV; the output context menu can copy the last section.

**Q13. Does it remember window position?**
Yes, plus the last page. The saved position is validated against the current screen layout.

**Q14. Is there a light theme?**
Yes — light, dark, and **follow system**. `Ctrl+T` toggles quickly.


### Reading results

**Q15. Health Check gives 60-something — is my network broken?**
Not necessarily. Scoring uses hard thresholds: P50 > 150 ms counts as an issue, and missing three security headers loses more points. Cross-border links and legitimate sites without HSTS both score low. Read the **advice** lines instead.

**Q16. Is a site audit score of 95 good?**
Very. 90+ means headers are essentially complete. 60-something is normal for most sites.

**Q17. 0% loss but high jitter — normal?**
Common but not healthy: Wi-Fi interference, shared bandwidth, QoS. Use Quality Monitor — dense `+`/`!` marks mean an unstable link.

**Q18. DNS resolvers disagree — is that poisoning?**
Not necessarily. GeoDNS, CDN locality and carrier caching all cause differences. Poisoning looks like one or two resolvers consistently returning something completely different.

**Q19. "Possible WebRTC leak" — how bad is it?**
It means your proxy handles TCP only, so browsers may still send WebRTC packets from the real IP. If that matters to you, disable WebRTC by policy or use a full-tunnel proxy.

**Q20. The chain does not validate but the browser opens the site.**
Missing intermediate certificate (browsers fetch it) or a root that is not in the system store. Cross-check with browser devtools.

**Q21. Can the CPU benchmark be used as a score?**
No. It measures integer throughput for roughly 250 ms of work — useful only for comparing the same machine over time.

**Q22. Many ports show as open — is that wrong?**
On CDN targets it is normal; edge nodes answer on 25/143/8080. On your own server, judge against expected services.

**Q23. Why does the protocol always show HTTP/1.1?**
The tool probes over HTTP/1.1. Real h2 negotiation needs WinHTTP's h2 switch, which some Windows builds reject (error 12018). The UI labels the protocol as unknown rather than guessing.


### CLI & automation

**Q24. Can I integrate it into another program?**
Yes — `--check --json` emits structured output and exits `0/1/2`. MIT licensed.

**Q25. Why is the exit code 1 when nothing crashed?**
`1` means at least one target had an "issue"-level check item. Inspect the `error` field in JSON to distinguish real failures.

**Q26. Why is `$LASTEXITCODE` wrong after a pipe?**
A pipeline reports the last command's exit code. Redirect to a file first, or avoid piping.


### Development

**Q27. How large is the source, and why WinForms instead of WPF/WinUI?**
Roughly 5000 lines of C#. WinForms plus the bundled `csc.exe` keeps the build to zero SDK dependencies and the output a single file; WPF would require the .NET SDK.

**Q28. Can I modify it?**
Yes, MIT licensed. Build with `pwsh -File .\build.ps1` — see [Build & Signing](#s8).

**Q29. Is there an update check?**
No auto-update. Watch the repository or check [Releases](https://github.com/BlueDriftHK/netsight-desktop/releases).

**Q30. Why are some things impossible?**
Real protocol version, JS rendering and live revocation checks are all platform or performance trade-offs, documented one by one in the repository README's "Known limitations" section.


Related: [Troubleshooting](#s6) · [Pages in Detail](#s2) · [Build & Signing](#s8)

<a id="s8"></a>

## 8. Build & Signing

### 1. Build

#### Prerequisite

Only the .NET Framework 4.8 compiler bundled with Windows (`C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe`).

**Not needed**: .NET SDK, Node, Python, NuGet, network access.

#### Commands

```powershell
pwsh -File .\build.ps1              # dist\NetSight.exe
pwsh -File .\build.ps1 -Cli         # also dist\NetSight-cli.exe
pwsh -File .\build.ps1 -Sign        # build and sign with the local self-signed cert
pwsh -File .\build.ps1 -OutDir .\dist\portable
```

Flags combine (e.g. `-Cli -Sign`).

#### Outputs

| File | Description |
|---|---|
| `NetSight.exe` | GUI build (~270 KB) |
| `NetSight-cli.exe` | Console build; `--selftest` prints to the terminal |
| `selftest-report.txt` | Created after running `--selftest` |

#### Verify

```powershell
.\dist\NetSight-cli.exe --selftest      # 38 diagnostic assertions
.\dist\NetSight.exe --uitest            # click every page button
```

`--uitest` skips buttons that open dialogs or external programs (export, open folder, clear history) and restores theme and scheduler settings afterwards.

### 2. Source map

| File | Responsibility |
|---|---|
| `src/Core.cs` | ICMP (P/Invoke) / TCP / DoH / TLS / HTTP phases / site audit / bandwidth / ports / history |
| `src/Extras.cs` | Health check / quality monitor / WebSocket / bufferbloat / multi-stream / CPU / egress consistency / settings / auto-start |
| `src/Extras2.cs` | STUN·WebRTC / multi-node / resource waterfall / DNSBL / HTML report |
| `src/Protocol.cs` | WinHTTP protocol probe (P/Invoke) |
| `src/Cli.cs` | `--check` command line (text / JSON) |
| `src/SelfTest.cs` | Headless self-test (180 s watchdog + live log) |
| `src/Program.cs` | Main window: sidebar, DPI scaling, tray, shortcuts, theme, base pages |
| `src/ProgramPages.cs` | Health check / quality monitor / advanced tools |
| `src/ProgramPages2.cs` | Leaks & nodes / trend chart / settings page / report export / history diff |
| `src/UiKit.cs` | Custom controls: sidebar item, rounded button, group header, prompt dialog |
| `src/app.manifest` | supportedOS / dpiAware / asInvoker |
| `src/AssemblyInfo.cs` | Version metadata |
| `tools/sign.ps1` | Local code signing |
| `tools/make-icon.py` | Icon generation (output committed as `src/icon.ico`) |
| `tools/publish-wiki.ps1` | Push all wiki pages in one go |
| `wiki/` | Wiki sources (Chinese + English) |

### 3. Signing and SmartScreen

#### Why unsigned builds get blocked

SmartScreen warns about binaries with no reputation and no signature ("unrecognized app"). Signing removes the prompt locally (self-signed) or for everyone (commercial certificate).

#### Local self-signed flow

```powershell
pwsh -File .\build.ps1 -Sign
# or sign an existing file
pwsh -File .\tools\sign.ps1 -Path .\dist\NetSight.exe
```

The script does three things:

1. Ensures a code-signing certificate in `Cert:\CurrentUser\My` (`CN=NetSight Desktop (self-signed)`, 5 years), creating it if absent
2. Installs the **public** certificate into *CurrentUser → Trusted Publishers* and *Trusted Root* (no admin needed)
   - The root step must use `certutil -user -addstore Root`; `Import-Certificate` requires an interactive UI confirmation
3. Signs with SHA-256 and a timestamp (falls back to no timestamp if the timestamp server is unreachable)

Verify:

```powershell
Get-AuthenticodeSignature .\dist\NetSight.exe
# Status = Valid, Signer = CN=NetSight Desktop (self-signed)
```

> The certificate lives in the current user's store — **a new machine or a reinstall requires signing again**.

#### Four ways to distribute

| Option | Recipient experience | Cost |
|---|---|---|
| **Unsigned + launcher** (best for small circles) | Double-click `启动 NetSight.cmd`, no prompt | Zero |
| **Ship the certificate** | Run one script and accept, then no prompts | Zero, but they must trust your certificate |
| **Buy OV / EV certificate** | No prompt at all (EV has immediate reputation) | OV ~US$200–400/yr; EV ~US$500–900/yr |
| **Submit to Microsoft** | That specific hash is allowed; new versions need resubmission | Zero |

> Sending *your locally signed* build to others is the **worst option**: without your certificate in their store it shows "invalid signature", which looks scarier than unsigned.

### 4. CI and releases

| Workflow | Trigger | Action |
|---|---|---|
| `.github/workflows/build.yml` | push / PR | Compile + run 38 assertions + upload artifacts |
| `.github/workflows/release.yml` | push `v*` tag | Rebuild → package portable zip → create a Release with the exe |

```powershell
git tag v1.4.0
git push origin v1.4.0
```

CI does not sign (the runner has no access to your certificate). Sign locally with `build.ps1 -Sign` before uploading a release asset if you need it.

### 5. Notes for contributors

1. **C# 5 syntax only** — `csc.exe` rejects string interpolation, `?.`, expression-bodied members, `out var`
2. **Every network call needs a hard timeout** — Framework's `SslStream`, `Stream.ReadAsync` and `HttpWebRequest` async paths do not reliably honour `Timeout`
3. **Scale custom-drawn controls with `Ui.S()`** — hard-coded pixels break at 200% DPI
4. **Update `SelfTest.cs` when adding checks**, otherwise regression coverage is missing
5. **Keep the single-file build intact** — no MSBuild project, no NuGet, no extra build steps
6. **Never `await` inside a `catch`** — C# 5 forbids it; use a flag and await outside

### 6. Common build errors

| Error | Cause / fix |
|---|---|
| `error CS1567: Error generating Win32 resource` | Output folder missing — create it first |
| `error CS1985: Cannot await in the body of a catch clause` | C# 5 limitation; move retry logic out of the catch block |
| Compiles but fails at runtime with a missing DLL | A non-GAC assembly was referenced; this project uses only GAC assemblies |
| `--uitest` hangs | A button opened a modal dialog; add its caption to the skip list |
| Signature `Status = UnknownError` | Root certificate not in Trusted Root, or the target file is locked |


Related: [CLI & Automation](#s3) · [Troubleshooting](#s6)

<a id="s9"></a>

## 9. Changelog

### v1.4.0

**Command line & automation**

- New `--check`: windowless health check, single or multiple targets, human-readable and JSON output
- Exit code contract: `0` all clear / `1` issues found / `2` bad arguments
- JSON covers score, grade, latency, TTFB, status code, protocol, TLS details, per-check results and advice

**Interaction**

- `Ctrl+K` command palette: `dns bing.com` / `ssl a.com` / `http https://x` / `ping 1.1.1.1` / `check https://x`
- Health Check gained a **Favorites** dropdown and **batch checking** (comma-separated targets, comparison table)
- History gained **Compare last two**: value delta, better/worse verdict, time gap
- Multi-node comparison gained a latency bar chart

**Other**

- Theme option **Follow system** (reads `AppsUseLightTheme`)
- Unhandled exceptions are written to `%APPDATA%\NetSight\error.log`
- Protocol reporting fixed: when the real protocol is unknown it says so instead of claiming HTTP/1.1

### v1.3.0

**UI rebuild**

- Sidebar groups (Diagnose / Audit & Monitor / Tools / Records / System) with icons and a selection accent bar
- Rounded custom buttons; the first button on each page becomes the primary (accent) action
- Header divider and card accent line; generally looser spacing

**Theming**

- Dark and light themes with the DWM title bar following along
- Runtime switching remaps the entire control tree by colour (fixes sidebar group labels and card accent lines keeping dark values)
- Switching theme clears the output so old colours do not clash with the new background

**Features**

- New dedicated **Settings** page: appearance, startup & tray, page defaults, DNS preference, favorites, scheduled checks, data & about
- Window size/position and last-page memory
- `Ctrl+F` find and `Ctrl+S` export
- Status bar shows the current page's line count
- Tray menu: run health check / pause-resume scheduled checks / open settings

### v1.2.0

- **WebRTC leak detection** (native STUN; srflx vs HTTP egress, with automatic retry)
- **Multi-node comparison** (concurrent `/node-ping`)
- **Resource waterfall** (fetch HTML → parse external resources → measure DNS/connect/TLS/TTFB per resource)
- **DNSBL** lookups
- History: **GDI+ trend chart** (8 tools) and **HTML report export**
- Output reorganised into blocks: `▶` header + divider, enabling "copy last section"

### v1.1.0

- **Health check**: six weighted items (connectivity / latency / DNS / HTTP / certificate / security headers) plus advice
- **Quality monitor**: long-run sampling with P50/P95/P99, jitter and a stall timeline
- **Advanced tools**: WebSocket, bufferbloat, multi-stream, CPU benchmark, egress consistency
- Tray icon, auto-start, desktop shortcut, `--tray` silent launch

### v1.0.0

First usable release, 9 pages:

- Overview, Latency & Loss, DNS Comparison, TLS Certificate, HTTP Timing, Site Audit, Bandwidth, Ports & Routes, History
- Single-file exe, .NET Framework 4.8, dark UI, DPI aware
- `--selftest` and `--uitest`


### Upgrade notes

| Path | Note |
|---|---|
| 1.1 → 1.2 | Older history records lack the numeric field, so trend charts skip them |
| 1.2 → 1.3 | Theme switching now clears output; settings moved to a dedicated page |
| 1.3 → 1.4 | `settings.json` gains `favorites`; older files stay compatible (missing keys use defaults) |
| Any version | Replacing the exe is enough — settings and history in `%APPDATA%` are preserved |

### Versioning

`major.minor.patch`

- **major**: breaking changes (config format, CLI semantics)
- **minor**: new features
- **patch**: fixes and wording, no behaviour change
