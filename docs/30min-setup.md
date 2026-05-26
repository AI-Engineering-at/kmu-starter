# 30-Minuten KMU-Setup

Vollständige Anleitung wird beim ersten Pilot-Walkthrough finalisiert.
Bis dahin: siehe `~/kb/projects/kmu-onboarding/2026-05-26-30min-setup-guide.md`
in AIE-internem KB (W48-E-Substrat).

Ablauf (Skizze):

1. **Repo-Klon + Bauteil-Auswahl** (~5 min)
2. **Provider-Tokens + Vault-Init** (~10 min)
3. **Docker-Compose-Stack** (~10 min)
4. **Smoke-Test + Audit-Verify** (~5 min)

## Häufige Stolpersteine

- Docker nicht installiert → https://docs.docker.com/get-docker/
- Vault-Master-Key vergessen → re-init mit neuem Master (Daten weg)
- Provider-Limit überschritten → Free-Tier-Limits prüfen
- Ollama braucht GPU → CPU-Fallback aktivieren in config

## Support

KMU-Anfragen: `kontakt@ai-engineering.at` — Antwort-SLA 1-3 Werktage.
