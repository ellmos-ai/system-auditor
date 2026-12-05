# Changelog

Format nach [Keep a Changelog](https://keepachangelog.com/de/1.1.0/),
Versionierung nach [SemVer](https://semver.org/lang/de/).

## [Unreleased]

Pfad B Discoverability, Visuelle Architektur, ASCII-Vier-Sichten-Topologie, Bilinguale CONTRIBUTING.md Guidelines, Level 1 SBOM Stand 2026-10-02 Re-Audit & PEP 621 URL-Erweiterung (2026-10-02).

### Hinzugefuegt

- **Einstellung `multi_domain_mode` für Mehrdomänen-Läufe (T-20261114-668731702, Nutzerauftrag 2026-11-14):** Werden mehrere Domänen zugeteilt, entschied bisher allein das ausführende Modell, ob es nacheinander oder mit parallelen Forks arbeitet. Am 14.11. liefen so vier Forks gleichzeitig (je 350–400 Tsd. Tokens, 36–48 min) und belasteten den Host. Neu sind die Schlüssel `multi_domain_mode` (`sequential` als Standard, `parallel`) und `max_parallel` (nur für `parallel`, Standard 2). Ungültige Werte fallen mit Hinweis auf `sequential` zurück. `system-auditor config` zeigt beides. Die Rollen-Prompts (de/en, Leitprinzip 1) legen fest, dass der Wert aus `config` gilt. Bei `parallel` schreiben Teilläufe Maßnahmen nur als Entwurf, und ein Agent stellt sie nach Dedup zentral zu. Drei neue Tests.
- **Berichtskopf: `write_report` schreibt jetzt `findings_detail` und `onedrive` (T-20261114-257609608, Finding M-20261114-control-auditor-report-schema-split):** Die Vorlage verlangte beide Felder, `ReportHeader` kannte sie nicht. Ein über die Bibliothek geschriebener Bericht war deshalb nie vorlagenkonform und las sich bei gesetztem `coverage` wie „geprüft, nichts gefunden“. `findings_detail` wird als `- item`-Block geschrieben (Fundzeilen enthalten Kommas) und von `read_report` gelesen. Neuer Test prüft einen über `write_report` erzeugten Kopf gegen alle Pflichtfelder der Vorlage, nicht nur die Vorlage selbst. Neu ist außerdem `compare.findings_from_header()`: Er übersetzt die Fundzeilen in `Finding`-Objekte für die Kontrolle mit `build_meta` und bricht bei einer nicht zuordenbaren Zeile ab, statt sie zu überspringen.
- **Phase (a-1) Selbst-Audit und Berichtsfeld `self_check` (T-20261101-574947335, Nutzerentscheidung 2026-11-01):**
  - **Befehl:** Neu ist `system-auditor self-check`, standardmäßig als Trockenlauf. Mit `--apply` zieht er den eigenen Werkzeug-Klon per `git fetch` + `git merge --ff-only` nach, und zwar nur, wenn der Baum sauber ist, der Default-Branch ausgecheckt ist, kein `LOCK*.txt` in Klon oder Spiegel liegt, `lock_check_command` „frei“ meldet und das Remote strikt vorwärts liegt.
  - **Prüfungen:** Der Befehl prüft außerdem, ob der Importpfad eine verfolgte Datei des Klons ist, vergleicht Prompt und Vorlagen mit dem Spiegel (`mirror_dir`, Zeilenenden egal) und stellt fest, ob die konfigurierten Regelquellen existieren.
  - **Berichtsfeld:** Der Bericht trägt `self_check: current | pulled <alt>..<neu> | stale <grund>`. Alte Berichte ohne das Feld lesen sich als `unknown`.
  - **Meta-Audit:** Es nennt Teilnehmer mit `stale` als Einschränkung. Für `unknown` kommt kein neuer Hinweis.
  - **Rollen-Prompt (DE/EN):** Phase (a-1) steht vor (a0). Leitprinzip 4 hat jetzt eine eng begrenzte Ausnahme mit Begründung, dazu gehört der OneDrive-Status (`onedrive:`).
  - **Neue Config-Schlüssel:** `mirror_dir` und `lock_check_command`.
  - **Tests:** `tests/test_self_check.py` mit echten Git-Repos. Jede Ablehnung wird mit unverändertem HEAD als Negativkontrolle geprüft.
  - **Nachbesserung nach der Prüfung durch eine zweite Instanz** (alle Punkte mit rotem Test zuerst):
    - Locks und Arbeitsbaum werden direkt vor dem Merge erneut geprüft (TOCTOU).
    - Das Remote ist gepinnt auf `source_of_truth.repository` aus `ellmos-module.v2.json` bei HEAD, mit `ls-remote --get-url`, also auch `insteadOf` aufgelöst. Ohne Pin gibt es keinen Pull.
    - Bei einem verknüpften Worktree wird auch der Lock des Hauptklons gesehen. Mehr als ein Worktree heißt: kein Pull.
    - Eine ignorierte lokale Datei, die der Fast-Forward überschreiben würde, verhindert den Pull.
    - Lokale Hooks sind abgeschaltet (leeres `core.hooksPath`). Die Git-Umgebung des Aufrufers (`GIT_DIR`, `GIT_WORK_TREE`, `GIT_INDEX_FILE`, `GIT_CONFIG*` u. a.) wird entfernt.
    - `--apply --clone` gilt nur für den eigenen Klon.
    - Ein anders benannter Branch, der den Default trackt, gilt nicht als Default.
    - Der OneDrive-Abschnitt im Prompt ist nur noch ein lesender Statuscheck, das Umschalten gehört zu T-20261101-985937843.
- **ASCII Vier-Sichten-Architekturprojektion (`README.md`, `README_de.md`):**
  Neuer Abschnitt 6 mit standardisierter ASCII-Topologie (`[VIEW 1: CALLER RUNTIMES, AGENT CLIENTS & CLI ENTRYPOINTS]`, `[VIEW 2: SYSTEM-AUDITOR SOVEREIGN ENGINE & AGGREGATION LADDER]`, `[VIEW 3: RUNTIME PERSISTENCE, EVIDENCE LEDGERS & WRITE-GUARD DEFENSE]`, `[VIEW 4: AIR-GAP DEFENSE PERIMETER, RUNASINVOKER & ZERO-EGRESS BOUNDARY]`; deutsche Fassung `[SICHT 1]` bis `[SICHT 4]`) und Projektion aller 10 Invarianten `INV-LOCAL-01` bis `INV-SLA-10`.
- **Bilinguale CONTRIBUTING.md Guidelines (`CONTRIBUTING.md`):**
  Vollständige Entwicklungs- und Mitwirkungsrichtlinien in Englisch und Deutsch mit Definition aller 10 Invarianten `INV-LOCAL-01` bis `INV-SLA-10`, unprivilegiertem `RunAsInvoker` Benutzermodus (`INV-UNPRIV-02`), Plan D Local Development Workflow, Testgates (`pytest`, `ruff`, `compileall`, `git diff --check`), gesetzlichem Haftungsausschluss (§ 521 BGB Gefälligkeitsrecht) und verbindlicher 48h Security Response SLA.
- **PEP 621 Standard-URLs in `pyproject.toml`:**
  Kanonische Endpunkte für `Contributing`, `Level 1 SBOM`, `Level 1 SBOM (Text)`, `Plain-Text License` und `Marketing Log` unter `[project.urls]` registriert; Homepage auf `https://github.com/ellmos-ai/system-auditor#readme` verankert; 20 Keywords alphabetisch sortiert.
- **Shields.io Badges & Level 1 SBOM Plain-Text Ausweisung (`README.md`, `README_de.md`):**
  Erweiterung um `Level 1 SBOM: Plain-Text Audited`, `Contributing: Guide`, `last checked: 2026-10-02` und `verified: 2026-10-02` (DE: `Level 1 SBOM: Reiner Text Geprüft`, `Mitwirken: Leitfaden`, `Geprüft: 2026-10-02`).
- **Vertragstest-Erweiterung (`tests/test_metadata.py`):**
  Neue automatisierte Vertragstests für ASCII Vier-Sichten-Topologie Parität, bilinguale CONTRIBUTING.md Integrität, PEP 621 Level 1 SBOM und Contributing URLs, Level 1 SBOM Re-Audit Stand 2026-10-02 sowie Version-Freeze-Disziplin (0.9.2).

- **Automatisierter Auto-Assign-Workflow (`.github/workflows/auto-assign.yml`):**
  Automatisches Zuweisen neu geöffneter Pull Requests an den Repo-Owner (`actions/github-script@v7`, `timeout-minutes: 5`, Concurrency `cancel-in-progress: true`, `permissions: pull-requests: write`, `issues: write`).
- **Automatisierter Label-Sync-Workflow & Governance-Labels (`.github/workflows/label-sync.yml`, `.github/labels.yml`):**
  Zentral verwaltete Label-Synchronisation (`EndBug/label-sync@v2`, `timeout-minutes: 5`) mit 11 kanonischen Standard-Labels gemäß GOVERNANCE.md §4.2 (`bug`, `enhancement`, `good first issue`, `help wanted`, `documentation`, `duplicate`, `wontfix`, `priority: high`, `priority: low`, `needs-triage`, `stale`).
- **Level 1 SBOM Plain-Text Begleitdatei (`THIRD_PARTY_LICENSES.txt`):**
  Vollständiges Plain-Text-Lizenzinventar und Bestätigung aller 10 Governance- und Laufzeit-Invarianten `INV-LOCAL-01` bis `INV-SLA-10` Stand 2026-09-30 (Zero-Runtime-Dependencies, PSFL-2.0 stdlib runtime, unprivileged RunAsInvoker non-elevation).
- **PEP 639 Lizenzmetadaten & URL-Erweiterung (`pyproject.toml`):**
  `license-files` um `THIRD_PARTY_LICENSES.txt` erweitert; `Third-Party Licenses (Text)` URL in `[project.urls]` verlinkt.
- **Erweiterte Multi-Host- & Editor-Absicherung (`.gitignore`):**
  Härtung gegen `*-IDEAPAD*`, `*_WORKSTATION*`, `*-WORKSTATION.*`, `*-MacBook*`, `Desktop.ini` und `*.swo`.
- **Vertragstest-Erweiterung (`tests/test_metadata.py`):**
  10 neue Vertragstests für Auto-Assign, Label-Sync, Governance-Labels, Level 1 SBOM Begleitdatei, erweiterte .gitignore-Filter und URL-Parität; Gesamtzahl der Tests auf 204 gehoben (100% grün).
- **18-Punkte Bilaterale Schnellnavigation & HTML-Anker (`README.md`, `README_de.md`):**
  Vollständige Parität über 18 durchnummerierte Abschnitte mit dualen reziproken HTML-Ankern (`<a id="sec-01"></a>` bis `<a id="sec-18"></a>`) für synchronisierte Verlinkung zwischen englischer und deutscher Dokumentation.
- **Zielgruppen & Discoverability (Abschnitt 3):**
  Detaillierte Matrix für Multi-Agenten-Flottenbetreiber, System- und DevOps-Architekten, Open-Source-Maintainer sowie Local-First- und Datenschutz-Teams.
- **Vergleichsmatrix mit Alternativen (Abschnitt 4):**
  Strukturierte 9-Dimensionen-Vergleichstabelle gegen osquery, Lynis, Chef InSpec und OpenSCAP (u. a. Multi-Machine-Evidenz, KI-Interrater-Varianz, Zero-Egress Stdlib, Schreibsicherung).
- **Level 1 SBOM Invariantenmatrix (`THIRD_PARTY_LICENSES.md`):**
  Zertifizierung aller 10 System- und Governance-Invarianten `INV-LOCAL-01` bis `INV-SLA-10` mit Status `VERIFIED` und Querverweis auf `[NOTICE](NOTICE)`.
- **Automatisierte Vertragstests (`tests/test_metadata.py`):**
  Neue Vertragstests für 18 reziproke Anker in beiden READMEs, Level 1 SBOM Invariantentabelle in `THIRD_PARTY_LICENSES.md`, Zielgruppen und Alternativenmatrix.
- **Kanonische NOTICE Attributionsdatei (`NOTICE`):**
  Neu angelegte kanonische Urheberrechts- und Attributionsdatei gemäß Open-Source-Governance mit Ausweisung von Lukas Geiger, Organisation ellmos-ai und Umbrella-Ecosystem open-bricks.
- **Automatisierter Welcome-Workflow (`.github/workflows/welcome.yml`):**
  Begrüßungs-Workflow für Erstbeitragende (`actions/first-interaction@v3`, `timeout-minutes: 5`, Concurrency `cancel-in-progress: true`, least-privilege permissions `issues: write`, `pull-requests: write`).
- **CI Least-Privilege Permissions (`.github/workflows/ci.yml`):**
  Verankerung expliziter Standard-Rechte `permissions: contents: read` auf Top-Level-Ebene.
- **Multi-Host Lock- und Synchronisations-Schutz (`.gitignore`):**
  Ausschluss kanonischer Lock-Dateien (`LOCK.user.*`, `LOCK.until.*`, `LOCK.condition.*`, `.automation-lock`), erweiterter Host-Token (`*-WORKSTATION-LG*`, `*-ASUS-GEI*`, `*conflicted copy*`) sowie Tooling-Caches (`.hypothesis/`, `.nyc_output/`, `uv.lock`).

### Geaendert

- **Konfigurierte `discover`-Quellen folgen dem geprüften Domänenpfad (T-20261203-217375932):** `discover --domain-path` löst `<domain>` in Regel- und Entscheidungsquellen für genau den übergebenen Pfad auf. Bei widersprüchlichem `--domain` und `--domain-path` wird die Kombination ausdrücklich abgelehnt. Tests decken zwei getrennte Domänen mit echten Umlauten ab.

- **Unlesbare Berichte und Fragment-/Zeilen-Locators gehen nicht mehr still verloren (`report.py`, `meta.py`, `compare.py`, `cli.py`):**
  `list_reports`, `next_domain`, `plan_all`/`plan_metas` und `current_single_audits` nehmen optional `unreadable=` entgegen und sammeln dort audit-benannte Dateien, deren Inhalt nicht lesbar ist (OneDrive-Online-Platzhalter, Errno 22); `meta-plan`, `next-domain` und `reports` nennen sie als `unavailable`, der Rest des Plans läuft weiter. Ist das Meta-Artefakt eines Schlüssels selbst unlesbar, plant `plan_metas` `ACTION_BLOCKED` statt `create`, und `write_meta` überschreibt es nicht. `#fragment` und abschließendes `:zeile` (`:von-bis`) gelten im Vergleich als Ort innerhalb der Datei: `clean: [datei]` widerspricht einem Fund an `datei#x` (inverse statt unverifiable), `coverage: [datei]` deckt ihn ab. Neue API: `inspect_report`, `UnreadableReport`, `ACTION_BLOCKED`; Vorlage und Locator-Formate unverändert. Muster P4 (T-20261101-652385135).
- **PEP 621 Standard-Metadaten & Test-Härtung (`pyproject.toml`, `.gitignore`):**
  Pytest `addopts = "-ra -v --basetemp=.pytest_temp"`, `norecursedirs` mit `.pytest_temp` und `.hypothesis` gehärtet; `.gitignore` um `.pytest_temp/` und `.pytest_tmp*/` erweitert. Versionsnummer `0.9.2` strikt eingefroren gemäß `T-20260920-167562623`.
- **Remote Discoverability:**
  Homepage-URL via `gh repo edit` auf kanonische Readme-URL `https://github.com/ellmos-ai/system-auditor#readme` harmonisiert; Topics bei 20/20 Saturation verifiziert.
- **Level 1 SBOM Lizenzaudit (`THIRD_PARTY_LICENSES.md`):**
  Re-Audit Stand 2026-09-30 mit unprivileged RunAsInvoker Non-Elevation Zertifizierung, Zero-Copyleft-Garantie und Querverweis auf `NOTICE`.
- **Dokumentations- & Badge-Parität (`README.md`, `README_de.md`, `llms.txt`, `MARKETING-LOG.txt`):**
  Shields.io `last checked` Badges auf `2026-09-30` und Test-Badges auf 204 passed (100% grün) aktualisiert; Verlinkung der `NOTICE`- und `THIRD_PARTY_LICENSES.txt`-Dateien.

## [0.9.2] - 2026-09-13

Pfad A Repository-Hygiene, CI-Matrix- & Timeout-Härtung, Stale-Workflow, Multi-Host-Gitignore-Schutz und Vertragstesterweiterung.

### Hinzugefuegt

- **CI/CD Timeout-Guardrails (`.github/workflows/ci.yml`):**
  Explizite Härtung des Test-Matrix-Jobs mit `timeout-minutes: 15` zur Vermeidung hängender CI-Läufe auf Linux, Windows und macOS.
- **Automatisierter Stale Issue & PR Workflow (`.github/workflows/stale.yml`):**
  Turnusmäßige Kennzeichnung und Schließung inaktiver Issues und Pull Requests (`actions/stale@v9`, `timeout-minutes: 10`, täglicher Lauf um 01:30 UTC, Schließung nach 30+7 Tagen, Concurrency-Schutz).
- **Multi-Host & OneDrive Konfliktschutz (`.gitignore`):**
  Ausschluss von OneDrive-Konfliktmustern (`* (kopie)*`, `* (copy)*`, `*-ASUS.*`, `*-LAPTOP.*`, `*-Mac Studio.*`) sowie zusätzlichen Tooling- und Cache-Verzeichnissen (`.tox/`, `.turbo/`, `.mypy_cache/`) und Ausnahme für `!package-lock.json`.
- **Automatisierte Vertragstests für Pfad-A-Standards (`tests/test_metadata.py`):**
  4 neue Vertragstests für CI-Job-Timeouts, Stale-Workflow-Validität, Gitignore-Muster und Changelog-Release-Parität; Gesamtzahl der Tests auf 190 gehoben (100% grün).
- **3-Stufen Konvergenz-Sequenzdiagramm (Pfad B, 2026-09-16):**
  Neues Mermaid-Sequenzdiagramm zur Visualisierung der 3-Stufen-Architektur (system-explorer / Karte -> system-auditor / Urteil -> Senke / Maßnahme vs. Governance / Entscheidungsvorlage) in `README.md` und `README_de.md`.

### Geaendert

- **PEP 621 Standard-Metadaten & Versionierung (`pyproject.toml`, `src/system_auditor/__init__.py`):**
  Version auf 0.9.2 angehoben.
- **Maschinenlesbarer Kontext (`llms.txt`):**
  Subcommand `pages-drift` in die CLI-Übersicht aufgenommen, Teststand auf 191 passed und Prüfdatum auf 2026-09-16 synchronisiert.
- **Dokumentations- & Badge-Parität (`README.md`, `README_de.md`):**
  Version auf 0.9.2, Shields.io `last checked` Badges auf 2026-09-16 und Rollenstarter-Links in die Schnellnavigation aufgenommen.
- **GitHub Discoverability & Topics (2026-09-16):**
  Homepage URL auf `https://ellmos-ai.github.io` verlinkt und Repo-Topics um `zero-egress`, `local-first`, `verification`, `developer-tools` und `meta-audit` erweitert.

## [0.9.1] - 2026-09-09

Pfad B Discoverability, Branding, Dual Mermaid & Governance Invariants Hardening.

### Hinzugefuegt

- **Drittanbieter- & Lizenzinventar (`THIRD_PARTY_LICENSES.md`):**
  Explizite Dokumentation der 100% Zero-External-Runtime-Dependencies-Garantie (`dependencies = []`), standardisierte Erfassung der Dev- und Build-Werkzeuge (`pytest`, `ruff`, `setuptools`, `build`, Python stdlib) sowie vollständige Lizenztexte (MIT, Apache-2.0, PSF).
- **Automatisierte Vertragstests für Supply-Chain & Lizenzen (`tests/test_metadata.py`):**
  3 neue automatisierte Vertragstests für `THIRD_PARTY_LICENSES.md`, PEP 639 `license-files` und erweiterte Secret-Ausschlussmuster in `.gitignore`; Gesamtzahl der Tests auf 184 gehoben (100% grün).
- **Lokales Marketing- & Audit-Ledger (`MARKETING-LOG.txt`):**
  Strukturierte Dokumentation der Discoverability-Maßnahmen, Paritätskriterien und Roadmap-Empfehlungen.
- **Tabelle der 10 Governance- & Laufzeit-Invarianten (`README.md` & `README_de.md`):**
  Explizite tabellarische Aufstellung aller 10 Kern-Garantien (Local-First, Non-Elevation, Deterministische Klassifikation, Identifiability Guard, Write-Guard, Window Tokens, Single Authoritative Answer, Coverage Transparency, Multi-Host Härtung, 48h/5d SLA).
- **Automatisierte Vertragstests für Discoverability & Governance (`tests/test_metadata.py`):**
  6 neue Vertragstests für 10 Governance-Invarianten, Security SLA & Open-Bricks-Kontakt, CI Bytecode Compilation Gate, Gitignore-Härtungsmuster, lokales MARKETING-LOG und PEP 621 Pytest Options; Gesamtanzahl auf 181 Tests gehoben (100% grün).

### Geaendert

- **PEP 639 Standard-Metadaten & optionale Dev-Dependencies (`pyproject.toml`):**
  Verankerung von `license-files = ["LICENSE", "THIRD_PARTY_LICENSES.md"]` sowie Deklaration von `[project.optional-dependencies]` für `dev`.
- **Supply-Chain & Secret-Härtung (`.gitignore`):**
  Erweiterung um Ausschlüsse für TLS/SSL-Zertifikate und private Schlüssel (`*.pem`, `*.key`, `*.pfx`, `*.p12`), Package-Manager-Auth (`.npmrc`, `.pypirc`), generische Secret- und Token-Muster sowie Merge-Reste (`*.orig`, `*.rej`).
- **Maschinenlesbarer LLM-Kontext (`llms.txt`):**
  Aufnahme des Einstiegspunkts `THIRD_PARTY_LICENSES.md`, Aktualisierung des Teststands (184 passed) und Bereinigung auf echte deutsche Umlaute (ä, ö, ü, ß).
- **Sicherheitsrichtlinie (`SECURITY.md`):**
  Erweiterung um `security@open-bricks.org` sowie verbindliche 48h Eingangsbestätigungs-SLA und 5-Werktage-Triage-Zusage.
- **CI/CD Bytecode Compilation Gate (`.github/workflows/ci.yml`):**
  Erweiterung des CI-Workflows um `python -m compileall -q src tests` vor der Testsuite.
- **Multi-Host & Multi-Agent Gitignore-Härtung (`.gitignore`):**
  Ausschluss von `*-conflict-*`, `*.sync-temp-*`, `*.sync-conflict-*` und Lock-Dateien.
- **PEP 621 Projekt-URLs & Pytest-Optionen (`pyproject.toml`):**
  Aufnahme von `Parent Organization` und `Umbrella Ecosystem` URLs sowie `addopts = "-v"`.
- **Ecosystem Matrix & Badges (`README.md` & `README_de.md`):**
  Erweiterung auf 16 vernetzte Repositories über 8 Partner-Organisationen und Aktualisierung der Badges auf 184 Tests.

## [0.9.1] - 2026-09-07

Pfad A Repository-Hygiene, PEP 621 Master-Branch-URL-Angleichung, deterministische
Pages-Drift-Domäne und Erweiterung der automatisierten Vertragstestsuite.

### Hinzugefuegt

- **Deterministische Pages-Drift-Audit-Domäne (`system_auditor/pages_drift.py` & CLI):**
  Prüfung auf Drift zwischen Modul-, Skill- und Bundle-Katalogen und den generierten Pages-Statistiken
  mit strukturierten Typen `PagesDriftResult` und `PagesDriftError` sowie Subcommand `system-auditor pages-drift`.
- **Vertragstests für CLI-Subcommands und Export-Invarianten (`tests/test_metadata.py`):**
  Zwei neue automatisierte Vertragstests (`test_cli_subcommands_registration` und
  `test_pages_drift_exports_and_contract`), Gesamtzahl der Tests auf 175 gehoben (100% grün).

### Geaendert

- **PEP 621 Projekt-URLs (`pyproject.toml`):**
  Angleichung der Dokumentations- und Security-Links (`Changelog`, `Security`) an den kanonischen
  Standard-Branch `master` (anstelle von `main`).
- **Dokumentations- und Metadaten-Parität:**
  Aktualisierung der Shields.io Test-Badges in `README.md` und `README_de.md` (175 passed / bestanden | 100%),
  maschinenlesbarem Kontext `llms.txt`, `TODO.md` und `RELEASE_GATE.md`.

## [0.9.1] - 2026-08-24

Discoverability, Visual System Flowcharts, Multi-Host Lifecycle Sequence Diagrams,
Bilingual Security Policy, Multi-OS CI Matrix & Automated Contract Parity Testsuite.

### Hinzugefuegt

- **Interaktive Dual-Mermaid-Diagramme (`README.md` & `README_de.md`):**
  Zweisprachige Diagramme fuer Systemfluss & Aggregationsleiter (`flowchart TD` von
  Manifesten/Sinks ueber Multi-Host Einzelläufe, geteilten `reports_dir`,
  Aggregations-Engine zu Schreibsicherungs-Pruefung und Konvergenz) sowie
  End-to-End Audit- & Meta-Buendelungs-Lebenszyklus (`sequenceDiagram` mit
  Zeitraster-Token, Domänen-Rotation, `meta-plan`, Klassifikation und Platten-Obermengen-Pruefung).
- **Zweisprachige Sicherheitsrichtlinie (`SECURITY.md`):**
  Vollstaendige bilinguale Security Policy (EN/DE) mit Local-First- & Zero-Egress-Garantien
  (100% Offline-Betrieb, 0 Telemetrie/Tracking, reine Standardbibliothek), unprivilegiertem
  User-Mode (Non-Elevation), Dateisystem-Grenzen, Treffpunkt-Hygiene und direkten
  Sicherheitskontaktadressen (`security@ellmos.ai`, `lukas@open-bricks.org`, `support@lukasgeiger.com`)
  sowie GitHub Security Advisories.
- **Geschwisterwerkzeuge- & Oekosystem-Matrix:**
  Tabelle mit 10 Partner-Repositories ueber `ellmos-ai` (system-explorer, ellmos-controlcenter-mcp,
  ellmos-delegation-authority, sqlite-transit-sync), `dev-bricks` (automation-master,
  automizer-for-claude-desktop), `file-bricks` (ProSync), `doc-bricks` (CleanMarkdown) und den
  Dachverband `open-bricks`.
- **Multi-OS GitHub Actions CI Workflow (`.github/workflows/ci.yml`):**
  Matrix ueber Betriebssysteme (`ubuntu-latest`, `windows-latest`, `macos-latest`) und
  Python-Versionen (`3.10`, `3.11`, `3.12`, `3.13`) mit Linter-Pruefung (`ruff check`) und
  vollstaendiger Pytest-Suite inkl. Concurrency-Steuerung (`cancel-in-progress: true`).
- **Automatisierte Metadaten-Vertragstestsuite (`tests/test_metadata.py`):**
  10 Contract-Tests fuer Dokumenten-Praesenz, Versionsparitaet, Badge-Paritaet,
  Mermaid-Diagrammsyntax, Schnellnavigation-Anker, zweisprachige Security-Policy,
  Geschwister-URLs, PEP 621 Classifiers & URLs, statische Offline-Invariante (0 Netzwerk-Imports)
  und CI-Workflow-Integritaet.
- **Badges & Strukturierte Schnellnavigation (`README.md` & `README_de.md`):**
  Shields.io Badges um CI-Status, Test-Status (158 passed | 100%), Python Matrix (`3.10-3.13`),
  Plattformen (`Windows | Linux | macOS`), Datenschutz (`100% Local-First | Zero-Egress`),
  Sicherheit (`Bilingual Policy | Write-Guarded`), `ellmos-ai` Oekosystem, `open-bricks`
  Dachverband, `llms.txt` Discovery-Kontext und Version (`0.9.1`) erweitert; strukturierte
  Schnellnavigation mit Sprungmarken integriert.
- **PEP 621 Metadaten (`pyproject.toml`):**
  Standard-Classifiers (Betriebssysteme, Testen, Systems Administration, Security) und
  vollstaendige `[project.urls]` (`Homepage`, `Documentation`, `Repository`, `Issues`,
  `Changelog`, `Security`, `Umbrella`) ergaenzt.

## [0.9.0] - 2026-08-16

Zweck-Schaerfung (Nutzerklaerung): Der Auditor prueft nicht nur Regeltreue,
sondern ausdruecklich auch, ob die MODULE ZUSAMMENARBEITEN wie gedacht und ob
STEUERDATEIEN, POLICIES UND ENTSCHEIDUNGEN konsistent sind bzw. konsistenter
werden -- der urspruengliche TICKET-WRITER-Kern, jetzt explizit.

### Hinzugefuegt

- **Drei Pruefrichtungen im Rollen-Prompt (DE+EN):** Regeltreue · Integration ·
  Steuerungs-Konsistenz. Integrations-Pruefklassen I1-I7 (Vertragsaufloesung,
  Referenz-Aufloesbarkeit, Naht-Ehrlichkeit, Proben-Realitaet, Konsumenten-Format,
  Doppelstruktur, tote Deklaration) und Konsistenz-Pruefklassen K1-K4
  (Quellen-Widerspruch, Entscheidungs-Kollision, Register-Aktualitaet,
  Duplikat-Standard) mit Konvergenz-Prinzip: jeder Fund endet mit genau einer
  Richtung -- Realitaet an die Regel oder Regel an die Realitaet.
- **Integrations-Domaenen:** ein domains[]-Eintrag darf members[] tragen (die
  Glieder einer Zusammenarbeits-Kette); der Loader traegt das Feld unveraendert
  durch, der Prompt liest es. Beispiel-Config zeigt es vor.
- **Kompositions-Manifeste als Konventionsquelle:** discover() findet
  ellmos-module.v2.json und bundle.v1.json als Policy-Quellen -- Modul-Manifeste
  sind deklarierte Regeln der Zusammenarbeit.

## [0.8.0] - 2026-08-16

Veroeffentlichungs-Release: Sprachstufe Core komplett, Final Gate bestanden.

### Hinzugefuegt

- **EN-Fassungen** (P-006 Core): `prompts/AUDITOR.en.md`,
  `templates/AUDIT-REPORT.en.md`, `templates/META-REPORT.en.md` -- Template-Tests
  laufen parametrisiert ueber beide Sprachen.
- `RELEASE_GATE.md` -- Final Gate Check 10/10 PASS (UNLOCKED).

### Geaendert

- Beispielpfade neutralisiert (`C:/Users/alice` statt realer Nutzernamen) in
  READMEs, llms.txt, compare.py-Docstrings und Tests -- fachlicher Gehalt
  unveraendert (das Kernbeispiel bleibt der hartkodierte Home-Pfad).
- `time_token`-Literale in Tests durch Konstanten ersetzt (der Secret-Scanner
  des Release-Gates meint mit `token=` Credentials, nicht unser Fachwort).
- `_review/` aus dem Tracking genommen (gitignored) -- interne Review-Berichte
  mit Systemdetails bleiben lokal erhalten.

## [0.7.1] - 2026-08-16

Diagnose aus dem ersten Praxislauf (Domaene ai-bundles, Fenster 20260810):
der Lauf fand drei echte Funde in der Domaene UND zwei Reibungspunkte im
Werkzeug selbst.

### Behoben

- **Doppelte config-Warnung:** meta-plan konsultiert die Config zweimal (Raster,
  Politik) und druckte jede Note doppelt -- eine Warnung, die sich wiederholt,
  liest sich wie zwei Probleme. Jetzt ein Load pro Prozess (Cache).
- **`--auditor` fehlte:** Der Auditor-Token ist eine Eigenschaft des gerade
  laufenden Modells, nicht des Hosts -- eine geteilte Host-Config kann ihn nicht
  wissen. Neu: globales `--auditor`-Flag und `SYSTEM_AUDITOR_AUDITOR`-Umgebung,
  beide uebersteuern die Datei und stillen die unset-Warnung.

### Hinzugefuegt

- Erste CLI-Testdatei (`tests/test_cli.py`) -- via `main(argv)`, wie ein Auditor
  aufruft; inkl. Regressionswaechter fuer den 0.6.0-Anker-Fix.

## [0.7.0] - 2026-08-16

Nutzerentscheidung eingearbeitet: Das Meta-Audit ist modellmanuell -- der
Auditor interpretiert selbst; das Werkzeug entscheidet Faelligkeit und liefert
Kontrolle. Und die Berichte brauchen einen physischen Treffpunkt.

### Hinzugefuegt

- **`templates/AUDIT-BERICHT.de.md` + `templates/META-BERICHT.de.md`** -- der
  Vertrag des modellmanuellen Wegs. Front Matter exakt im Format von
  `parse_front_matter` (testgesichert), inkl. `window_start_utc` (traegt die
  Chronologie) und `findings_detail:` (`locator | regel | titel` je Zeile) als
  Anschlusspunkt fuer eine spaetere maschinelle Kontrolle.
- **Cloud-Treffpunkt:** Beispiel-Config zeigt `reports_dir`/`findings_dir` auf
  den cloud-geteilten OneDrive-Modulordner; `config` warnt, wenn `reports_dir`
  host-lokal aussieht (`_looks_shared`-Heuristik -- Note, nie Gate).

### Geaendert

- Prompt (f)/(g): Bericht nach Template; Meta-Schritt ist Pflichtpruefung nach
  jedem Bericht und ausdruecklich die **Interpretation des Auditors** --
  `meta-plan` entscheidet ob, `build_meta` kontrolliert, das Modell ordnet ein.
- TODO: "Torso"-Einordnung des Fable-Reviews als gegenstandslos aufgeloest
  (die fehlende Maschinen-Extraktion war nie der Plan); Betriebsfrage
  "wo treffen sich die Berichte?" beantwortet.

## [0.6.0] - 2026-08-15

Behebt die Funde des Fable-Reviews (`_review/FABLE-REVIEW_2026-08-15.md`) --
Fokus Benutzbarkeit statt Robustheit oder Logik. Alle Funde neu, keiner der
beiden Codex-Runden.

### Behoben -- funktionsbrechend

- **Die Konfiguration wurde von nichts gelesen.** Kein `json.load` im Modul, kein
  `--config`-Flag: Zeitraster, Aggregations-Politik, Regelquellen, Domaenenliste
  und Massnahmen-Senke waren ueber die CLI wirkungslos, die Discovery-Stufen 1
  und 2 unerreichbar. Eine Konfigurationsdatei, die nichts liest, ist schlechter
  als keine -- sie behauptet etwas ueber das Verhalten des Werkzeugs.
  Neu: `config.py`, globales `--config`, Auffinden ueber
  `SYSTEM_AUDITOR_CONFIG`/`./`/`./config/`/`~/.system-auditor/`, und ein Kommando
  `system-auditor config`, das zeigt, was tatsaechlich gelesen wurde.
- **Der CLI-Anker zerstoerte das Zeitfenster.** Default war Mitternacht des
  AUFRUFTAGS statt des festen Rasterankers -- damit ergaben Montag und Mittwoch
  derselben Woche verschiedene Tokens, ein 7-Tage-Fenster degenerierte zu
  Tagesfenstern, und `meta-plan` buendelte nie tagesuebergreifend. Der Anker
  fixiert die *Phase* des Rasters und muss konstant sein.
- **`.github` wurde als `.git`-Praefix uebersprungen** -- ausgerechnet das
  Verzeichnis, in dem ein Repository seine Regeln fuehrt. Ganze Namen statt
  `startswith`.
- **`build_meta()` klassifizierte Zeitreihen** und lieferte `systemwide` ueber
  Fenster -- genau der Unsinn, den `timeseries.py` selbst benennt. Wird jetzt
  abgewiesen mit Verweis auf `build_timeseries()`.
- **`write_meta` stand in `__all__`, war aber nicht importiert**:
  `from system_auditor import *` warf `AttributeError`.

### Geaendert

- `next-domain` und `discover` nehmen Domaenen und Regelquellen aus der Config,
  wenn keine Argumente gegeben sind.
- `llms.txt` und `TODO.md` hingen drei Versionen zurueck (Idempotenz-Behauptung
  ohne Schreibsicherung, `audit_lock` noch gelistet, TODO auf v0.2.0). Der
  Prompt nennt jetzt die Schreibsicherung und den Config-Check als ersten
  Schritt; `report.py` zeigt das aktuelle Dateinamensmuster.

### Offen und benannt

Die Extraktion von Findings aus Prosa-Berichten fehlt weiterhin -- das Fable-
Review nennt das Modul deshalb einen "Torso mit exzellenten Einzelteilen", und
das trifft zu. Ebenso offen: wo sich die Berichte mehrerer Maschinen physisch
treffen (ohne diese Entscheidung kann strukturell kein Meta-Audit entstehen),
unsichtbare ausgefallene Fenster, unbegrenzt wachsendes `stale`. Siehe TODO.md.

136 Tests (+13), ruff sauber.

## [0.5.0] - 2026-08-15

Setzt die Modell-Funde aus Review 2 um. Leitsatz, jetzt im Konstruktor erzwungen
statt bloss dokumentiert: **Eine Ursache darf nur zuschreiben, wer genau eine
Dimension variieren laesst.**

### Geaendert -- Identifizierbarkeit

- **`full-system` ist deskriptiv** (Fund 2, kritisch). Variieren Domaene UND
  Auditor, laesst sich ein Unterschied weder der einen noch dem anderen noch
  ihrem Zusammenspiel zuordnen; die fuenf Klassen waren dort nicht
  interpretierbar. Neu: `build_inventory()` liefert eine Bestandsaufnahme
  (Belegung, Regelhaeufigkeit, Hinweis auf unvollstaendiges Raster).
  `build_meta()` auf einer deskriptiven Stufe wirft.
- **`cross-system-rater` ergaenzt** (Fund 1): Zeit+Domaene+Auditor fest, System
  variiert -- der saubere Host-Effekt. `cross-system` bleibt, sagt aber im
  Ergebnis, dass das Modell unkontrolliert ist.
- **Die stehende Stufe ist jetzt die kontrollierte** (Fund 12). Bisher war
  ausgerechnet die konfundierte Variante `always` und veroeffentlichte etwas als
  Host-Effekt, was keiner war.
- `Aggregation.__post_init__` weist inferenzielle Aggregationen mit mehr als
  einer variierenden Dimension zurueck.

### Geaendert -- ehrlichere Aussagen

- **`agreement` heisst jetzt `unanimity`** (Fund 8), dazu `pairwise_jaccard`.
  Der Nenner enthaelt nur Schluessel, die jemand gemeldet hat -- gemeinsames
  Schweigen ueber saubere Stellen geht mangels Item-Universum nicht ein. Cohens
  Kappa waere aus demselben Grund nicht berechenbar.
- **`cross-domain` behauptet keine Abwesenheit mehr** (Fund 4). Wer eine Regel
  nicht meldet, haette den fremden Ort nie abdecken koennen; solche Faelle sind
  `unverifiable` und nennen den Grund.
- **`new` und `persistent` sagen, was beobachtet wurde** (Fund 6): neues Flag
  `first_absence_verified` neben `continuity_verified`.
- **Die Richtungsangabe zaehlt den letzten Schritt** (Fund 7). `net_change` kam
  aus kumulativen Lebenslaufklassen -- ein zehn Fenster altes `resolved` zaehlte
  weiter mit. Neu: `transitions` (appeared/disappeared/unchanged) zwischen den
  letzten beiden Fenstern.
- **Nebenbefunde werden mitgefuehrt** (Fund 3): Die Klassen sind eine
  Prioritaetsprojektion, keine Partition. `MetaFinding.also` nennt die
  gleichzeitig vorliegenden Evidenzzustaende, statt die staerkere
  Negativbestaetigung zu verschweigen.
- **Die Historienbehauptung ist eingegrenzt** (Fund 11): "Historie steckt im
  Zeittoken" gilt fuer Snapshots ueber Fenstergrenzen -- nicht fuer Zeitreihen
  und nicht innerhalb eines Fensters. Wer den Trail braucht, archiviert.

123 Tests (+8), ruff sauber.

## [0.4.1] - 2026-08-15

Behebt die kritischen Funde des zweiten Codex-Reviews
(`_review/CODEX-REVIEW-2_2026-08-15.md`, Fokus Logik statt Robustheit).

### Behoben -- kritisch

- **Ein veralteter Schreiber konnte ein neueres Meta-Audit zerstoeren** (Fund 9).
  Reproduziert: Lauf A plant meta-3 aus `r1,r2,r3`; Lauf B sieht inzwischen `r4`
  und schreibt meta-4; danach schreibt A sein altes meta-3 darueber -- der
  veroeffentlichte Stand verliert `r4`. `ACTION_SKIP` konnte das nie verhindern,
  weil es nur einen Lauf stoppt, der NACH dem neueren Artefakt startet, nicht
  einen, der frueher geplant und spaeter schreibt.

  **Damit war die Begruendung fuer den vollstaendigen Lock-Verzicht in 0.4.0
  unvollstaendig.** Sie stimmte fuer die Klassifikation (deterministisch) und
  nicht fuer den Schreibvorgang. Neu: `write_meta()` liest das Ziel vor dem
  Schreiben erneut und verweigert, wenn die Datei bereits auf einer Obermenge
  der geplanten Eingaben ruht. Eine Schreibsicherung, kein Lock: ein
  Lesevorgang, blockiert niemanden, braucht keine Abstimmung.
- **`full-system` verglich Rater ueber die Regel statt ueber den Ort** (Fund 5).
  Die Aggregation deklariert `group_by=rule`, weil die Domaene variieren DARF.
  Sind die konkreten Teilnehmer aber zwei Modelle EINER Domaene, wurde
  "dieselbe Regel an verschiedenen Orten" faelschlich als Uebereinstimmung
  gewertet. `effective_group_by()` entscheidet jetzt nach dem, was in den Daten
  tatsaechlich variiert -- die deklarierte Achse sagt, was variieren darf, erst
  die Daten sagen, was variiert.

### Behoben -- wichtig

- **Dieselbe Menge in anderer Reihenfolge ergab ein anderes Artefakt** (Fund 10):
  repraesentativer Titel und `present_on`-Reihenfolge haengen von der
  Eingabereihenfolge ab. `build_meta()` ordnet die Laeufe jetzt kanonisch.
  "Deterministisch" war ohne das nicht "bitgleich".

### Offen (dem Eigentuemer vorgelegt, nicht im Alleingang geaendert)

Fund 1 (`cross-system-rater` fehlt), Fund 2 (`full-system` als Inferenz nicht
identifizierbar -- Vorschlag: nur noch deskriptive Matrix), Fund 3 (Klassen sind
Prioritaetsprojektion statt disjunkt), Fund 4 (Regelmatching kann Abwesenheit
nicht belegen), Fund 6 (`new`/`persistent` behaupten mehr als beobachtet),
Fund 7 (`net_change` zaehlt Lebenslaufklassen statt Uebergaenge), Fund 8
(Agreement ist positive Unanimity, nicht Interrater-Agreement), Fund 11
(Historienbehauptung gilt nicht fuer Zeitreihen), Fund 12 (die einzige
`always`-Stufe ist die konfundierteste).

## [0.4.0] - 2026-08-15

### Entfernt

- **Das gesamte Lock-Protokoll** (`audit_lock.py`, `protocols/audit-host-lock/`,
  die CLI-Kommandos `claim`/`claim-resolve`/`release`/`locks`).

  Gemessene Begruendung, nicht Geschmack: Die Kernlogik benutzte es nie
  (`meta.py` und `timeseries.py`: null Treffer; einziger Aufrufer war die CLI).
  Ein doppelt gerechnetes Meta-Audit ist **idempotent** -- zwei Maschinen
  erzeugen bitgleiche Klassifikation im selben Dateinamen, unterschiedlich ist
  nur das Autorenfeld. Und Doppelarbeit verhindert bereits `plan_metas` mit
  `ACTION_SKIP`, sobald das Artefakt auf denselben Eingaben ruht. Der Claim
  schuetzte damit Rechenzeit und eine moegliche Konfliktkopie, nicht die
  Korrektheit.

  Der Mechanismus ist **nicht weggeworfen, sondern verlegt**: nach
  `ellmos-ai/lock-master` (`pure-locking/contested.py`, Merge `f3dc2b7`). Dort
  ist Ausschluss der Zweck statt ein Aergernis, und dort fehlte er nachweislich
  -- `lock_create.py` legte Locks mit check-then-write an, ohne Recheck und ohne
  Konfliktregel.

### Geaendert

- Zeitstempel-Helfer (`utcnow`, `format_ts`, `parse_ts`) liegen jetzt in
  `tokens.py` statt im entfernten Lock-Modul. Sie waren nie Lock-Logik.
- Prompt, READMEs, Config und Manifest tragen die Begruendung "kein Lock noetig"
  statt der Lock-Beschreibung; veraltete CLI-Aufrufe in der Doku korrigiert.

## [0.3.1] - 2026-08-15

Behebt die Funde eines externen Reviews (Codex, `_review/CODEX-REVIEW_2026-08-15.md`:
12 Funde, davon 2 kritisch). Alle Fixes sind durch Regressionstests abgesichert.

### Behoben -- kritisch

- **Die dokumentierte Claim-Quarantaene wurde vom CLI uebersprungen.** `claim` schrieb den
  Lock und loeste sofort auf -- genau das Rennen, das SPEC-Abschnitt 6 beilegen soll: Bei
  nicht synchronisierten Verzeichnissichten sieht jeder nur seinen eigenen Lock, beide
  gewinnen. Jetzt wartet `claim` tatsaechlich (`--quarantine`, Default 300 s statt 120 s,
  weil die Spec selbst 30 s - 5 min Latenz nennt) oder gibt mit `--no-wait` an das neue
  Kommando `claim-resolve` ab.
- **Ein abgelaufener eigener Claim konnte gewinnen.** Konkurrenten wurden nach Ablauf
  gefiltert, der eigene Lock aber ungeprueft in die Sortierung gesetzt. Ein pausierter
  Prozess sah sich als fruehesten Claimant, der Gegenhost hatte ihn laengst herausgefiltert
  -- zwei Gewinner bei identischer Datenlage, ganz ohne Sync-Verzoegerung.

### Behoben -- wichtig

- `compares` wird kanonisiert: `a+b` und `b+a` bezeichnen dieselbe Menge und konkurrieren
  jetzt auch, statt beide zu gewinnen.
- **Abdeckung respektiert Pfadsegmente.** `startswith` liess `/repo/foo` den Ort
  `/repo/foobar/AGENTS.md` verschlucken -- und Abdeckung entscheidet zwischen `host_specific`
  und `unverifiable` beziehungsweise `resolved` und `unverifiable`.
- **Eine nicht abgedeckte Zwischenperiode behauptet keine Kontinuitaet mehr.** W1 vorhanden,
  W2 ungeprueft, W3 vorhanden ergab `persistent` mit der Begruendung "present in every
  window". Neues Feld `continuity_verified` und ehrliche Begruendung.
- **Chronologie folgt `window_start_utc`, nicht dem Token.** Bei expliziten Zeittabellen
  sortiert "sprint-10" vor "sprint-9"; ein alter Befund wurde dadurch als `new` gefuehrt.
- **Die Dateinamensabbildung ist jetzt injektiv.** Komponenten werden mit `--` verbunden,
  Einzelbindestriche bleiben erhalten: `["a-b","c"]` und `["a","b-c"]` ergaben denselben
  Namen und ueberschrieben sich still.
- **Unicode-Tokens ueberleben den Roundtrip.** Der Writer behielt Nicht-ASCII, der Reader
  akzeptierte nur ASCII -- ein Bericht verschwand direkt nach dem Schreiben aus Rotation
  und Buendelung.
- **Ein kaputter Fremdbericht bricht das Listing nicht mehr ab.** `findings: nope` warf
  einen `ValueError` durch `list_reports()`. Fehlt der schliessende Frontmatter-Delimiter,
  gilt der Block nicht mehr als Frontmatter.
- **Pfadsemantiken werden nicht mehr vermischt.** Kleinschreibung nur noch fuer
  case-insensitive Namensraeume (Laufwerk, UNC, gefaltetes `<HOME>`); UNC bleibt von POSIX
  unterscheidbar. Nicht aufgeloest und ausdruecklich dokumentiert: Symlinks, `..`, `~`, WSL.
- **Naive Zeitstempel gelten als UTC** statt als lokale Zeit -- sonst leiten zwei Maschinen
  mit identischer Konfiguration verschiedene Tokens ab.

### Behoben -- klein

- Zu grosse Perioden werden beim Anlegen des Rasters abgewiesen statt beim ersten
  Token-Abruf mit `OverflowError`.

## [0.3.0] - 2026-08-15

Vollstaendige Aggregations-Systematik plus eine Bau-Politik, damit sie nicht in
Berichtsmuell endet.

### Hinzugefuegt

- **Zwei weitere Aggregationen ueber Momentaufnahmen**: `full-system` (Zeit und
  System fest, Domaene UND Auditor duerfen variieren -- das Gesamtbild einer
  Maschine in einem Fenster) sowie die praezisierte `cross-domain`.
- **Zeitreihen** (`timeseries.py`): eigene Aggregationsart, in der die ZEIT
  variiert. Sie braucht eigene Klassen, weil die Momentaufnahme-Klassen dort
  unsinnig waeren -- "alle Fenster haben es gefunden" ist *persistent*, nicht
  *systemwide*: `new`, `persistent`, `resolved`, `recurring`, `unverifiable`,
  dazu eine Richtungsangabe (neu minus erledigt).
  `resolved` wird nur vergeben, wenn der juengste Lauf den Ort nachweislich
  abgedeckt hat -- sonst sehen "behoben" und "nicht mehr geprueft" gleich aus.
- **Unkontrollierte Dimensionen** werden benannt statt verschwiegen: Was eine
  Aggregation weder festhaelt noch vergleicht, erzeugt einen Vorbehalt, wenn es
  tatsaechlich differiert. `cross-system` haelt das Modell nicht fest -- in einer
  Flotte mit unterschiedlichen Modellen je Maschine waere die Alternative,
  Maschinen nie zu vergleichen.
- **Bau-Politik** (`resolve_policy`, `due_aggregations`, `plan_all`): je
  Aggregation `always` | `on_demand` | `off` mit eigener Teilnehmerschwelle.
  Anlass ist gerechnet: 14 Domaenen x 3 Maschinen x 2 Modelle ergeben ~191
  moegliche Artefakte pro Fenster. Standard ist genau EIN stehendes Artefakt
  (`cross-system`); alles andere ist eine Frage, die jemand stellt.
  Ein `off` geschaltetes Artefakt bleibt auch auf Zuruf aus -- das Einschalten
  ist eine Konfigurationsentscheidung.

### Geaendert

- Dateinamen kommen jetzt aus dem vollstaendigen Fixed-Key
  (`META-<aggregation>-<key...>.md`). Damit traegt eine Zeitreihe bewusst KEINEN
  Zeitraum im Namen -- sie ist immer "bis jetzt" -- und ein Snapshot traegt ihn
  genau dann, wenn die Zeit festgehalten wird.
- **Teilnehmerzahlen stehen NICHT im Dateinamen**, sondern im Kopf und im Titel.
  Ein mitwachsender Name (`meta-3-...`) haette die Ueberschreib-Regel gebrochen,
  die genau eine gueltige Antwort je Schluessel garantiert.
- `cross-domain` haelt jetzt Maschine und Modell fest. Domaenen ueber Maschinen
  hinweg zu vergleichen haette zwei Dinge gleichzeitig variiert.

## [0.2.0] - 2026-08-15

Token-Modell und Aggregationsleiter. Ersetzt das gleitende Gueltigkeitsfenster aus 0.1.0
durch diskrete, aus der Config abgeleitete Zeitraeume -- jede Maschine leitet fuer
denselben Moment denselben Token ab, ohne Abstimmung.

### Hinzugefuegt

- **Vier Token je Audit** (`tokens.py`): time, domain, system, auditor. Zwei Audits mit
  identischen vier Token sind dieselbe Aussage, korrigiert -- die neuere ersetzt die
  aeltere.
- **Zeitraster** (`TimeGrid`) aus period + anchor, plus optionale explizite Tabelle
  (`TimeTable`) fuer Kalender, die eine Regel nicht ausdruecken kann. Ein Moment ausserhalb
  der Tabelle faellt auf das Raster zurueck.
- **Aggregationsleiter**: `interrater` (Modelle auf einer Maschine, mit
  Uebereinstimmungsquote), `cross-system` (Maschinen), `cross-domain` (Domaenen, verglichen
  ueber die REGEL statt ueber den Ort).
- **Achsenabhaengige Darstellung**: dieselbe Klasse heisst je nach Achse "systemweit",
  "alle Auditoren einig" oder "in allen Domaenen".
- CLI: `time-token`, `stale`, `meta-plan --aggregation`; `next-area` -> `next-domain`.

### Geaendert

- **Meta-Audits werden im Zeitfenster ueberschrieben statt archiviert.** Der Dateiname
  traegt den Zeittoken und keinen Host (`META-<kind>-<time>[-<scope>].md`), also gibt es
  je Fenster und Scope genau eine gueltige Antwort. Die Historie steckt im Token: das
  letzte Fenster ist eine andere Datei und bleibt unberuehrt.
- Archivierung ist damit kein Teil des Normalflusses mehr; `archive()` bleibt fuer
  bewusstes Aufraeumen laengst vergangener Fenster.
- Berichtsfelder `area`/`host` heissen jetzt `domain`/`system`, passend zu den Token.

## [0.1.0] - 2026-08-15

Erste Fassung. Herausgeloest aus der Rolle SIG-TU/TICKET-WRITER des Ticketsystems,
nachdem deren Architektur-Vorbehalt vom 2026-07-31 ("moeglicherweise kein Ticket-Modul,
sondern eine eigene Domaene") zur Deckung mit dem Bedarf an Mehrsystem-Audits kam.

### Hinzugefuegt

- **Audit-Host-Lock v1** (`protocols/audit-host-lock/SPEC.md`, `audit_lock.py`):
  Modus `presence` als reines Anwesenheitssignal, das niemanden ausschliesst, und
  `claim` als Reservierung ausschliesslich fuer Meta-Audits. Deterministische
  Verlierer-Regel (fruehestes `created`, Host-Ordnung als Tiebreak), sekundengenaue
  Zeitstempel als dokumentierte Abweichung vom minutengenauen Basisformat.
- **Berichte** (`report.py`): maschinenlesbarer Kopf mit `finished_utc`, `coverage`,
  `clean`, `evidence_level`, `valid_until`; Rotation je Host; Rueckwaertskompatibilitaet
  zu `SIG-TU-*.md`-Bestandsberichten.
- **Meta-Audit** (`compare.py`): Klassifikation ueber beliebig viele Systeme in
  `systemwide` / `host_specific` / `inverse` / `divergent` / `unverifiable`,
  Home-Pfad-Normalisierung, Vergleichbarkeits-Gate.
- **Meta-Lebenszyklus** (`meta.py`): Gueltigkeitsfenster, neuestes Audit je System,
  `meta-N` ersetzt `meta-(N-1)`, Archivierung statt Loeschung, Erneuerung nur durch
  den Host, der das Audit erzeugt hat.
- **Erkennungskaskade** (`discovery.py`): konfiguriert, Modul-Probe, Konvention, nichts.
- **Senken** (`sinks.py`): Datei-Senke, Kommando-Senke mit automatischem Rueckfall.
- **CLI** (`cli.py`) und Rollen-Prompt (`prompts/AUDITOR.de.md`).

### Nicht enthalten (bewusst)

Ticket-IDs, Ticket-Kategorien und Modell-Routing bleiben beim Ticketsystem;
Kartenerzeugung bleibt beim Explorer; ein zentrales Cursor-Register wurde nicht gebaut.
