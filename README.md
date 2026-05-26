# kmu-starter

> **Self-Service-Onboarding für österreichische KMU** — lokal betriebene
> EU-AI-Act-konforme KI-Infrastruktur in 30 Minuten.

Status: **Phase 1 — Bootstrap.** Substanz wächst per Sub-Repo-Pull aus
[`@AI-Engineering-at`](https://github.com/AI-Engineering-at). Volle 30-min-
Setup-Doku unter `docs/30min-setup.md`.

## Was du brauchst

- Mac oder Linux mit Docker installiert
- ~1 Stunde Zeit (30 min Setup + 30 min Test)
- Internet für Initial-Download

## Quick-Start

```bash
git clone https://github.com/AI-Engineering-at/kmu-starter
cd kmu-starter
./scripts/init.sh  # interaktive Provider-Auswahl + Vault-Init
docker compose up -d
./scripts/health-check.sh
```

## 3 Personas

Wir haben drei reale Use-Case-Templates ausgearbeitet:
- **Steuerberater-Kanzlei** (5 MA, Confidentiality-max, nur EU + Ollama-lokal)
- **Webshop-Betreiber** (12 MA, Availability-max, EU + selektive US-Provider)
- **Handwerk-Betrieb** (8 MA, Integrity-max, EU + ERPNext-Integration)

Volle Persona-Setup-Deltas: `docs/personas.md`.

## Verbindung zu AIE-Bauteilen

| Bauteil | Pflicht? | Public-Stand |
|---|---|---|
| [`aie-audit-chain`](https://github.com/AI-Engineering-at/aie-audit-chain) | regulierte Branchen: ja | Public AGPL-3.0 |
| `aie-llm-router` | ja (12 Provider) | Public-Release pending (W49-B-Audit dry-run, Joe-License-Decision) |
| `aie-secret-vault` | ja | Public-Release pending (W49-B-Audit dry-run, GO-pending) |
| `aie-evals` | empfohlen | Public-Release pending (W49-B-Audit dry-run, GO-pending) |
| [`aie-verify-endpoint`](https://github.com/AI-Engineering-at/aie-verify-endpoint) | optional | Public AGPL-3.0 |

Während die 3 noch nicht public sind: Joe pro Pilot-Kunde direkt provision.

## Sicherheits-Doktrin

Wir betreiben CIA-Triad + AAA + Least Privilege + RBAC/ABAC + Separation of
Duties in unserer Eigen-Infrastruktur — siehe
[`AI-Engineering-at/wiki`](https://github.com/AI-Engineering-at/wiki)
Compliance-Sektion + öffentliche Transparency-Reports unter
`verify.ai-engineering.at` (DNS in Vorbereitung).

## Status

- 2026-05-26: Phase-1-Bootstrap-Stub (Brain-Welle-52, Stop-Hook-getrieben)
- 2026-Q3: 1.Bekannter-Pilot validiert + öffentliche Bauteil-Release-Schritte
- 2026-Q4: Production-Ready-Bezeichnung anstrebbar

## Lizenz

AGPL-3.0-or-later — siehe [LICENSE](LICENSE).

---

*Bootstrap 2026-05-26. Substanz wächst per Pilot-Validierung. KMU-Anfragen
willkommen via `kontakt@ai-engineering.at`.*
