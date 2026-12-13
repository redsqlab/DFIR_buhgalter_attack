# From Invoice Lure to Payment Fraud Attempt

**Technical analysis of a finance workstation intrusion**

RedSq Threat Research · December 2026 · TLP:CLEAR

**English** | [Русский](README.ru.md)

This repository contains the English and Russian editions of a technical analysis of a targeted intrusion against a finance workstation. The chain moved from a payment-themed email to a multi-stage loader, user-scope COM persistence, a registry-resident RAT core, and an attempt to create a fraudulent payment document.

## Reports

- [Technical report (EN)](technical-report/index.md)
- [Технический отчёт (RU)](technical-report/ru/index.md)

## What the analysis covers

- initial access through a document-like executable;
- execution and the four-module payload chain;
- user-scope COM persistence and registry-resident core;
- reflective loading and memory-only operation;
- DHT bootstrap traffic and domain generation;
- injection into banking and government-services plugins;
- impact, detection opportunities, and recommendations.

## Key findings

- The main RAT core was never written to disk as a standalone executable.
- Persistence relied on a user-scope COM registration loaded by `explorer.exe`.
- The encrypted core was stored in the registry and mapped into memory at startup.
- Command and control used DHT bootstrap traffic and a DGA instead of a fixed server.
- The operator used an already authenticated banking session to create a payment document.
- The payment was not executed; browser profile copies and an outbound transfer followed.

## About the research

RedSq Threat Research analyzes intrusion chains, endpoint persistence, and financial fraud workflows. This report focuses on the sequence that made the intrusion quiet and reusable, not on a single artifact.

## License

Text and diagrams: CC BY 4.0.
