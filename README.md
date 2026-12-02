# Bewerbungen – automatischer Job-Scanner

Ein kleiner Workflow, der jeden Morgen passende Einstiegsstellen im Raum Mühlacker / Pforzheim / Stuttgart / Karlsruhe / Heilbronn findet (Kernregion 50 km, erweitert bis 100 km).

**So funktioniert es**

1. **GitHub Actions** (`.github/workflows/jobsuche.yml`) startet täglich um ca. 6:30 Uhr (und auf Knopfdruck unter *Actions → Jobsuche → Run workflow*).
2. `scanner/scan.py` fragt die öffentliche Schnittstelle der Jobbörse der Bundesagentur für Arbeit mit allen Suchbegriffen aus `config.yaml` ab, filtert Senior-, Werkstudenten- und Praktikumsstellen heraus und vergibt einen Score nach Schlagwörtern im Titel.
3. Ergebnisse landen in `data/jobs.json` (alle aktuellen Treffer), `data/neu/<Datum>.md` (neu seit gestern) und unten in dieser README.
4. Eine tägliche Claude-Aufgabe liest `data/jobs.json`, ergänzt eigene Websuchen, prüft die Bewerbungsliste auf Duplikate und bereitet für die besten Stellen fertige Anschreiben vor (lokal, nicht in diesem Repo).

Suchprofil ändern: `config.yaml` bearbeiten und committen.

Tech: Python, requests, GitHub Actions, Bundesagentur-für-Arbeit-Jobsuche-API, Claude.

<!-- JOBS:START -->
_Stand 2026-12-02: 163 passende Stellen, 19 neu seit dem letzten Lauf._

## Top-Treffer

60 Stellen

| Score | Stelle | Firma | Ort | km | Veröffentlicht |
|---|---|---|---|---|---|
| 10 | [(Junior) Consultant Digitalisierung & Prozesse im Public Sector (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004058242-S) | BearingPoint  GmbH | 70174 Stuttgart | 30 | 2026-11-23 |
| 7 | [Junior Consultant - Projektmgmt / Prozesse / Software (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12288-5008043566-S) | Workwise GmbH | 70192 Stuttgart | 29 | 2026-11-23 |
| 7 | [(Junior) Consultant Generative AI (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004058235-S) | BearingPoint  GmbH | 70174 Stuttgart | 30 | 2026-11-23 |
| 7 | [(Junior) Consultant Supply Chain Management (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004058318-S) | BearingPoint  GmbH | 70174 Stuttgart | 30 | 2026-11-23 |
| 7 | [Consultant Public Health - Schwerpunkt Healthcare Digitalisierung & KI (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/18989-986960748-S) | PricewaterhouseCoopers GmbH WPG | 70174 Stuttgart | 30 | 2026-11-27 |
| 6 | [(Junior) Consultant Digitale Lösungen (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004058261-S) | BearingPoint  GmbH | 70174 Stuttgart | 30 | 2026-11-23 |
| 6 | [(Junior) Consultant Digital Transformation Banking (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004058306-S) | BearingPoint  GmbH | 70174 Stuttgart | 30 | 2026-11-23 |
| 6 | [(Junior) Consultant Digital Marketing, Sales & Customer Services (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004058264-S) | BearingPoint  GmbH | 70174 Stuttgart | 30 | 2026-11-23 |
| 6 | [Junior Projektmanager (m/w/d) Automotive](https://www.arbeitsagentur.de/jobsuche/jobdetail/12265-348796_JB5305069-S) | Ferchau GmbH Karlsruhe Mobility | 76135 Karlsruhe, Baden | 35 | 2026-11-24 |
| 5 | [(Junior-) Software-Projektmanager (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/14820-0068854255-S) | HESS Cash Systems GmbH | 71106 Magstadt | 25 | 2026-11-19 |
| 5 | [(Junior) Personalberater / Recruitment Consultant (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12288-5011396863-S) | Harvey Nash GmbH | 70174 Stuttgart | 30 | 2026-11-26 |
| 5 | [Junior Consultant (m/w/d) Bereich Asset- und Risikomanag ...](https://www.arbeitsagentur.de/jobsuche/jobdetail/13884-168234-S) | Preyer GmbH | Stuttgart | 30 | 2026-11-20 |
| 5 | [(Junior) Consultant Datenmanagement / Facility Management (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004058292-S) | BearingPoint  GmbH | 70174 Stuttgart | 30 | 2026-11-23 |
| 5 | [(Junior) Consultant IT Service Management (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004057406-S) | BearingPoint  GmbH | 70174 Stuttgart | 30 | 2026-11-23 |
| 5 | [(Junior) Consultant / Anti-Financial Crime & Compliance (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004058316-S) | BearingPoint  GmbH | 70174 Stuttgart | 30 | 2026-11-23 |
| 5 | [(Junior) Consultant Microsoft / Modern Work & Cloud (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004057313-S) | BearingPoint  GmbH | 70174 Stuttgart | 30 | 2026-11-23 |
| 5 | [Consultant Public Sector Transformation, Infrastrukturförderung und Digitalisierung (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/18989-986961195-S) | PricewaterhouseCoopers GmbH WPG | 70174 Stuttgart | 30 | 2026-11-27 |
| 5 | [Consultant IT & Prozesse - Automotive (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/18989-986960685-S) | PricewaterhouseCoopers GmbH WPG | 70174 Stuttgart | 30 | 2026-11-27 |
| 5 | [Trainee Process Development Operations Financial Markets (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/15107-44603770-1130-S) | Landesbank Baden-Württemberg ADöR | 70173 Stuttgart | 30 | 2026-12-01 |
| 5 | [(Junior) Consultant (m/w/d) Corporate Finance & M&A – Energie und Infrastruktur](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004040447-S) | Becker Büttner Held PartG mbB Becker Büttner Held Becker Büttner Held | 70565 Stuttgart | 31 | 2026-11-19 |
| 5 | [(Junior) Consultant (m/w/d) Corporate Finance & M&A - Energie und Infrastruktur in Stuttgart](https://www.arbeitsagentur.de/jobsuche/jobdetail/12117-YF-54597-YF-S) | Becker Büttner Held Rechtsanwälte Steuerberater Unternehmensberater PartGmbB | 70565 Stuttgart | 32 | 2026-11-19 |
| 5 | [MINT-Absolvent als Business Analyst (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/15719-44579879-1118-S) | Allianz Deutschland AG | 70565 Stuttgart | 32 | 2026-11-19 |
| 5 | [(Junior) Projektmanager Industriebau (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/19220-e8341f84a7739682-S) | Lidl Dienstleistung GmbH & Co. KG | 74206 Bad Wimpfen | 38 | 2026-11-27 |
| 5 | [(Junior) Consultant IT-Risk & Compliance (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004052076-S) | Halbauer GmbH | Neckarsulm | 40 | 2026-11-23 |
| 5 | [Junior Financial Consultant - Kundenaufbau / Finanzkonzepte (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12288-5009123673-S) | MLP Finanzberatung SE | 69168 Wiesloch | 40 | 2026-11-23 |
| 5 | [Projektleiter (m/w/d) /Projektmanager Digitalisierung](https://www.arbeitsagentur.de/jobsuche/jobdetail/14751-403A303-S) | HeRa Consulting GmbH | 69126 Heidelberg, Neckar | 49 | 2026-12-01 |
| 5 | [IT-Projektmanager - Digitalisierung (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12288-5009148322-S) | DIS AG Germany | 69124 Heidelberg, Neckar | 50 | 2026-11-23 |
| 4 | [Betriebswirt, Wirtschaftsingenieur - Prozessmanagement (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/14225-b7266128c26fad85-S) | Müller - Die lila Logistik Service GmbH | 71691 Freiberg am Neckar | 27 | 2026-11-25 |
| 4 | [IT-Consultant Supply Chain Forecasting (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12787-274322181126-S) | dmTECH GmbH | 76227 Karlsruhe, Baden | 29 | 2026-11-19 |
| 4 | [Consultant IT & Prozesse (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/18989-986961261-S) | PricewaterhouseCoopers GmbH WPG | 70174 Stuttgart | 30 | 2026-11-27 |
| 4 | [Consultant Projektmanagement Public Sector (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/18989-986960105-S) | PricewaterhouseCoopers GmbH WPG | 70174 Stuttgart | 30 | 2026-11-27 |
| 4 | [Consultant Tax Tech- und Prozessberatung (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/18989-986960611-S) | PricewaterhouseCoopers GmbH WPG | 70174 Stuttgart | 30 | 2026-11-27 |
| 4 | [Consultant Low Code Development Public Sector (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/18989-986960415-S) | PricewaterhouseCoopers GmbH WPG | 70174 Stuttgart | 30 | 2026-11-27 |
| 4 | [DACH Consultant Digitized Processes - SCM & Logistics Operations - Ettlingen](https://www.arbeitsagentur.de/jobsuche/jobdetail/13644-314942-S) | PROMATIS software | 76275 Ettlingen | 33 | 2026-11-21 |
| 4 | [EY-Parthenon Berater AI Transformation - Strategy and Transactions (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/15548-1659515-1-S) | EY Strategy & Transactions GmbH | 70629 Stuttgart | 38 | 2026-12-01 |
| 3 | [(Junior) Projektleiter Elektrotechnik (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12265-326077_JB5303882-S) | FERCHAU GmbH Niederlassung Heilbronn | 74321 Bietigheim-Bissingen | 20 | 2026-11-23 |
| 3 | [Trainee im Bautenschutz (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/14456-k11173.28964-S) | Tricosal Heinrich Schmid GmbH & Co. KG | 71106 Magstadt | 24 | 2026-11-25 |
| 3 | [Referent der Geschäftsführung Technologie und Digitalisierung (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/13644-315143-S) | SCHUNK | 74348 Lauffen am Neckar | 27 | 2026-11-25 |
| 3 | [Consultant IKS Beratung & Optimierung (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/18989-986960710-S) | PricewaterhouseCoopers GmbH WPG | 70174 Stuttgart | 30 | 2026-11-27 |
| 3 | [Consultant Digital Transformation - Financial Services (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/18989-986961238-S) | PricewaterhouseCoopers GmbH WPG | 70174 Stuttgart | 30 | 2026-11-27 |
| 3 | [Consultant - IT Beratung Energiewirtschaft (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/18989-986960911-S) | PricewaterhouseCoopers GmbH WPG | 70174 Stuttgart | 30 | 2026-11-27 |
| 3 | [Prozessmanager Bau & Lean Construction (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/13645-286815-S) | MPS Bauplanung | 70173 Stuttgart | 30 | 2026-11-23 |
| 3 | [Trainee zur Büroleitung (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004077205-S) | Mömax Deutschland GmbH & Co. KG | 76139 Karlsruhe, Baden | 31 | 2026-11-26 |
| 3 | [SoftwareOne Deutschland GmbH: DevOps Engineer (gn) Microsoft Power Platform/Copilot Studio (Professi](https://www.arbeitsagentur.de/jobsuche/jobdetail/11956-3100481796166000-S) | SoftwareOne Deutschland GmbH | 70565 Stuttgart | 32 | 2026-12-02 |
| 3 | [IT-Infrastructure Consultant Architekt Digitale Energiewende (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004039398-S) | Schleupen SE | 76275 Ettlingen | 34 | 2026-11-19 |
| 3 | [Trainee Strategisches Management (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/16506-0068871420-S) | Omexom Distribution Management GmbH | 70736 Fellbach, Württemberg | 34 | 2026-11-20 |
| 3 | [Supply Chain Manager (m/w/d) Automotive](https://www.arbeitsagentur.de/jobsuche/jobdetail/12265-348838_JB5305072-S) | Ferchau GmbH Karlsruhe Mobility | 76135 Karlsruhe, Baden | 35 | 2026-11-24 |
| 3 | [(Junior) Projektleiter - Systeme Corporate Services (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/19220-e21d4a113595bbb0-S) | Lidl Dienstleistung GmbH & Co. KG | 74206 Bad Wimpfen | 38 | 2026-12-02 |
| 3 | [Trainee Postproduction Videoschnitte & Grafik (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004034774-S) | Sidney R. Wolff Partner für Gemeinschaftsverpf | 74626 Bretzfeld | 48 | 2026-11-18 |
| 3 | [NTT DATA Business Solutions Global Managed Services GmbH: Junior Tax Manager - DACH Tax Center of Ex](https://www.arbeitsagentur.de/jobsuche/jobdetail/11956-3099211795647600-S) | NTT DATA Business Solutions Global Managed Services GmbH | 69126 Heidelberg, Neckar | 49 | 2026-11-26 |
| 2 | [Projektmanager Vertrieb und Projektmanagement m/w/d](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004084397-S) | TeamPower Personaldienstleistungs GmbH | 75175 Pforzheim | 11 | 2026-11-30 |
| 2 | [Technical Consultant PDM/PLM (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/13644-315372-S) | Inneo | 71277 Rutesheim | 16 | 2026-11-28 |
| 2 | [Supplier Performance Manager (m/w/d) - Lieferantenqualität & Prozessoptimierung](https://www.arbeitsagentur.de/jobsuche/jobdetail/12438-13934637-S) | expertum GmbH | 71254 Ditzingen | 18 | 2026-11-23 |
| 2 | [IT-Consultant (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/11858-SDE-134326-STA-S) | ITventive AG | 71634 Ludwigsburg, Württemberg | 24 | 2026-11-23 |
| 2 | [Mitarbeiter internes Projektmanagement (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004080860-S) | Haux-Life-Support GmbH | 76307 Karlsbad | 26 | 2026-11-27 |
| 2 | [Prozessmanager Marktlogistik (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12787-274797271126-S) | dm-drogerie markt GmbH + Co.KG | 76227 Karlsruhe, Baden | 29 | 2026-11-27 |
| 2 | [Supply Chain Experte (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12787-274662251126-S) | dm-drogerie markt GmbH + Co.KG | 76227 Karlsruhe, Baden | 29 | 2026-11-25 |
| 2 | [Consultant Public Health (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/18989-986960791-S) | PricewaterhouseCoopers GmbH WPG | 70174 Stuttgart | 30 | 2026-11-27 |
| 2 | [Consultant Public Health - Schwerpunkt Krankenhaus Transformation (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/18989-986960945-S) | PricewaterhouseCoopers GmbH WPG | 70174 Stuttgart | 30 | 2026-11-27 |
| 2 | [Consultant Strategie- und Organisationsberatung für Kirchen (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/18989-986961064-S) | PricewaterhouseCoopers GmbH WPG | 70174 Stuttgart | 30 | 2026-11-27 |
<!-- JOBS:END -->
