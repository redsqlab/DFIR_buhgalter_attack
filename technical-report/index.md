---
layout: default
title: "From Invoice Lure to Payment Fraud Attempt"
permalink: /technical-report/
lang: en
---

**English** | [Русский](ru/)

# From Invoice Lure to Payment Fraud Attempt

**Technical analysis of a finance workstation intrusion**

RedSq Threat Research · December 2026 · TLP:CLEAR

> **Why this case matters**
>
> The intrusion did not depend on a standalone RAT executable on disk. It combined a user-scope COM hijack, a registry-resident core, and the user's already authenticated browser session. The payment attempt failed, but the access path is reusable and quiet.

## Executive summary

RedSq investigated an intrusion against a finance workstation that began with a payment-themed email and ended with an attempt to create a fraudulent payment document. The attachment was a TAR archive containing an executable disguised as a document. The user opened it twice, and the dropper established persistence before the operator moved into the banking workflow.

The chain is notable for what it avoided. The main RAT core was never written to disk as a standalone executable. It was stored in encrypted form in the registry, decrypted by a COM-loaded module, and mapped directly into `explorer.exe`. Command and control used DHT bootstrap traffic and a domain generation algorithm rather than a fixed server. The operator then injected into a government-services plugin and a cryptographic plugin, collected clipboard and keyboard data, and used the existing authenticated banking session to create a payment document.

The payment was not executed because the account had insufficient funds. Browser profile copies and an outbound transfer followed. The financial loss was avoided, but the session and profile access created a longer-term risk that outlived the payment attempt.

## Incident at a glance

| Item | Detail |
|---|---|
| Environment | Finance workstation |
| Initial access | Payment-themed email with an archive attachment |
| Execution | User opened an executable disguised as a document |
| Persistence | User-scope COM hijacking |
| Core | Encrypted registry-resident RAT, reflective loading |
| Command and control | DHT bootstrap traffic and DGA |
| Collection | Clipboard, keyboard, smart-card enumeration, plugin injection |
| Impact | Payment document created; payment not executed |
| Data exposure | Browser profile copies and outbound transfer |

## Timeline

| Phase | Observed activity |
|---|---|
| Day 0 | Payment-themed email delivered; archive opened twice |
| Day 0 | Dropper created temporary copies and launched a child process |
| Day 0 | COM registration and registry core installed; `explorer.exe` restarted |
| Day 0 | RAT core loaded into memory; DHT bootstrap traffic began |
| Day 0 | Injections into government-services and cryptographic plugins |
| Day 0 | Payment document created in the authenticated banking session |
| Day 0 | Browser profile copies created |
| Day 4 | Additional browser profile copy created |

## Initial access

The delivery message used a payment theme and an archive attachment. Inside the archive was an executable with a document-like name. The PE carried false metadata and presented itself as a certificate or desktop utility. It was not a document.

The user opened the attachment twice. Each opening produced a temporary copy and a child process. The child process used a command-line switch and the original process exited. The double execution did not create two independent infections: both runs used the same persistence path and the same COM registration, and the second run reinforced the first. The behavior is consistent with a loader designed to tolerate partial execution and repeated user attempts.

The lure was effective because it fit the workstation's normal workflow. The user expected payment documents, opened the archive, and saw nothing that looked like a malware alert. The first stage did not need an exploit; it needed a plausible document and a user who was already working with invoices.

## Execution and payload chain

The dropper embedded four PE modules in its resource section. The set includes 32-bit and 64-bit components: a core, a COM loader, and their counterparts. The 64-bit COM loader is the component written to disk. The main core remains in the registry and is loaded later.

The injector module exports `DllRegisterServer` and is loaded through `rundll32.exe`. It creates a mapping object, reads a PE image, allocates executable memory in the target process, writes the image, and starts a remote thread. A second injector was observed through process memory artifacts.

The chain is deliberately modular. The disk-resident loader is small and replaceable. The core carries the DGA, injection, and collection logic. The split allows the operator to update the core without replacing the on-disk loader, and it keeps the most capable component out of file-based scanning.

## Persistence and defense evasion

The persistence mechanism is a user-scope COM hijack. The loader is written to a user-writable directory under a name that mimics a Windows cache file. The COM registration points `InprocServer32` to that loader and sets `ThreadingModel` to `Apartment`. Because the user-scope registration takes precedence over the machine-scope registration, `explorer.exe` loads the loader on each start.

The encrypted core is stored as a registry value. The loader reads the value, decrypts the core, and maps the PE directly into memory. No standalone core executable is written to disk. File-based scanning of the core is therefore ineffective; detection has to come from registry behavior, COM registration, memory analysis, or the loader's execution pattern.

The operator restarted `explorer.exe` to apply the change. The restart is a useful detection point: a COM registration change followed by an explorer restart and a new module load is a high-signal sequence.

![Attack chain](../assets/attack-chain.svg)

## Command and control

The core starts DHT bootstrap pings to public nodes over UDP. The traffic is small and repeated, and it does not resemble a normal workstation flow. The core also carries a deterministic domain generation algorithm based on Xorshift32. The DGA produces a small set of candidate domains and uses a URL template that can be reached over HTTP.

DNS telemetry showed a DGA candidate on the victim side. Endpoint network logs were not available for the full incident window, so the HTTP/WebSocket session was not reconstructed packet by packet. The subsequent RAT activity, including plugin injection and payment document creation, confirms that the operator had control.

The combination of DHT bootstrap and DGA gives the operator resilience without a fixed command-and-control domain. It also makes network detection harder: there is no single server to block, and the first-stage traffic can look like peer-to-peer background noise.

## Access to banking workflows

The operator loaded the injector and targeted two user-mode plugins: a government-services plugin and a cryptographic plugin used by the banking workflow. The injection sequence used `OpenProcess`, a mapping object, `VirtualAllocEx` with executable permissions, `WriteProcessMemory`, and `CreateRemoteThread`.

The injector process terminated after injection. An application error was recorded at the end of the injector's lifetime; it did not prevent the injected code from running.

The cryptographic plugin was accessed through the injected process. The private key was not extracted. The operator instead used the authenticated banking session and the browser context to create a payment document. The combination of browser-side JavaScript activity, the banking plugin launch, and the document creation time supports this sequence.

This is the central lesson of the intrusion: the attacker did not need to steal a key or replay a password. The workstation was already logged in, the plugin was already trusted, and the payment workflow was already open.

## Impact

| Category | Result |
|---|---|
| Confidentiality | Browser profile copies, cookies, history, saved credentials |
| Integrity | COM registration, registry core, loader and temporary files |
| Availability | No data destruction, no backup deletion, no shutdown |
| Financial | Payment document created; payment not executed |
| Data exposure | Tens of megabytes transferred outbound |

The payment document was created in the authenticated banking session and was not executed because the account had insufficient funds. No wiper behavior was observed. Browser profile copies were created on Day 0 and again on Day 4.

The primary residual risk is not the failed payment. It is the copied browser profile, cookies, and saved credentials. These can preserve access to external services after the workstation is cleaned. Incomplete removal of the COM registration or the registry core also preserves a reload path.

## Detection opportunities

- Alert on user-scope COM registrations that point to non-DLL payloads or to user-writable directories.
- Correlate a COM registration change with an `explorer.exe` restart and a new module load.
- Monitor `rundll32.exe` registering a COM server and subsequently attaching to browser or banking plugin processes.
- Detect process injection into government-services and cryptographic plugins.
- Baseline plugin launch times and alert on out-of-hours payment document creation.
- Monitor DGA-like DNS patterns and DHT bootstrap traffic from workstations.
- Detect clipboard and keyboard access by processes that do not normally need it.
- Use memory scanning and behavioral rules for reflective loading.

## MITRE ATT&CK

| Tactic | Technique | ID |
|---|---|---|
| Initial Access | Spearphishing Attachment | T1566.001 |
| Execution | User Execution | T1204.002 |
| Execution | Windows Command Shell | T1059.003 |
| Persistence | COM Hijacking | T1546.015 |
| Defense Evasion | Modify Registry | T1112 |
| Defense Evasion | Masquerading | T1036 |
| Defense Evasion | Process Injection | T1055 |
| Defense Evasion | Reflective Loading | T1620 |
| Collection | Clipboard Data | T1115 |
| Collection | Keylogging | T1056.001 |
| Collection | Browser Session Cookie | T1539 |
| Command and Control | Web Protocols | T1071.001 |
| Command and Control | DGA | T1568.002 |
| Command and Control | DHT over UDP | T1095 |
| Impact | Financial Theft | T1657 |

## Recommendations

1. Treat user-scope COM registration changes as high-signal events and alert on non-DLL payloads.
2. Restrict execution of PE files from temporary and user-writable directories with application control.
3. Add memory and behavioral detection for reflective loading and `rundll32.exe` injection.
4. Monitor process injection into banking, government-services, and cryptographic plugins.
5. Require out-of-band verification for payment documents created outside the normal workflow.
6. Replace credentials and revoke sessions after confirmed browser profile exposure.
7. Check code-signing tokens and cryptographic containers; reissue them if misuse is confirmed.
8. Reimage affected systems and verify that COM registrations and registry-resident cores are removed after reboot.
9. Add mail-gateway controls for archives containing executables and for document-like executable names.
10. Restrict outbound DHT and peer-to-peer traffic from workstations.

## Conclusion

The intrusion combined a simple lure with a deliberately quiet persistence chain. The attacker avoided a standalone RAT file, abused a trusted COM path, and used the user's authenticated session instead of extracting a private key. The payment attempt failed, but the copied browser profile and session material created a durable access risk.

Defenders should focus on the sequence rather than a single artifact: a payment-themed delivery, a document-like executable, a user-scope COM change, an explorer restart, and plugin injection into the banking workflow. That sequence is detectable even when the core never touches disk.
