# CNC-Drehmaschinen – SPS-Programmierung & Automatisierung
**Arbeitgeber:** Spinner Werkzeugmaschinenfabrik GmbH, Deutschland  
**Zeitraum:** Oktober 2022 – heute  
**Rolle:** SPS-Programmiererin & Automatisierungsingenieurin

---

## 📌 Projektübersicht

Entwicklung, Optimierung und Inbetriebnahme von SPS-Programmen für industrielle CNC-Drehmaschinen auf Basis von **Siemens SINUMERIK ONE** und **SINUMERIK 840D sl**. Die Maschinen werden in der Serienfertigung eingesetzt und erfordern höchste Zuverlässigkeit, Präzision und funktionale Sicherheit.

---

## 🛠️ Eingesetzte Technologien & Werkzeuge

| Bereich | Technologie |
|---|---|
| Steuerungssystem | Siemens SINUMERIK ONE, SINUMERIK 840D sl |
| SPS-Umgebung | TIA Portal V17–V20, SIMATIC Manager STEP 7 |
| Programmiersprachen | SCL, AWL, FUP, KOP |
| NC-Programmierung | G-Code, Hersteller-Zyklen |
| Kommunikation | PROFIBUS, PROFINET, OPC-UA |
| Konfiguration | Create MyConfig Expert, Topo, DOList Editor V6.8 |
| Simulation | Run My Virtual Machine (RMVM) |
| Versionsverwaltung | Git Extension, Gitea |
| Sonstige Tools | Access MyMachine P2P V4.9, SinuTrain, AutoCAD Electrical |

---

## 💡 Konzepte & Aufgabenbereiche

### 1. SPS-Programmierung
- Entwicklung und Optimierung von SPS-Programmen für CNC-Drehmaschinen
- Programmierung in **SCL** (strukturierter Text für komplexe Logik), **AWL** (Anweisungsliste für hardwarenahe Steuerung), **FUP** und **KOP**
- Strukturierung von Programmen in Funktionsbausteine (FB), Funktionen (FC) und Datenbausteinen (DB) nach modularen Prinzipien

### 2. NC-Programmierung & Hersteller-Zyklen
- Erstellung von NC-Programmen in **G-Code** für CNC-Drehmaschinen
- Entwicklung und Anpassung von **Hersteller-Zyklen** (maschinenspezifische Unterprogramme) für wiederkehrende Bearbeitungsschritte
- Parametergesteuerte Zyklen zur flexiblen Maschinennutzung

### 3. C++-Skriptentwicklung
- Entwicklung eines **Update-Agent-Prozesses** in C++
- Automatisierte Anpassung von Maschinenparametern, HMI-Masken und Variablen beim Software-Update
- Ziel: Fehlerfreie und reproduzierbare Maschinenaktualisierungen ohne manuelle Eingriffe

### 4. Maschinenparameter- & Topologieverwaltung
- Verwaltung von Maschinenparametern mit **Create MyConfig Expert**
- Topologiedarstellung und -pflege mit **Create MyConfig Topo**
- Erstellung und Pflege von DOListen (Gerätelisten) für die Inbetriebnahme

### 5. Kommunikation & Netzwerk
- Einrichtung und Integration von **PROFIBUS-** und **PROFINET-IO-Systemen** für Echtzeitkommunikation zwischen SPS und Peripheriegeräten
- **OPC-UA-Integration** für standardisierten Datenaustausch zwischen Steuerung und übergeordneter PC-Software (z. B. für Maschinendatenerfassung und Monitoring)

### 6. Funktionale Sicherheit (IEC 62061 / IEC 61508)
- Erstellung von **XML-Konfigurationsdateien** für Siemens Safety Integrated
- Programmierung und Test von **Fail-Safe-Funktionen**: STO (Safe Torque Off), SS1 (Safe Stop 1), SS2 (Safe Stop 2)
- Durchführung von **Abnahme- und Sicherheitstests** an CNC-Drehmaschinen gemäß Sicherheitsnormen
- Einsatz von F-CPUs, F-Bausteinen und Safety-I/Os

### 7. Simulation
- Virtuelle Inbetriebnahme von CNC-Maschinen mit **Run My Virtual Machine (RMVM)**
- Test und Validierung von SPS- und NC-Programmen vor realer Inbetriebnahme

---

## 🔄 Typischer Projektablauf

```
Anforderungsanalyse
        ↓
Programmstruktur entwerfen (FB/FC/DB)
        ↓
SPS-Programmierung (SCL/AWL/FUP/KOP)
        ↓
NC-Programmierung & Zyklen entwickeln
        ↓
Simulation mit RMVM (virtuelle IBN)
        ↓
PROFINET/PROFIBUS-Konfiguration
        ↓
OPC-UA Integration
        ↓
Safety-Konfiguration & XML-Erstellung
        ↓
Abnahmetest & Sicherheitstest
        ↓
Dokumentation & Übergabe
```

---

## 📈 Ergebnisse & Mehrwert

- Zuverlässige und wartungsfreundliche SPS-Programme für den Serieneinsatz
- Automatisierter Update-Prozess reduziert Inbetriebnahmezeit und Fehlerquellen
- Virtuelle Inbetriebnahme spart Zeit und minimiert Risiken bei der realen IBN
- Sichere Maschinensteuerung gemäß IEC 62061 / Siemens Safety Integrated

---

## 🔗 Zusammenhang mit anderen Projekten

Ab April 2026 zusätzlich: **HMI-Migration von Siemens WinCC auf KEBA KeView** (siehe separates Repository).
