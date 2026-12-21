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
_Stand 2026-12-21: 154 passende Stellen, 13 neu seit dem letzten Lauf._

## Top-Treffer

60 Stellen

| Score | Stelle | Firma | Ort | km | Veröffentlicht |
|---|---|---|---|---|---|
| 6 | [Junior Consultant Logistik (m/w/d) in Region Stuttgart, Hamburg, Köln,Ditzingen,Hamburg](https://www.arbeitsagentur.de/jobsuche/jobdetail/12811-2398647-S) | Keller Consulting GmbH | 71254 Ditzingen | 21 | 2026-12-16 |
| 6 | [Projektmanager bzw. Prozessmanagerin Prozessautomatisierung & KI (m,w,d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/14089-01521292-S) | Stadt Ludwigsburg | 71638 Ludwigsburg, Württemberg | 27 | 2026-12-11 |
| 6 | [(Junior) Consultant (m/w/d) Corporate Finance & M&A - Energie und Infrastruktur in Stuttgart](https://www.arbeitsagentur.de/jobsuche/jobdetail/12117-YF-54597-YF-S) | Becker Büttner Held Rechtsanwälte Steuerberater Unternehmensberater PartGmbB | 70565 Stuttgart | 32 | 2026-12-07 |
| 6 | [Junior Projektmanager (m/w/d) Automotive](https://www.arbeitsagentur.de/jobsuche/jobdetail/12265-348796_JB5327157-S) | Ferchau GmbH Karlsruhe Mobility | 76135 Karlsruhe, Baden | 35 | 2026-12-21 |
| 5 | [Junior Consultant Bau (m/w/d) in Region Stuttgart, Hamburg, Köln,Ditzingen,Hamburg](https://www.arbeitsagentur.de/jobsuche/jobdetail/12811-2398646-S) | Keller Consulting GmbH | 71254 Ditzingen | 21 | 2026-12-16 |
| 5 | [IT-Projektmanager* - Digitalisierung und Anwendungsentwicklung, Paul Bauder GmbH & Co. KG](https://www.arbeitsagentur.de/jobsuche/jobdetail/12811-2399287-S) | Paul Bauder GmbH & Co. KG | 70499 Stuttgart | 23 | 2026-12-16 |
| 5 | [(Junior) Personalberater / Recruitment Consultant (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12288-5022160359-S) | Harvey Nash GmbH | 70174 Stuttgart | 30 | 2026-12-15 |
| 5 | [Junior Inhouse Consultant Data Engineering (all gend (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/13635-58ad73a7_JB5319317-S) | DYMATRIX GmbH | 70173 Stuttgart | 30 | 2026-12-15 |
| 5 | [Consultant Automation & Digital Retail Solutions (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/13643-2568389_9690CS-S) | YER | Böblingen | 31 | 2026-12-18 |
| 5 | [Junior Consultant Fullstack-Developer (m/w/d)*](https://www.arbeitsagentur.de/jobsuche/jobdetail/13635-ce477469_JB5305704-S) | Scalian Germany AG | 70565 Stuttgart | 32 | 2026-12-09 |
| 5 | [(Junior-) Projektmanager:in Telekommunikation](https://www.arbeitsagentur.de/jobsuche/jobdetail/12456-1665990-1-S) | Deutsche Bahn AG | 76137 Karlsruhe, Baden | 32 | 2026-12-18 |
| 5 | [Projektmanager (m/w/d) Logistik & Supply Chain](https://www.arbeitsagentur.de/jobsuche/jobdetail/15006-k40180.6385-S) | prognum Automotive GmbH | 76131 Karlsruhe, Baden | 32 | 2026-12-14 |
| 5 | [Junior Consultant Aktionsplanung Kaufland Card (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/19220-d5030a9c8346e74f-S) | Kaufland Dienstleistung GmbH & Co. KG | 74172 Neckarsulm | 38 | 2026-12-10 |
| 5 | [Junior Consultant Projekte Omnichannel Verwaltung (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/19220-4dadb848b78465b6-S) | Lidl Dienstleistung GmbH & Co. KG | 74172 Neckarsulm | 39 | 2026-12-18 |
| 5 | [Junior Financial Consultant - Kundenaufbau / Finanzkonzepte (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12288-5032607513-S) | MLP Finanzberatung SE | 69168 Wiesloch | 40 | 2026-12-21 |
| 5 | [Junior Projektmanager (m/w/d) in Laborautomatisierung](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004157962-S) | Dr. Martin Winter | 72072 Tübingen | 50 | 2026-12-15 |
| 5 | [Technischer Fachplaner / Projektmanager Events Junior (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12117-YF-53252-YF-S) | United Network Development GmbH & Co. KG | 69124 Heidelberg, Neckar | 50 | 2026-12-07 |
| 4 | [AI Business Consultant & AI Solution Architect (w/m/div.)](https://www.arbeitsagentur.de/jobsuche/jobdetail/15986-REF293882G-c79044b-S) | Robert Bosch GmbH | 70499 Stuttgart | 24 | 2026-12-11 |
| 4 | [Entwickler (m/w/d) Robotic Process Automation](https://www.arbeitsagentur.de/jobsuche/jobdetail/12288-5021984055-S) | Serviscope AG | 76227 Karlsruhe, Baden | 28 | 2026-12-15 |
| 4 | [AI-Consultant - Public & Infrastructure (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/18989-988986336-S) | PricewaterhouseCoopers GmbH WPG | 70174 Stuttgart | 30 | 2026-12-08 |
| 4 | [Business Process Consultant (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/13644-315648-S) | Abas ERP | 76133 Karlsruhe, Baden | 34 | 2026-12-08 |
| 4 | [Projektmanager CSR & Nachhaltigkeit - Stakeholder Engagement (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/19220-816654d85a1446c7-S) | Lidl Dienstleistung GmbH & Co. KG | 74206 Bad Wimpfen | 38 | 2026-12-18 |
| 4 | [Projektmanager Global Supply Chain Transformation – Fokus Procurement Excellence (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/13635-bc64d2e2_JB5306100-S) | PFISTERER Holding SE | 73650 Winterbach bei Schorndorf, Württ. | 49 | 2026-12-07 |
| 3 | [Referent für Nachhaltigkeit & Energiemanagement / Nachhaltigkeitsbeauftragter (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/21450-0069489603-S) | IMO Oberflächentechnik GmbH | 75203 Königsbach-Stein | 19 | 2026-12-18 |
| 3 | [(Junior) Projektleiter Elektrotechnik (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12265-326077_JB5325855-S) | FERCHAU GmbH Niederlassung Heilbronn | 74321 Bietigheim-Bissingen | 20 | 2026-12-18 |
| 3 | [Innovation Project Manager (m/f/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/21153-44623902-129-S) | Mann + Hummel GmbH | 71636 Ludwigsburg, Württemberg | 24 | 2026-12-10 |
| 3 | [Trainee Residenzleitung (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/19147-1794622248_1a41a532-S) | Alloheim Senioren-Residenz Hohenzollernplatz | 71638 Ludwigsburg, Württemberg | 26 | 2026-12-11 |
| 3 | [Junior Technischer Objektleiter (m/w/d) / Stellvertretung](https://www.arbeitsagentur.de/jobsuche/jobdetail/16526-ffaac3f0babf617f-S) | ISS Integrated Facility Serv. GmbH | 70806 Kornwestheim | 26 | 2026-12-09 |
| 3 | [Projektleitung (m/w/d) Digitalisierung](https://www.arbeitsagentur.de/jobsuche/jobdetail/18857-kyg6doryre-S) | Stadtverwaltung Sindelfingen Hauptamt | 71063 Sindelfingen | 29 | 2026-12-15 |
| 3 | [Trainee Konzerneinkauf (m/w/d) - Schwerpunkt Big Data und KPI-Steuerung](https://www.arbeitsagentur.de/jobsuche/jobdetail/15107-44631092-1214-S) | Landesbank Baden-Württemberg ADöR | 70173 Stuttgart | 30 | 2026-12-15 |
| 3 | [Trainee (m/w/d) Risk Management - Kommerzielle Immobilienfinanzierung - Wohnungsunternehmen](https://www.arbeitsagentur.de/jobsuche/jobdetail/15107-44631138-1214-S) | Landesbank Baden-Württemberg ADöR | 70173 Stuttgart | 30 | 2026-12-15 |
| 3 | [Trainee (w/m/d) für den höheren Forstdienst](https://www.arbeitsagentur.de/jobsuche/jobdetail/10000-1208974535-S) | Ministerium für Ländlichen Raum, Landwirtschaft und Heimat Land BW | 70182 Stuttgart | 31 | 2026-12-09 |
| 3 | [Logistikplaner (m/w/d) Prozesssteuerung](https://www.arbeitsagentur.de/jobsuche/jobdetail/15006-k40180.6386-S) | prognum Automotive GmbH | 76131 Karlsruhe, Baden | 32 | 2026-12-15 |
| 3 | [Sales Consultant Digital Factory & Robotics (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/15086-44626940-1210-S) | Bechtle AG | 76275 Ettlingen | 33 | 2026-12-11 |
| 3 | [Prozessoptimierer / Kunststofftechniker (m/w/d) – Medizintechnik & Automotive (Übernahmeoption)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004125479-S) | SOCCO XPERTS GmbH | 75392 Deckenpfronn | 33 | 2026-12-08 |
| 3 | [Zur Unterstützung unseres Teams in Karlsruhe suchen wir eine/n IT-& Digitalisierungsmanager (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004180936-S) | Hirsch-Reisen GmbH | 76133 Karlsruhe, Baden | 34 | 2026-12-18 |
| 3 | [Projektmanager*in Digitale Transformation Personalwesen (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/17310-0009ac004f6001-S) | Evang. Landeskirche in Baden Evang. Oberkirchenrat | 76133 Karlsruhe, Baden | 34 | 2026-12-15 |
| 3 | [Trainee Residenzleitung (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/19147-1794622213_0e947937-S) | Alloheim Senioren-Residenz Haus der Generationen | 74199 Untergruppenbach | 35 | 2026-12-11 |
| 3 | [Supply Chain Manager (m/w/d) Automotive](https://www.arbeitsagentur.de/jobsuche/jobdetail/12265-348838_JB5327160-S) | Ferchau GmbH Karlsruhe Mobility | 76135 Karlsruhe, Baden | 35 | 2026-12-21 |
| 3 | [(Junior) Professional CRM Operations & Enablement (all genders)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12908-065517200-S) | Porsche Consulting GmbH | 70629 Stuttgart | 38 | 2026-12-09 |
| 3 | [Trainee Residenzleitung (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/19147-1797213656_c26d3310-S) | Alloheim Senioren-Residenz Obrigheim | 74847 Obrigheim, Baden | 49 | 2026-12-17 |
| 2 | [Business Process Manager (m/w/d) Finance/Controlling, befristet](https://www.arbeitsagentur.de/jobsuche/jobdetail/12117-YF-53319-YF-S) | Witzenmann GmbH | 75175 Pforzheim | 11 | 2026-12-07 |
| 2 | [Solution Architect – Modern Work & AI (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004179636-S) | INNEO Solutions GmbH | 71277 Rutesheim | 17 | 2026-12-18 |
| 2 | [Projektmanager Vertrieb und Projektmanagement (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004151778-S) | Eurofins Inpac Medizintechnik GmbH | 75217 Birkenfeld, Württemberg | 17 | 2026-12-14 |
| 2 | [Consultant technischer Kundensupport GIS (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12288-5030935844-S) | YER | 71254 Ditzingen | 18 | 2026-12-17 |
| 2 | [Disponent (m/w/d) Supply Chain Management EUV](https://www.arbeitsagentur.de/jobsuche/jobdetail/12384-990657531-S) | Actief Personalmanagement GmbH | 71254 Ditzingen | 18 | 2026-12-17 |
| 2 | [DHBW Studiengang Wirtschaftsingenieurwesen / Bachelor of Engineering (m/w/d), GU Baubeschläge](https://www.arbeitsagentur.de/jobsuche/jobdetail/12811-2400951-S) | Gretsch-Unitas GmbH Baubeschläge | 71254 Ditzingen | 21 | 2026-12-21 |
| 2 | [Business Partner IT - Datenspezialist & Prozessautomatisierung (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004154094-S) | Stadtwerke Bietigheim-Bissingen GmbH | 74321 Bietigheim-Bissingen | 22 | 2026-12-14 |
| 2 | [Business AI Platform Architect - Agentic AI (f/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004174957-S) | SAP SE | Gerlingen, Württemberg | 23 | 2026-12-17 |
| 2 | [IT-Consultant (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/11858-SDE-134326-STA-S) | ITventive AG | 71634 Ludwigsburg, Württemberg | 24 | 2026-12-14 |
| 2 | [Planungsingenieur Produktion und Logistik Automotive (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12265-484348_JB5317761-S) | Ferchau  GmbH | 70435 Stuttgart | 26 | 2026-12-08 |
| 2 | [PMO Specialist (m/w/d) Strategische IT-Projekte](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004143270-S) | SThree Temp Experts GmbH | 76227 Karlsruhe, Baden | 28 | 2026-12-10 |
| 2 | [IT Inhouse Consultant Finanzen & Warenwirtschaft (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12787-273210141226-S) | dmTECH GmbH | 76227 Karlsruhe, Baden | 29 | 2026-12-14 |
| 2 | [Technical Solution Consultant Data Governance & Enablement (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12787-273213161226-S) | dmTECH GmbH | 76227 Karlsruhe, Baden | 29 | 2026-12-16 |
| 2 | [Remote Automation Support Specialist (SPS) (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/14470-44637838-1217-S) | Körber Supply Chain GmbH | 74211 Leingarten | 29 | 2026-12-18 |
| 2 | [Consultant Public Health - Schwerpunkt GKV Transformation (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/18989-988990551-S) | PricewaterhouseCoopers GmbH WPG | 70174 Stuttgart | 30 | 2026-12-08 |
| 2 | [Koordinator Dienstleistermanagement & AI Governance (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004136559-S) | Innovation Group GmbH | 70178 Stuttgart | 30 | 2026-12-09 |
| 2 | [Technology Consultant (w/m/d) Data Engineering & BI](https://www.arbeitsagentur.de/jobsuche/jobdetail/13644-315967-S) | Campana & Schott | 70173 Stuttgart | 30 | 2026-12-13 |
| 2 | [Mitarbeiter Prozessmanagement (m/w/d) Stuttgart](https://www.arbeitsagentur.de/jobsuche/jobdetail/14927-1qhiae4v15d-S) | Unternehmensgruppe Dr. Eckert GmbH | 70173 Stuttgart | 30 | 2026-12-17 |
| 2 | [Supply chain quality Engineer (complex cable assemblies) (m/f/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12908-065600104-S) | Advantest Europe GmbH | 71034 Böblingen | 31 | 2026-12-15 |
<!-- JOBS:END -->
