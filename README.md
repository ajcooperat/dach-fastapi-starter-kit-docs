# DACH FastAPI Starter-Kit (Dokumentation & Übersicht)

Dieses Repository enthält die öffentliche Übersicht zum **DACH FastAPI Starter-Kit (v1.0)**. Der vollständige Quellcode inklusive aller 326 Pytest-Tests ist als sauberes ZIP-Archiv (112 Dateien, Einmalkauf 29 EUR) über Polar erhältlich:

**Download / Kauf auf Polar:** https://buy.polar.sh/polar_cl_2Hi6bvlG0miGorPjPcPpk24Bz3rJsxpM9nrTc4MpAAb

## Worum es geht

Ich habe dieses Python/FastAPI-Projekt mit Hilfe von KI-Coding-Tools für digitale B2B-Produkte im österreichischen und DACH-Raum aufgebaut. Da ich das geplante Produkt dahinter selbst nicht weiterbetreibe, gibt es den bereinigten Code als Starter-Kit zum Weiterbauen. Alles läuft lokal ohne bezahlte API-Keys.

## Was direkt einsatzbereit im ZIP steckt

- FastAPI-Backend mit HMAC-Signaturprüfung für Stripe, Polar.sh und Lemon Squeezy sowie einem SQLite-Idempotenz-Store gegen doppelte Bestellungen.
- Steuer- und Rechtslogik für Österreich und die EU (`core/tax_compliance.py`) mit UID-Validierung, EU-VIES-REST-Client inkl. Timeout und Fallback, Reverse-Charge-Berechnung, § 11 UStG Metadaten und § 18 Abs. 1 Z 11 FAGG digitalem Widerrufsverzicht.
- Zeitlich begrenzte 72-Stunden-Download-Tokens (mit Download-Limit) und E-Mail-Service (Resend API plus lokalem Datei-Fallback) für Auftragsbestätigungen nach § 7 FAGG.
- Website-Audit- und Fix-Pipeline (`models/model_1_audit_fix/`): statischer DOM-Crawler, mathematische WCAG-2.2-AA-Farbkontrast-Prüfung und -Korrektur, BaFG-Checks, Generator für `llms.txt`, `llms-full.txt` und österreichisches Schema.org JSON-LD, 5-stufiges Quality-Gate und ZIP-Bundler.
- 326 offline lauffähige Pytest-Tests (`pytest tests/ -q`), inklusive Mock-Webhooks und einer synthetischen Test-Website.
- Deployment-Dateien (Systemd-Services, Nginx-Konfiguration, PowerShell-Skripte), optionaler Telegram/Discord-Bot, § 174 TKG 2021 Compliance-Guard sowie 5 Architektur-Konzepte und ein Go-Live-Handbuch in `docs/`.

## Starter-Prototypen im Paket

Zwei Zusatzmodule liegen bewusst als einfache Ausgangsbasis bei: die Fördermittel-Datenbank (`models/model_2_grants_db/`, SQLite FTS5 + Excel-DACH CSV-Export) arbeitet mit Beispiel-Seed-Daten statt Live-Scraper, und die Utilities in `models/model_4_utilities/` (B2B-Vertrags-Scanner und E-Commerce-Katalog-Prüfer) sind regelbasierte Prototypen. Die Live-Vorschau auf der Demo-Landingpage liefert eine statische Beispielantwort.

## Ordnerstruktur im ZIP

```text
dach-fastapi-saas-starter-kit-v1.0/
├── api/                 # FastAPI-Server, Webhooks (Stripe, Polar, Lemon Squeezy), Download-Manager, E-Mail
├── config/              # Pydantic-v2-Settings & .env-Loader
├── core/                # EU-VIES & UStG/FAGG-Logik, WCAG-Kontrast-Mathematik, Idempotenz, File-Scanner
├── docs/                # 5 Architektur-Konzepte + Go-Live-Handbuch
├── fixtures/            # Synthetische Test-Website & Mock-Webhooks
├── hermes_manager/      # Optionaler 24/7 Telegram/Discord-Bot & Systemd-Units
├── models/              # Audit-Pipeline (M1), Förder-DB (M2), Utilities (M4), Marketing-Compliance-Guard
├── tests/               # 326 automatisierte Pytest-Tests
├── tools/               # Backup-, E2E- und Hilfsskripte
├── .env.example
└── requirements.txt
```

## English Summary

Public documentation and overview for the **DACH FastAPI Starter-Kit (v1.0)**, a Python 3.10+ / FastAPI boilerplate tailored for selling digital products in Austria, Germany, and Switzerland. Built with AI coding assistance and verified by 326 offline pytest unit and integration tests. Delivered as a clean 112-file ZIP archive via Polar: https://buy.polar.sh/polar_cl_2Hi6bvlG0miGorPjPcPpk24Bz3rJsxpM9nrTc4MpAAb

## Support & Kontakt

Fragen vor oder nach dem Kauf: `alicooperat+fragen@gmail.com`
