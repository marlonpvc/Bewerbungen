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
_Stand 2026-12-15: 135 passende Stellen, 16 neu seit dem letzten Lauf._

## Top-Treffer

60 Stellen

| Score | Stelle | Firma | Ort | km | Veröffentlicht |
|---|---|---|---|---|---|
| 6 | [Projektmanager bzw. Prozessmanagerin Prozessautomatisierung & KI (m,w,d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/14089-01521292-S) | Stadt Ludwigsburg | 71638 Ludwigsburg, Württemberg | 27 | 2026-12-11 |
| 6 | [Junior Projekt- und Prozessmanager OCS-Logistik (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12787-275081031226-S) | dm-drogerie markt GmbH + Co.KG | 76227 Karlsruhe, Baden | 29 | 2026-12-03 |
| 6 | [(Junior) Consultant (m/w/d) Corporate Finance & M&A - Energie und Infrastruktur in Stuttgart](https://www.arbeitsagentur.de/jobsuche/jobdetail/12117-YF-54597-YF-S) | Becker Büttner Held Rechtsanwälte Steuerberater Unternehmensberater PartGmbB | 70565 Stuttgart | 32 | 2026-12-07 |
| 5 | [Softwareentwickler mit Schwerpunkt Digitalisierung & Automatisierung (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004099132-S) | FP-Systeme GmbH | 75446 Wiernsheim | 6 | 2026-12-02 |
| 5 | [Junior Consultant Transaction Services (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/18989-989002489-S) | PricewaterhouseCoopers GmbH WPG | 70174 Stuttgart | 30 | 2026-12-08 |
| 5 | [Junior Consultant Sales und Recruiting,Stuttgart,Düsseldorf](https://www.arbeitsagentur.de/jobsuche/jobdetail/12811-2391648-S) | Ratbacher GmbH | 70173 Stuttgart | 30 | 2026-12-04 |
| 5 | [Bauingenieur:in als Junior Projektmanager:in Hochbau](https://www.arbeitsagentur.de/jobsuche/jobdetail/12456-1642901-2-S) | Deutsche Bahn AG | 70173 Stuttgart | 30 | 2026-12-02 |
| 5 | [Trainee Process Development Operations Financial Markets (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/15107-44603770-1130-S) | Landesbank Baden-Württemberg ADöR | 70173 Stuttgart | 30 | 2026-12-01 |
| 5 | [Junior Consultant Fullstack-Developer (m/w/d)*](https://www.arbeitsagentur.de/jobsuche/jobdetail/13635-ce477469_JB5305704-S) | Scalian Germany AG | 70565 Stuttgart | 32 | 2026-12-09 |
| 5 | [Projektmanager (m/w/d) Logistik & Supply Chain](https://www.arbeitsagentur.de/jobsuche/jobdetail/15006-k40180.6385-S) | prognum Automotive GmbH | 76131 Karlsruhe, Baden | 32 | 2026-12-14 |
| 5 | [Junior Consultant Aktionsplanung Kaufland Card (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/19220-d5030a9c8346e74f-S) | Kaufland Dienstleistung GmbH & Co. KG | 74172 Neckarsulm | 38 | 2026-12-10 |
| 5 | [Projektleiter (m/w/d) /Projektmanager Digitalisierung](https://www.arbeitsagentur.de/jobsuche/jobdetail/14751-403A303-S) | HeRa Consulting GmbH | 69126 Heidelberg, Neckar | 49 | 2026-12-01 |
| 5 | [Technischer Fachplaner / Projektmanager Events Junior (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12117-YF-53252-YF-S) | United Network Development GmbH & Co. KG | 69124 Heidelberg, Neckar | 50 | 2026-12-07 |
| 4 | [AI Business Consultant & AI Solution Architect (SL1, w/m/div.)](https://www.arbeitsagentur.de/jobsuche/jobdetail/15986-REF293882G-c79044b-S) | Robert Bosch GmbH | 70499 Stuttgart | 24 | 2026-12-11 |
| 4 | [Betriebswirt, Wirtschaftsingenieur - Prozessmanagement (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/14225-94ce0decd5b9a5eb-S) | Müller - Die lila Logistik Service GmbH | 71691 Freiberg am Neckar | 27 | 2026-12-11 |
| 4 | [AI-Consultant - Public & Infrastructure (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/18989-988986336-S) | PricewaterhouseCoopers GmbH WPG | 70174 Stuttgart | 30 | 2026-12-08 |
| 4 | [Projektmanager:in Qualitätsmanagement und PMO ETCS Korridor Rhine-Alpine](https://www.arbeitsagentur.de/jobsuche/jobdetail/12456-1660979-1-S) | Deutsche Bahn AG | 76137 Karlsruhe, Baden | 32 | 2026-12-04 |
| 4 | [Business Process Consultant (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/13644-315648-S) | Abas ERP | 76133 Karlsruhe, Baden | 34 | 2026-12-08 |
| 4 | [EY-Parthenon Berater AI Transformation - Strategy and Transactions (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/15548-1659515-1-S) | EY Strategy & Transactions GmbH | 70629 Stuttgart | 38 | 2026-12-01 |
| 4 | [Projektmanager Global Supply Chain Transformation – Fokus Procurement Excellence (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/13635-bc64d2e2_JB5306100-S) | PFISTERER Holding SE | 73650 Winterbach bei Schorndorf, Württ. | 49 | 2026-12-07 |
| 3 | [Innovation Project Manager (m/f/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/21153-44623902-129-S) | Mann + Hummel GmbH | 71636 Ludwigsburg, Württemberg | 24 | 2026-12-10 |
| 3 | [Trainee Residenzleitung (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/19147-1794622248_1a41a532-S) | Alloheim Senioren-Residenz Hohenzollernplatz | 71638 Ludwigsburg, Württemberg | 26 | 2026-12-11 |
| 3 | [Junior Technischer Objektleiter (m/w/d) / Stellvertretung](https://www.arbeitsagentur.de/jobsuche/jobdetail/16526-ffaac3f0babf617f-S) | ISS Integrated Facility Serv. GmbH | 70806 Kornwestheim | 26 | 2026-12-09 |
| 3 | [Digitalisierungsmanager/-in (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10000-1208897951-S) | Landeshauptstadt Stuttgart Haupt- und Personalamt | Stuttgart | 30 | 2026-12-03 |
| 3 | [Trainee Konzerneinkauf (m/w/d) - Schwerpunkt Big Data und KPI-Steuerung](https://www.arbeitsagentur.de/jobsuche/jobdetail/15107-44631092-1214-S) | Landesbank Baden-Württemberg ADöR | 70173 Stuttgart | 30 | 2026-12-15 |
| 3 | [Trainee (m/w/d) Risk Management - Kommerzielle Immobilienfinanzierung - Wohnungsunternehmen](https://www.arbeitsagentur.de/jobsuche/jobdetail/15107-44631138-1214-S) | Landesbank Baden-Württemberg ADöR | 70173 Stuttgart | 30 | 2026-12-15 |
| 3 | [Trainee (w/m/d) für den höheren Forstdienst](https://www.arbeitsagentur.de/jobsuche/jobdetail/10000-1208974535-S) | Ministerium für Ländlichen Raum, Landwirtschaft und Heimat Land BW | 70182 Stuttgart | 31 | 2026-12-09 |
| 3 | [SoftwareOne Deutschland GmbH: DevOps Engineer (gn) Microsoft Power Platform/Copilot Studio (Professi](https://www.arbeitsagentur.de/jobsuche/jobdetail/11956-3100481796166000-S) | SoftwareOne Deutschland GmbH | 70565 Stuttgart | 32 | 2026-12-02 |
| 3 | [Sales Consultant Digital Factory & Robotics (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/15086-44626940-1210-S) | Bechtle AG | 76275 Ettlingen | 33 | 2026-12-11 |
| 3 | [Prozessoptimierer / Kunststofftechniker (m/w/d) – Medizintechnik & Automotive (Übernahmeoption)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004125479-S) | SOCCO XPERTS GmbH | 75392 Deckenpfronn | 33 | 2026-12-08 |
| 3 | [Junior Projektleiter (m/w/d) Galileo IoT](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004098017-S) | GEBHARDT Fördertechnik GmbH | 74889 Sinsheim, Elsenz | 33 | 2026-12-02 |
| 3 | [Trainee Residenzleitung (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/19147-1794622213_0e947937-S) | Alloheim Senioren-Residenz Haus der Generationen | 74199 Untergruppenbach | 35 | 2026-12-11 |
| 3 | [(Junior) Professional CRM Operations & Enablement (all genders)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12908-065517200-S) | Porsche Consulting GmbH | 70629 Stuttgart | 38 | 2026-12-09 |
| 3 | [(Junior) Projektleiter - Systeme Corporate Services (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/19220-e21d4a113595bbb0-S) | Lidl Dienstleistung GmbH & Co. KG | 74206 Bad Wimpfen | 38 | 2026-12-02 |
| 3 | [(Junior) Projektleiter IT-Infrastruktur & Netzwerk (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/19220-239b0f1f46fb36c8-S) | Lidl Dienstleistung GmbH & Co. KG | 74206 Bad Wimpfen | 38 | 2026-12-02 |
| 3 | [Microsoft Power Platform Developer / Softwareentwickler (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12362-TR311046_7831CS-S) | Brunel GmbH NL Stuttgart | 70794 Filderstadt | 42 | 2026-12-03 |
| 3 | [Trainee Residenzleitung (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/19147-1795745105_3a451c81-S) | Alloheim Senioren-Residenz Obrigheim | 74847 Obrigheim, Baden | 49 | 2026-12-11 |
| 2 | [Business Process Manager (m/w/d) Finance/Controlling, befristet](https://www.arbeitsagentur.de/jobsuche/jobdetail/12117-YF-53319-YF-S) | Witzenmann GmbH | 75175 Pforzheim | 11 | 2026-12-07 |
| 2 | [Wirtschaftsingenieur (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/14225-61274742e20eafb2-S) | STÖBER Antriebstechnik GmbH + Co. KG | 75177 Pforzheim | 11 | 2026-12-04 |
| 2 | [Projektmanager Vertrieb und Projektmanagement m/w/d](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004137441-S) | TeamPower Personaldienstleistungs GmbH | 75175 Pforzheim | 11 | 2026-12-10 |
| 2 | [Projektmanager Vertrieb und Projektmanagement (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004151778-S) | Eurofins Inpac Medizintechnik GmbH | 75217 Birkenfeld, Württemberg | 17 | 2026-12-14 |
| 2 | [Business Partner IT - Datenspezialist & Prozessautomatisierung (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004154094-S) | Stadtwerke Bietigheim-Bissingen GmbH | 74321 Bietigheim-Bissingen | 22 | 2026-12-14 |
| 2 | [Business Partner IT - Datenspezialist & Prozessautomatisierung (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12951-077bf22e-dbcb-4fee--S) | Stadtwerke Bietigheim-Bissingen | 74321 Bietigheim-Bissingen | 22 | 2026-12-14 |
| 2 | [IT-Consultant (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/11858-SDE-134326-STA-S) | ITventive AG | 71634 Ludwigsburg, Württemberg | 24 | 2026-12-14 |
| 2 | [Planungsingenieur Produktion und Logistik Automotive (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12265-484348_JB5317761-S) | Ferchau  GmbH | 70435 Stuttgart | 26 | 2026-12-08 |
| 2 | [PMO Specialist (m/w/d) Strategische IT-Projekte](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004143270-S) | SThree Temp Experts GmbH | 76227 Karlsruhe, Baden | 28 | 2026-12-10 |
| 2 | [IT Inhouse Consultant Finanzen & Warenwirtschaft (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12787-273210141226-S) | dmTECH GmbH | 76227 Karlsruhe, Baden | 29 | 2026-12-14 |
| 2 | [Projektmanagement-Generalist für Netzbauprojekte (m/w/d) / Stuttgart](https://www.arbeitsagentur.de/jobsuche/jobdetail/14087-YYVWNC5LPP469NAT-S) | ACS Services GmbH | 70191 Stuttgart | 29 | 2026-12-03 |
| 2 | [Consultant Public Health - Schwerpunkt GKV Transformation (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/18989-988990551-S) | PricewaterhouseCoopers GmbH WPG | 70174 Stuttgart | 30 | 2026-12-08 |
| 2 | [IT-Consultant Informationssicherheit (all genders)](https://www.arbeitsagentur.de/jobsuche/jobdetail/13644-121033-S) | adesso | 70173 Stuttgart | 30 | 2026-12-01 |
| 2 | [Koordinator Dienstleistermanagement & AI Governance (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/10001-1004136559-S) | Innovation Group GmbH | 70178 Stuttgart | 30 | 2026-12-09 |
| 2 | [Technology Consultant (w/m/d) Data Engineering & BI](https://www.arbeitsagentur.de/jobsuche/jobdetail/13644-315967-S) | Campana & Schott | 70173 Stuttgart | 30 | 2026-12-13 |
| 2 | [Mitarbeiter Prozessmanagement (m/w/d) Stuttgart](https://www.arbeitsagentur.de/jobsuche/jobdetail/14927-1qhiae4v15d-S) | Unternehmensgruppe Dr. Eckert GmbH | 70173 Stuttgart | 30 | 2026-12-06 |
| 2 | [Supply Chain Management Spezialist (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12634-BB-647817-7878-6927-S) | Akkodis Germany Tech Experts GmbH | 70173 Stuttgart | 30 | 2026-12-02 |
| 2 | [Projektleiter/Projektmanager (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/14769-k37145.1868-S) | Arinko Stuttgart GmbH | 70372 Stuttgart | 31 | 2026-12-03 |
| 2 | [Consultant External Workforce Compliance (m/w/d) - 011226-1-KAR](https://www.arbeitsagentur.de/jobsuche/jobdetail/15297-5d5zk2ag-S) | BFI Informationssysteme GmbH | 76131 Karlsruhe, Baden | 32 | 2026-12-01 |
| 2 | [Communardo GmbH: IT-Consultant für Atlassian Lösungen (m/w/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/11956-3106461797030000-S) | Communardo GmbH | 74078 Heilbronn, Neckar | 32 | 2026-12-13 |
| 2 | [IT Workday Consultant HCM Core (d/m/w/x)](https://www.arbeitsagentur.de/jobsuche/jobdetail/13151-1663615-1-S) | Mercedes-Benz Group AG | 70565 Stuttgart | 32 | 2026-12-11 |
| 2 | [Consultant Workforce Compliance (w/m/d)](https://www.arbeitsagentur.de/jobsuche/jobdetail/12362-TR292317_7913CS-S) | Brunel GmbH NL Karlsuhe | Karlsruhe, Baden | 32 | 2026-12-04 |
| 2 | [SoftwareOne Deutschland GmbH: Associate M365 Consultant (gn) Compliance](https://www.arbeitsagentur.de/jobsuche/jobdetail/11956-2835541796166001-S) | SoftwareOne Deutschland GmbH | 70565 Stuttgart | 32 | 2026-12-02 |
<!-- JOBS:END -->
