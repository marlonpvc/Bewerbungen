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
_Stand 2027-01-02: 104 passende Stellen, 1 neu seit dem letzten Lauf._

## Top-Treffer

60 Stellen

| Score | Stelle | Firma | Ort | km | Veröffentlicht |
|---|---|---|---|---|---|
| 6 | [Junior Projektmanager (m/w/d) Automotive](https://www.arbeitsagentur.de/jobsuche/jobdetail/12265-348796_JB5327157-S) | Ferchau GmbH Karlsruhe Mobility | 76135 Karlsruhe, Baden | 35 | 2026-12-21 |
| 6 | [Junior Store Manager (m/w/d), Trainee](https://www.arbeitsagentur.de/jobsuche/jobdetail/14774-BB-567354-12683-547-S) | Deichmann SE | 74172 Neckarsulm | 40 | 2026-12-24 |
| 5 | [Junior Commercial Project Manager (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/18069-44647946-1222-S) | exyte Management GmbH | 71272 Renningen | 20 | 2026-12-23 |
| 5 | [Consultant (w/m/d) Digitalisierungsprojekte Public Sector](https://www.arbeitsagentur.de/jobsuche/jobdetail/21008-2404901-S) | PD - Berater der öffentlichen Hand GmbH | 70191 Stuttgart | 30 | 2026-12-29 |
| 5 | [(Junior) Consultant Lebensmittelrecht (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/19220-61921b38161e0c70-S) | Lidl Dienstleistung GmbH & Co. KG | 74206 Bad Wimpfen | 38 | 2026-12-23 |
| 5 | [Junior Financial Consultant - Kundenaufbau / Finanzkonzepte (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12288-5032607513-S) | MLP Finanzberatung SE | 69168 Wiesloch | 40 | 2026-12-21 |
| 5 | [Projektleiter (m/w/d) /Projektmanager Digitalisierung](https://www.arbeitsagentur.de/jobsuche/jobdetail/14751-403A333-S) | HeRa Consulting GmbH | 69126 Heidelberg, Neckar | 49 | 2027-01-01 |
| 4 | [KI-Prozessberater (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004196444-S) | ANG GmbH | 75172 Pforzheim | 13 | 2027-01-01 |
| 4 | [Spezialist für Prozessautomatisierung & Künstliche Intelligenz (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/11959-110037-S) | Mario Schaaf GmbH & Co. KG | 71696 Möglingen, Kreis Ludwigsburg, Württ. | 22 | 2026-12-22 |
| 4 | [Consultant IT-Prozesse (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12787-275996231226-S) | dmTECH GmbH | 76227 Karlsruhe, Baden | 29 | 2026-12-23 |
| 4 | [KI Consultant Salesforce (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/18989-984541569-S) | PricewaterhouseCoopers GmbH WPG | 70174 Stuttgart | 30 | 2026-12-23 |
| 4 | [Business Process Consultant (f/m/d) for Consumer Industries](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004214519-S) | SAP SE | 69190 Walldorf, Baden | 42 | 2026-12-31 |
| 4 | [Business AI Platform Integration Associate Technology Consultant (f/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004210614-S) | SAP SE | 69190 Walldorf, Baden | 42 | 2026-12-29 |
| 4 | [Projektmanager (m/w/d) mit Schwerpunkt Nachhaltigkeit](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004200541-S) | Riker Wohnbau &  Immobilien GmbH | 73630 Remshalden | 43 | 2026-12-23 |
| 3 | [Trainee Technischer Vertrieb (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004196858-S) | Roland Electronic GmbH | 75210 Keltern | 21 | 2026-12-22 |
| 3 | [Trainee Finanz- und Rechnungswesen / Assistenz der Geschäftsführung (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004196987-S) | Roland Electronic GmbH | 75210 Keltern | 21 | 2026-12-22 |
| 3 | [SoftwareOne Deutschland GmbH: DevOps Engineer (gn) Microsoft Power Platform/Copilot Studio (Professi](https://www.arbeitsagentur.de/jobsuche/jobdetail/11956-3100481797894001-S) | SoftwareOne Deutschland GmbH | 70565 Stuttgart | 32 | 2026-12-22 |
| 3 | [Digital Marketing Manager – Operations & AI (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004199930-S) | SIX Offene Systeme GmbH | 70565 Stuttgart | 32 | 2026-12-23 |
| 3 | [Trainee gewerbliche Kunden (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12908-065679012-S) | Kreissparkasse Heilbronn | 74072 Heilbronn, Neckar | 34 | 2026-12-21 |
| 3 | [Supply Chain Manager (m/w/d) Automotive](https://www.arbeitsagentur.de/jobsuche/jobdetail/12265-348838_JB5327160-S) | Ferchau GmbH Karlsruhe Mobility | 76135 Karlsruhe, Baden | 35 | 2026-12-21 |
| 3 | [AI Engineer – HANA Technology & Innovation Network (m/f/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004213194-S) | SAP SE | 69190 Walldorf, Baden | 42 | 2026-12-30 |
| 3 | [Trainee Residenzleitung (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/19147-1797905286_9e3bf889-S) | Alloheim Senioren-Residenz Obrigheim | 74847 Obrigheim, Baden | 49 | 2026-12-24 |
| 2 | [Disponent (m/w/d) Supply Chain Management EUV](https://www.arbeitsagentur.de/jobsuche/jobdetail/12384-993301571-S) | Actief Personalmanagement GmbH | 71254 Ditzingen | 18 | 2027-01-01 |
| 2 | [DHBW Studiengang Wirtschaftsingenieurwesen / Bachelor of Engineering (m/w/d), GU Baubeschläge](https://www.arbeitsagentur.de/jobsuche/jobdetail/12811-2400951-S) | Gretsch-Unitas GmbH Baubeschläge | 71254 Ditzingen | 21 | 2026-12-21 |
| 2 | [Business AI Platform Architect (f/m/d) – Integration](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004213505-S) | SAP SE | Gerlingen, Württemberg | 23 | 2026-12-30 |
| 2 | [IT-Consultant Infrastructure (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/11858-SDE-140306-STA-S) | ITventive | 71634 Ludwigsburg, Württemberg | 24 | 2026-12-28 |
| 2 | [Cybersecurity Consultant (m/w/d),Karlsruhe,Potsdam,Appenweier](https://www.arbeitsagentur.de/jobsuche/jobdetail/12811-2403993-S) | CYBER FOX AG | 76228 Karlsruhe, Baden | 24 | 2026-12-28 |
| 2 | [IT Consultant ECM (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12787-275887291226-S) | dmTECH GmbH | 76227 Karlsruhe, Baden | 29 | 2026-12-29 |
| 2 | [Technologie- & Innovationsmanager in der Logistik (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12787-275952221226-S) | dm-drogerie markt GmbH + Co.KG | 76227 Karlsruhe, Baden | 29 | 2026-12-22 |
| 2 | [Consultant FIM / OZG Public Sector (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/18989-984541393-S) | PricewaterhouseCoopers GmbH WPG | 70174 Stuttgart | 30 | 2026-12-23 |
| 2 | [Manufacturing Engineer / Prozessingenieur (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12634-BB-648633-7878-9412-S) | Akkodis Germany Tech Experts GmbH | 70173 Stuttgart | 30 | 2026-12-22 |
| 2 | [Kreditsachbearbeiter (m/w/d) Prozessautomatisierung](https://www.arbeitsagentur.de/jobsuche/jobdetail/12514-202612sbbwkps03-S) | Sparda-Bank Baden-Württemberg eG | 70173 Stuttgart | 30 | 2026-12-23 |
| 2 | [Spezialist:in Robotics und Prozessautomatisierung (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12288-5038173960-S) | SV SparkassenVersicherung | 70376 Stuttgart | 30 | 2026-12-31 |
| 2 | [Consultant Procurement (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/18989-984541404-S) | PricewaterhouseCoopers GmbH WPG | 70174 Stuttgart | 30 | 2026-12-23 |
| 2 | [Technischer Projektmanager / Projektleiter (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12634-BB-648640-7878-7956-S) | Akkodis Germany Tech Experts GmbH | 70173 Stuttgart | 30 | 2026-12-22 |
| 2 | [Consultant Steuerberatung / Tax (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004195249-S) | Rödl GmbH RAG StBG | 70174 Stuttgart | 30 | 2026-12-22 |
| 2 | [Technischer Projektmanager Ladeinfrastruktur (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004209605-S) | Parkraumgesellschaft Baden-Württemberg mbH | 70191 Stuttgart | 30 | 2026-12-29 |
| 2 | [Assistenz der Geschäftsführung – Organisation, Aufgabenmanagement und Prozessentwicklung (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004214278-S) | Simplefactory | 70565 Stuttgart | 31 | 2026-12-31 |
| 2 | [Communardo GmbH: IT-Consultant für Atlassian Lösungen (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/11956-3106461798844401-S) | Communardo GmbH | 74078 Heilbronn, Neckar | 32 | 2027-01-02 |
| 2 | [SoftwareOne Deutschland GmbH: Associate M365 Consultant (gn) Compliance](https://www.arbeitsagentur.de/jobsuche/jobdetail/11956-2835541797894001-S) | SoftwareOne Deutschland GmbH | 70565 Stuttgart | 32 | 2026-12-22 |
| 2 | [SoftwareOne Deutschland GmbH: M365 Consultant (gn) Modern Workplace Compliance](https://www.arbeitsagentur.de/jobsuche/jobdetail/11956-2914601797894001-S) | SoftwareOne Deutschland GmbH | 70565 Stuttgart | 32 | 2026-12-22 |
| 2 | [SoftwareOne Deutschland GmbH: Microsoft Purview Consultant (gn) Information Protection & Compliance](https://www.arbeitsagentur.de/jobsuche/jobdetail/11956-2914731797894001-S) | SoftwareOne Deutschland GmbH | 70565 Stuttgart | 32 | 2026-12-22 |
| 2 | [SoftwareOne Deutschland GmbH: M365 Consultant (gn) Purview](https://www.arbeitsagentur.de/jobsuche/jobdetail/11956-2916701797894001-S) | SoftwareOne Deutschland GmbH | 70565 Stuttgart | 32 | 2026-12-22 |
| 2 | [Wirtschaftsingenieur (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/14225-3c0ecec02adb2e38-S) | DEKRA | 70565 Stuttgart | 32 | 2026-12-29 |
| 2 | [Ingenieur Produkt- und Prozessindustrialisierung (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12265-486649_JB5331636-S) | FERCHAU GmbH Niederlassung Stuttgart Mobility | 70565 Stuttgart | 32 | 2026-12-29 |
| 2 | [NTT DATA Deutschland SE: Consultant DevSecOps/Application Security (w/m/x)](https://www.arbeitsagentur.de/jobsuche/jobdetail/19913-3117021798758001-S) | NTT DATA Deutschland SE | 76275 Ettlingen | 33 | 2027-01-01 |
| 2 | [NTT DATA Deutschland SE: Technical Consultant (w/m/x) Cyber Defense mit Fokus Continuous Threat Expo](https://www.arbeitsagentur.de/jobsuche/jobdetail/19913-3112501797980400-S) | NTT DATA Deutschland SE | 76275 Ettlingen | 33 | 2026-12-23 |
| 2 | [Prozessmanager (m/w/d) - Schwerpunkt Projekt- und Qualitätsmanagement](https://www.arbeitsagentur.de/jobsuche/jobdetail/19573-0069558633-S) | DJH LV B.-W. e.V. | 70372 Stuttgart | 33 | 2026-12-22 |
| 2 | [NTT DATA Deutschland SE: Strategic AI Alliance Manager (w/m/x)](https://www.arbeitsagentur.de/jobsuche/jobdetail/19913-3116121797980400-S) | NTT DATA Deutschland SE | 76275 Ettlingen | 33 | 2026-12-23 |
| 2 | [NTT DATA Deutschland SE: Private AI Architect (w/m/x) - GenAI, LLM & AI Platform Engineering](https://www.arbeitsagentur.de/jobsuche/jobdetail/19913-3115061797980400-S) | NTT DATA Deutschland SE | 76275 Ettlingen | 33 | 2026-12-23 |
| 2 | [NTT DATA Deutschland SE: Forward Deployed Engineer (w/m/x) - AI & Enterprise Solutions](https://www.arbeitsagentur.de/jobsuche/jobdetail/19913-3116341797980400-S) | NTT DATA Deutschland SE | 76275 Ettlingen | 33 | 2026-12-23 |
| 2 | [Assistenz im Bauprojektmanagement und PMO (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/19146-100016605785-S) | Harrer Ingenieure GmbH | 76133 Karlsruhe, Baden | 34 | 2026-12-23 |
| 2 | [PLM Consultant (m/w/d), DSC Software AG](https://www.arbeitsagentur.de/jobsuche/jobdetail/12811-2403549-S) | DSC Software AG | 76149 Karlsruhe, Baden | 35 | 2026-12-28 |
| 2 | [IT Security Consultant / System Engineer (m/w/d),Leinfelden-Echterdingen,Ulm](https://www.arbeitsagentur.de/jobsuche/jobdetail/12811-2403406-S) | ACP IT Solutions GmbH (Leinfelden-Echterdingen/Ulm/Mannheim) | 70771 Leinfelden-Echterdingen | 36 | 2026-12-28 |
| 2 | [Warehouse Process & Systems Expert (all genders), befristet auf 2 Jahre](https://www.arbeitsagentur.de/jobsuche/jobdetail/13157-44657399-1230-S) | CCEP Deutschland GmbH | 76149 Karlsruhe, Baden | 36 | 2026-12-31 |
| 2 | [HR Spezialist HR Data Management & Automation (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/15548-1666218-1-S) | EY Corporate Solutions GmbH & Co. KG | 70629 Stuttgart | 38 | 2026-12-21 |
| 2 | [EY-Parthenon Consultant Performance Improvement - Strategy and Transactions (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/15548-1668288-1-S) | EY Strategy & Transactions GmbH | 70629 Stuttgart | 38 | 2026-12-31 |
| 2 | [EY-Parthenon Consultant M&A, Carve-out & Post-Merger Integration - Strategy and Transactions (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/15548-1666220-1-S) | EY Strategy & Transactions GmbH | 70629 Stuttgart | 38 | 2026-12-21 |
| 2 | [Business Analyst (f/m/d) for Delos Cloud – Business Intelligence](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004214457-S) | SAP SE | 68789 St. Leon-Rot | 39 | 2026-12-31 |
| 2 | [Delos Cloud / Project Manager GRC & Information Security (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004214513-S) | SAP SE | 69190 Walldorf, Baden | 42 | 2026-12-31 |
<!-- JOBS:END -->
