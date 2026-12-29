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
_Stand 2026-12-29: 151 passende Stellen, 11 neu seit dem letzten Lauf._

## Top-Treffer

60 Stellen

| Score | Stelle | Firma | Ort | km | Veröffentlicht |
|---|---|---|---|---|---|
| 6 | [Junior Consultant Logistik (m/w/d) in Region Stuttgart, Hamburg, Köln,Ditzingen,Hamburg](https://www.arbeitsagentur.de/jobsuche/jobdetail/12811-2398647-S) | Keller Consulting GmbH | 71254 Ditzingen | 21 | 2026-12-16 |
| 6 | [Junior Projektmanager (m/w/d) Automotive](https://www.arbeitsagentur.de/jobsuche/jobdetail/12265-348796_JB5327157-S) | Ferchau GmbH Karlsruhe Mobility | 76135 Karlsruhe, Baden | 35 | 2026-12-21 |
| 6 | [Junior Store Manager (m/w/d), Trainee](https://www.arbeitsagentur.de/jobsuche/jobdetail/14774-BB-567354-12683-547-S) | Deichmann SE | 74172 Neckarsulm | 40 | 2026-12-24 |
| 5 | [Junior Commercial Project Manager (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/18069-44647946-1222-S) | exyte Management GmbH | 71272 Renningen | 20 | 2026-12-23 |
| 5 | [Junior Consultant Bau (m/w/d) in Region Stuttgart, Hamburg, Köln,Ditzingen,Hamburg](https://www.arbeitsagentur.de/jobsuche/jobdetail/12811-2398646-S) | Keller Consulting GmbH | 71254 Ditzingen | 21 | 2026-12-16 |
| 5 | [IT-Projektmanager* - Digitalisierung und Anwendungsentwicklung, Paul Bauder GmbH & Co. KG](https://www.arbeitsagentur.de/jobsuche/jobdetail/12811-2399287-S) | Paul Bauder GmbH & Co. KG | 70499 Stuttgart | 23 | 2026-12-16 |
| 5 | [Junior Inhouse Consultant Data Engineering (all gend (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/13635-58ad73a7_JB5319317-S) | DYMATRIX GmbH | 70173 Stuttgart | 30 | 2026-12-15 |
| 5 | [Consultant (w/m/d) Digitalisierungsprojekte Public Sector](https://www.arbeitsagentur.de/jobsuche/jobdetail/21008-2404901-S) | PD - Berater der öffentlichen Hand GmbH | 70191 Stuttgart | 30 | 2026-12-29 |
| 5 | [Consultant Automation & Digital Retail Solutions (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/13643-2568389_9690CS-S) | YER | Böblingen | 31 | 2026-12-18 |
| 5 | [(Junior-) Projektmanager:in Telekommunikation](https://www.arbeitsagentur.de/jobsuche/jobdetail/12456-1665990-1-S) | Deutsche Bahn AG | 76137 Karlsruhe, Baden | 32 | 2026-12-18 |
| 5 | [(Junior) Consultant Lebensmittelrecht (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/19220-61921b38161e0c70-S) | Lidl Dienstleistung GmbH & Co. KG | 74206 Bad Wimpfen | 38 | 2026-12-23 |
| 5 | [Junior Consultant Projekte Omnichannel Verwaltung (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/19220-4dadb848b78465b6-S) | Lidl Dienstleistung GmbH & Co. KG | 74172 Neckarsulm | 39 | 2026-12-18 |
| 5 | [Junior Financial Consultant - Kundenaufbau / Finanzkonzepte (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12288-5032607513-S) | MLP Finanzberatung SE | 69168 Wiesloch | 40 | 2026-12-21 |
| 5 | [Junior Projektmanager (m/w/d) in Laborautomatisierung](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004157962-S) | Dr. Martin Winter | 72072 Tübingen | 50 | 2026-12-15 |
| 4 | [Spezialist für Prozessautomatisierung & Künstliche Intelligenz (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/11959-110037-S) | Mario Schaaf GmbH & Co. KG | 71696 Möglingen, Kreis Ludwigsburg, Württ. | 22 | 2026-12-22 |
| 4 | [Entwickler (m/w/d) Robotic Process Automation](https://www.arbeitsagentur.de/jobsuche/jobdetail/12288-5021984055-S) | Serviscope AG | 76227 Karlsruhe, Baden | 28 | 2026-12-15 |
| 4 | [Consultant IT-Prozesse (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12787-275996231226-S) | dmTECH GmbH | 76227 Karlsruhe, Baden | 29 | 2026-12-23 |
| 4 | [KI Consultant Salesforce (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/18989-984541569-S) | PricewaterhouseCoopers GmbH WPG | 70174 Stuttgart | 30 | 2026-12-23 |
| 4 | [Projektmanager CSR & Nachhaltigkeit - Stakeholder Engagement (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/19220-816654d85a1446c7-S) | Lidl Dienstleistung GmbH & Co. KG | 74206 Bad Wimpfen | 38 | 2026-12-18 |
| 4 | [Projektmanager (m/w/d) mit Schwerpunkt Nachhaltigkeit](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004200541-S) | Riker Wohnbau &  Immobilien GmbH | 73630 Remshalden | 43 | 2026-12-23 |
| 3 | [Referent für Nachhaltigkeit & Energiemanagement / Nachhaltigkeitsbeauftragter (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/21450-0069489603-S) | IMO Oberflächentechnik GmbH | 75203 Königsbach-Stein | 19 | 2026-12-18 |
| 3 | [(Junior) Projektleiter Elektrotechnik (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12265-326077_JB5325855-S) | FERCHAU GmbH Niederlassung Heilbronn | 74321 Bietigheim-Bissingen | 20 | 2026-12-18 |
| 3 | [Trainee Technischer Vertrieb (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004196858-S) | Roland Electronic GmbH | 75210 Keltern | 21 | 2026-12-22 |
| 3 | [Trainee Finanz- und Rechnungswesen / Assistenz der Geschäftsführung (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004196987-S) | Roland Electronic GmbH | 75210 Keltern | 21 | 2026-12-22 |
| 3 | [Projektleitung (m/w/d) Digitalisierung](https://www.arbeitsagentur.de/jobsuche/jobdetail/18857-kyg6doryre-S) | Stadtverwaltung Sindelfingen Hauptamt | 71063 Sindelfingen | 29 | 2026-12-15 |
| 3 | [Trainee Konzerneinkauf (m/w/d) - Schwerpunkt Big Data und KPI-Steuerung](https://www.arbeitsagentur.de/jobsuche/jobdetail/15107-44631092-1214-S) | Landesbank Baden-Württemberg ADöR | 70173 Stuttgart | 30 | 2026-12-15 |
| 3 | [Trainee (m/w/d) Risk Management - Kommerzielle Immobilienfinanzierung - Wohnungsunternehmen](https://www.arbeitsagentur.de/jobsuche/jobdetail/15107-44631138-1214-S) | Landesbank Baden-Württemberg ADöR | 70173 Stuttgart | 30 | 2026-12-15 |
| 3 | [SoftwareOne Deutschland GmbH: DevOps Engineer (gn) Microsoft Power Platform/Copilot Studio (Professi](https://www.arbeitsagentur.de/jobsuche/jobdetail/11956-3100481797894001-S) | SoftwareOne Deutschland GmbH | 70565 Stuttgart | 32 | 2026-12-22 |
| 3 | [Digital Marketing Manager – Operations & AI (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004199930-S) | SIX Offene Systeme GmbH | 70565 Stuttgart | 32 | 2026-12-23 |
| 3 | [Logistikplaner (m/w/d) Prozesssteuerung](https://www.arbeitsagentur.de/jobsuche/jobdetail/15006-k40180.6386-S) | prognum Automotive GmbH | 76131 Karlsruhe, Baden | 32 | 2026-12-15 |
| 3 | [Zur Unterstützung unseres Teams in Karlsruhe suchen wir eine/n IT-& Digitalisierungsmanager (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004180936-S) | Hirsch-Reisen GmbH | 76133 Karlsruhe, Baden | 34 | 2026-12-18 |
| 3 | [Projektmanager*in Digitale Transformation Personalwesen (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/17310-0009ac004f6001-S) | Evang. Landeskirche in Baden Evang. Oberkirchenrat | 76133 Karlsruhe, Baden | 34 | 2026-12-15 |
| 3 | [Trainee gewerbliche Kunden (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12908-065679012-S) | Kreissparkasse Heilbronn | 74072 Heilbronn, Neckar | 34 | 2026-12-21 |
| 3 | [Supply Chain Manager (m/w/d) Automotive](https://www.arbeitsagentur.de/jobsuche/jobdetail/12265-348838_JB5327160-S) | Ferchau GmbH Karlsruhe Mobility | 76135 Karlsruhe, Baden | 35 | 2026-12-21 |
| 3 | [Projektmanager (m/w/d) Schwerpunkt Energiemanagement](https://www.arbeitsagentur.de/jobsuche/jobdetail/12265-254609_JB5329962-S) | Ferchau GmbH Karlsruhe Mobility | 76135 Karlsruhe, Baden | 35 | 2026-12-25 |
| 3 | [Trainee Residenzleitung (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/19147-1797905286_9e3bf889-S) | Alloheim Senioren-Residenz Obrigheim | 74847 Obrigheim, Baden | 49 | 2026-12-24 |
| 2 | [Solution Architect – Modern Work & AI (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004179636-S) | INNEO Solutions GmbH | 71277 Rutesheim | 17 | 2026-12-18 |
| 2 | [Consultant technischer Kundensupport GIS (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12288-5030935844-S) | YER | 71254 Ditzingen | 18 | 2026-12-17 |
| 2 | [Disponent (m/w/d) Supply Chain Management EUV](https://www.arbeitsagentur.de/jobsuche/jobdetail/12384-990657531-S) | Actief Personalmanagement GmbH | 71254 Ditzingen | 18 | 2026-12-17 |
| 2 | [DHBW Studiengang Wirtschaftsingenieurwesen / Bachelor of Engineering (m/w/d), GU Baubeschläge](https://www.arbeitsagentur.de/jobsuche/jobdetail/12811-2400951-S) | Gretsch-Unitas GmbH Baubeschläge | 71254 Ditzingen | 21 | 2026-12-21 |
| 2 | [Business AI Platform Architect - Agentic AI (f/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004174957-S) | SAP SE | Gerlingen, Württemberg | 23 | 2026-12-17 |
| 2 | [IT-Consultant Infrastructure (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/11858-SDE-140306-STA-S) | ITventive | 71634 Ludwigsburg, Württemberg | 24 | 2026-12-28 |
| 2 | [Cybersecurity Consultant (m/w/d),Karlsruhe,Potsdam,Appenweier](https://www.arbeitsagentur.de/jobsuche/jobdetail/12811-2403993-S) | CYBER FOX AG | 76228 Karlsruhe, Baden | 24 | 2026-12-28 |
| 2 | [Technical Solution Consultant Data Governance & Enablement (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12787-273213161226-S) | dmTECH GmbH | 76227 Karlsruhe, Baden | 29 | 2026-12-16 |
| 2 | [Remote Automation Support Specialist (SPS) (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/14470-44637838-1217-S) | Körber Supply Chain GmbH | 74211 Leingarten | 29 | 2026-12-18 |
| 2 | [Technologie- & Innovationsmanager in der Logistik (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12787-275952221226-S) | dm-drogerie markt GmbH + Co.KG | 76227 Karlsruhe, Baden | 29 | 2026-12-22 |
| 2 | [Consultant FIM / OZG Public Sector (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/18989-984541393-S) | PricewaterhouseCoopers GmbH WPG | 70174 Stuttgart | 30 | 2026-12-23 |
| 2 | [Manufacturing Engineer / Prozessingenieur (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12634-BB-648633-7878-9412-S) | Akkodis Germany Tech Experts GmbH | 70173 Stuttgart | 30 | 2026-12-22 |
| 2 | [Kreditsachbearbeiter (m/w/d) Prozessautomatisierung](https://www.arbeitsagentur.de/jobsuche/jobdetail/12514-202612sbbwkps03-S) | Sparda-Bank Baden-Württemberg eG | 70173 Stuttgart | 30 | 2026-12-23 |
| 2 | [Consultant Procurement (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/18989-984541404-S) | PricewaterhouseCoopers GmbH WPG | 70174 Stuttgart | 30 | 2026-12-23 |
| 2 | [Technischer Projektmanager / Projektleiter (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12634-BB-648640-7878-7956-S) | Akkodis Germany Tech Experts GmbH | 70173 Stuttgart | 30 | 2026-12-22 |
| 2 | [Consultant Steuerberatung / Tax (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004195249-S) | Rödl GmbH RAG StBG | 70174 Stuttgart | 30 | 2026-12-22 |
| 2 | [Technischer Projektmanager Ladeinfrastruktur (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004209605-S) | Parkraumgesellschaft Baden-Württemberg mbH | 70191 Stuttgart | 30 | 2026-12-29 |
| 2 | [Supply chain quality Engineer (complex cable assemblies) (m/f/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12908-065600104-S) | Advantest Europe GmbH | 71034 Böblingen | 31 | 2026-12-15 |
| 2 | [IT Workday Consultant Compensation und Benefits (d/m/w/x)](https://www.arbeitsagentur.de/jobsuche/jobdetail/13151-1666178-1-S) | Mercedes-Benz Group AG | 70565 Stuttgart | 32 | 2026-12-18 |
| 2 | [IT Workday Consultant HCM Core (d/m/w/x)](https://www.arbeitsagentur.de/jobsuche/jobdetail/13151-1664608-1-S) | Mercedes-Benz Group AG | 70565 Stuttgart | 32 | 2026-12-15 |
| 2 | [SoftwareOne Deutschland GmbH: Associate M365 Consultant (gn) Compliance](https://www.arbeitsagentur.de/jobsuche/jobdetail/11956-2835541797894001-S) | SoftwareOne Deutschland GmbH | 70565 Stuttgart | 32 | 2026-12-22 |
| 2 | [SoftwareOne Deutschland GmbH: M365 Consultant (gn) Modern Workplace Compliance](https://www.arbeitsagentur.de/jobsuche/jobdetail/11956-2914601797894001-S) | SoftwareOne Deutschland GmbH | 70565 Stuttgart | 32 | 2026-12-22 |
| 2 | [SoftwareOne Deutschland GmbH: Microsoft Purview Consultant (gn) Information Protection & Compliance](https://www.arbeitsagentur.de/jobsuche/jobdetail/11956-2914731797894001-S) | SoftwareOne Deutschland GmbH | 70565 Stuttgart | 32 | 2026-12-22 |
| 2 | [SoftwareOne Deutschland GmbH: M365 Consultant (gn) Purview](https://www.arbeitsagentur.de/jobsuche/jobdetail/11956-2916701797894001-S) | SoftwareOne Deutschland GmbH | 70565 Stuttgart | 32 | 2026-12-22 |
<!-- JOBS:END -->
