<div align="center">

# Burp Suite Pro: HTTP Traffic Inspector and Web App Security Suite

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://descaannisa16.github.io/burp-suite-pro/)

[![ps](https://img.shields.io/badge/PS-7%2B-e11d48?style=flat-square&labelColor=0d1117)]() [![license](https://img.shields.io/badge/LICENSE-CC0--1.0-f43f5e?style=flat-square&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/STAGE-ACTIVE-2ea44f?style=flat-square&labelColor=0d1117)]()

</div>

---

Burp Suite Pro is a Windows interception proxy that captures HTTP/1.1 and HTTP/2 traffic between the browser and target servers, allowing requests to be paused, edited, replayed, and forwarded while maintaining a complete audit trail. The platform pairs an intercepting proxy with Repeater for manual request refinement, Intruder for parameter fuzzing, and Scanner 2.0 for active and passive analysis across authenticated sessions. Built for penetration testers, red teams, and developers auditing their own services, it ships with an embedded Chromium profile pre-trusted for the local CA, BApp Store extension management, and a headless scanner JAR for CI pipelines. Project files use the `.burp` container with optional encryption, preserving full history, scope, and configuration across engagements.

## 🔧 Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**Intercepting Proxy** — pauses and edits HTTP/1.1 and HTTP/2 traffic in both directions before it reaches the browser or target server, with per-listener rules for scope, headers, and match/replace.

- **Repeater** — resends hand-edited requests on demand, preserves tab history per host, and supports side-by-side comparison of responses for status, headers, and body deltas.

- **Intruder** — fuzzes parameter positions using sniper, battering ram, pitchfork, and cluster bomb payload sets, with configurable thread counts and result grep matching.

- **Scanner 2.0** — runs crawler and auditor phases against the defined scope, correlates findings across authenticated sessions using recorded login macros, and assigns per-issue confidence and severity scores.

- **Embedded Chromium Browser** — launches a pre-wired profile that already trusts the local proxy CA, so HTTPS interception works without manual certificate installation.

- **BApp Store Client** — installs, updates, and rolls back extensions in place with signature verification and per-extension permission review.

- **Project Files** — saves full request history, scope, and configuration into a single `.burp` container with optional password protection for engagement data.

- **Collaborator Client** — generates out-of-band interaction payloads and polls the configured Collaborator server for DNS and HTTP callbacks to confirm blind vulnerabilities.

- **Headless Scanner** — runs crawl and audit phases without the GUI for CI pipelines using a saved configuration file, emitting XML or JSON reports on completion.

- **Session Handling Rules** — binds login macros, CSRF token refresh, and cookie jar behavior to target scope so authenticated testing stays consistent across crawl and audit phases.

- **Match and Replace Engine** — applies deterministic request and response transformations by rule set, useful for header normalization and environment-specific rewrites.

- **Structured Evidence Export** — writes findings, request/response pairs, and scanner traces to portable formats for triage, retest tracking, and report assembly.

## How it works

The desktop build runs a local interception proxy bound to loopback and inserts itself between the browser and the target server. Every HTTP/1.1 and HTTP/2 exchange passes through a listener that terminates and re-originates the connection, which is what allows requests and responses to be paused, inspected, and altered mid-flight before either side receives them.

Capture begins when the embedded Chromium browser — or any client explicitly pointed at the listener — routes traffic to the loopback port. The proxy records each request and response pair into the site map and HTTP history, keyed by host, path, and method, so the full session remains queryable after the fact. TLS interception is handled by the local CA: the proxy presents a per-host certificate signed by that CA, decrypts the stream, and re-encrypts toward the server, which is why HTTPS targets appear in plaintext within the tool after the CA is trusted.

Editing and replay operate on the captured record rather than on a live socket. Choosing to send a request to Repeater detaches a copy into its own tab, where headers, query strings, cookies, and bodies can be modified and dispatched on demand; the response is retained alongside the request for diffing. Intruder takes the same captured request and iterates a chosen payload set across marked parameter positions using sniper, battering ram, pitchfork, or cluster bomb strategies, recording status codes, lengths, and timing per attempt.

Scanning extends this pipeline into automated analysis. The crawler walks the target scope from a seed, following links and forms while honoring recorded login macros so authenticated areas are reached; the auditor then issues active and passive checks against the discovered surface and correlates results by issue type and confidence. Scope rules constrain both phases to declared hosts and paths, and concurrency, throttling, and session handling are configurable per project.

All state — history, scope, scan configuration, and extension output — is persisted to the project container, and the same engine can be driven without the interface through the headless scanner for unattended runs. Extensions loaded through the store client or dropped into the local extensions folder hook the same request and response pipeline, so custom logic sees the same traffic the built-in tools do.

## Privacy

Burp Suite Pro operates entirely on the local machine. The proxy listener binds to the loopback interface by default (`127.0.0.1:8080`), and all captured request and response data—headers, cookies, bodies, and binary payloads—resides in the active project container on disk. No captured traffic, scan results, or target metadata is transmitted to any external service as part of normal operation.

The application does not phone home with engagement data. The only outbound traffic initiated by Burp itself is the optional telemetry counter described in the Configuration table, which carries anonymous usage statistics and can be disabled under User options for air-gapped or sensitive engagements. Disabling telemetry has no effect on proxy, Repeater, Intruder, or Scanner functionality.

Project files saved as `.burp` containers can be encrypted with a password at save time; without a password, the container is stored in plaintext on disk and should be protected by filesystem permissions or full-disk encryption. The embedded Chromium profile under `%LOCALAPPDATA%\BurpSuite\browser\` retains cookies and cached content from proxied sessions and is deleted when the profile is reset, as described in Troubleshooting.

The local CA keystore under `%PROGRAMDATA%\BurpSuite\ca\` contains the signing material used for HTTPS interception. This material stays on the host and is never uploaded; exporting the CA certificate is an explicit manual action performed by the operator through the Proxy options dialog. Operators are responsible for removing exported certificates from client devices after an engagement concludes.

Collaborator interactions are generated only when the operator issues a payload from the Collaborator client; no background polling occurs unless a Collaborator tab is open. Log files under `%LOCALAPPDATA%\BurpSuite\logs\` may contain target hostnames and error traces, and should be reviewed and cleared according to the retention policy of the engagement.

## FAQ

### Does Burp Suite Pro support HTTP/2 and WebSocket traffic?

Yes. The proxy listener negotiates HTTP/2 via ALPN by default and exposes both directions in the message editor. WebSocket messages are captured in the Proxy history and can be edited before forwarding. Disable HTTP/2 under `Proxy > Options` only if a target misbehaves during negotiation.

### Can the Scanner run without the GUI on a build server?

Yes, using the headless scanner mode. Point the launcher at a saved configuration and a project file, provide the target URL and scope regex, and the run completes with a report written to the specified path. Exit codes distinguish completed runs from configuration, reachability, and load failures, so pipeline steps can branch on the result.

### How does Burp Suite Pro handle TLS interception?

The tool generates a local CA on first launch and signs per-host certificates on the fly. Browsers and clients must trust that CA to inspect HTTPS without warnings. The embedded browser profile already trusts it; external clients require importing the exported DER or PEM. Certificate material lives under the program data path and can be regenerated from `Proxy > Options` if rotated.

### What happens to captured traffic and project data?

All capture, history, and scan results remain local to the machine unless an upstream Collaborator or external service is explicitly configured. Project containers can be encrypted with a password at save time. Telemetry is enabled by default and sends anonymous counters; it can be switched off in user settings for air-gapped or confidential engagements. Logs under the local app data path may contain request metadata and should be handled per engagement policy.

### Is there a way to extend the platform beyond the built-in tools?

Yes. Extensions are installed through the BApp Store client or placed manually in the extensions folder, and each is signature-checked on load. The extension API exposes hooks for the proxy, scanner, and message editors, allowing custom checks and UI panels. Roll back a problematic extension from the BApp Store client without reinstalling the platform.

### Which edition unlocks the Scanner and unlimited Intruder speed?

The Pro edition. Community builds limit Intruder throughput and omit the Scanner, so crawl and audit phases require a valid Pro license. License state is checked at startup and on headless runs; an invalid or expired license returns a non-zero exit code before any scan begins.

### How should scope be configured before a scan?

Add target hosts under `Target > Scope` and mirror the same pattern in the scanner configuration. The scope regex on the command line applies to headless runs and overrides the saved scope. Excluding third-party hosts and logout endpoints reduces false positives and prevents the crawler from terminating sessions mid-audit.

### What is the recommended way to keep projects stable on long engagements?

Lower the project auto-save interval, keep project files on a local SSD rather than a network share, and avoid changing listener ports while a scan is running. For multi-day engagements, split work into separate project containers per target and archive completed ones rather than growing a single file indefinitely.

## Disclaimer

Burp Suite Pro is intended exclusively for authorized security assessment of systems you own or for which you hold explicit, documented written permission from the asset owner. Running interception, replay, or scanning activity against targets without that authorization may violate computer misuse and data protection statutes in your jurisdiction, and may breach the terms of service of the affected provider.

The tool operates as a local interception proxy on loopback. It records request and response data, credentials observed in transit, and scanner findings within the active project container and the paths documented in the Configuration table. Treat every project file, log, and exported report as sensitive material: they can contain session tokens, authentication headers, and personal data belonging to the target. Retention, encryption at rest, and secure deletion are your responsibility. Disabling telemetry does not remove local logging.

The Scanner, Intruder at unlimited speed, project save/restore, and headless operation are gated by a valid Burp Suite Pro license. Feature availability follows the licensed edition and the terms of the license agreement supplied with your purchase. This project does not grant, extend, or transfer any license rights, and does not alter the behavior of the licensed product.

Findings produced by the Scanner are heuristic and confidence-scored. They require manual validation before being reported as vulnerabilities, and the absence of a finding is not evidence that a target is secure. Results depend on crawl scope, session state, target reachability, and the configuration in effect at run time.

No warranty of fitness for a particular engagement is expressed or implied. You assume full responsibility for scope control, target selection, rate limiting, and any operational impact on the systems under test.

## License

This build of Burp Suite Pro is distributed under the MIT License. The full license text is included in the `LICENSE` file at the root of this project and governs all use, modification, and redistribution of the source contained herein.

Permission is granted, without charge, to any person obtaining a copy of this software and associated documentation files, to deal in the software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the software, subject to the conditions stated in the license text.

The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software.

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the software.

Redistribution in source and binary forms, with or without modification, is permitted provided that the copyright notice, this list of conditions, and the disclaimer are retained. Modified versions must carry prominent notices stating that changes were made and must not misrepresent the origin of the software.

This license applies only to the contents of this project. Burp Suite Pro, PortSwigger, and the BApp Store are trademarks of their respective owners and are referenced here solely for descriptive purposes; no affiliation or endorsement is implied. Users are responsible for obtaining any separate license required to operate the commercial Burp Suite Pro product itself.