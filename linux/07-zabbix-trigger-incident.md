# Lab 07 — Zabbix Trigger, Incident und Recovery (Simulation)

> **Transparenz:** Dies ist ein **vollständig fiktives Dokumentations- und Analyse-Lab**. Der Betrieb eines Zabbix-Servers, die Konfiguration eines Triggers, ein CPU-Lasttest und eine reale Messung wurden **für dieses Repository nicht nachgewiesen**. Die folgenden Zeiten, Messwerte, Hosts und Tickets sind erfunden. Keine Ucell-/Nokia-Daten oder produktiven Systeme.

## Lernziel

Den vollständigen NOC-Prozess vom Monitoring-Ereignis bis zum Recovery-Vermerk dokumentieren:

1. Messwerte und Trigger-Ereignis unterscheiden.
2. Alarm-Severity und Incident-Priorität getrennt bewerten.
3. Hypothesen und bestätigte Fakten trennen.
4. Eine Schichtübergabe und Recovery-Verifikation formulieren.

**Anknüpfung:** [Zabbix-Monitoring-Design](02-zabbix-monitoring-design.md) und [Monitoring-Runbook](04-monitoring-runbook.md).

## 1. Fiktive Umgebung

| Element | Annahme für die Übung |
|---|---|
| Hostname | LINUX-LAB-01 (erfunden) |
| Betriebssystem | Ubuntu Server 24.04 LTS (geplant) |
| Monitoring | Zabbix 7.0 LTS (geplant, nicht nachgewiesen) |
| Kennzahl | CPU-Auslastung in Prozent |
| Warnschwelle | Über 85 % für 5 Minuten (didaktische Regel, keine implementierte Trigger-Expression) |
| Incident-ID | LAB-ZBX-007 |
| Impact | Kein Dienst-Ausfall bestätigt |

Die Schwelle aus diesem Szenario ist **keine allgemeine Zabbix-Empfehlung**. In der Praxis muss sie zur Umgebung, Abtastrate und zum betroffenen Dienst passen.

## 2. Simulierter Ereignisverlauf

| Uhrzeit (fiktiv) | Ereignis | Interpretation |
|---|---|---|
| 10:00 | CPU 88 % | Einzelner hoher Messwert; noch kein Beweis für einen 5-Minuten-Trigger |
| 10:01–10:05 | CPU konstant über 85 % (angenommener Verlauf) | Im Szenario ist die Bedingung für die Warnung erfüllt |
| 10:05 | Trigger wechselt auf PROBLEM | Ereignis wird im Lab-Ticket dokumentiert |
| 10:06 | Incident LAB-ZBX-007 eröffnet | Impact und Ursache noch unbestätigt |
| 10:09 | CPU 51 % (angenommen) | Wert liegt wieder unter der Schwelle |
| 10:10 | Trigger wechselt im Szenario auf OK | **Recovery-Ereignis**, nicht automatisch ein nachgewiesener Dienst-Recovery |

**Hinweis:** Die angegebenen Werte stammen nicht aus Zabbix. Die genauen Trigger-Zeitpunkte hängen bei einer echten Installation von Trigger-Ausdruck, Intervall und Auswertungslogik ab.

## 3. Incident-Ticket: LAB-ZBX-007

**Status:** Geschlossen **im fiktiven Übungsablauf**  
**Severity:** Warning (angenommen)  
**Incident-Priorität:** Vorläufig P3, da keine Dienstauswirkung bestätigt wurde; keine echte SLA-Einstufung

### Beobachtung (nur Simulation)

Der CPU-Warn-Trigger ist um 10:05 Uhr auf PROBLEM gewechselt. Es liegt kein bestätigter Ausfall eines Netzwerkdienstes vor.

### Arbeitshypothesen

- Kurzzeitig hoher Prozessbedarf
- Geplante Hintergrundaktivität
- Ressourcenengpass

**Keine Hypothese wurde im Szenario technisch verifiziert.**

### Vorgehen

1. Zeitfenster und zugehörigen Host prüfen.
2. CPU-Trend und parallel auftretende Meldungen korrelieren.
3. Wenn autorisiert: Prozesse, Dienste und Systemlast im **eigenen Testsystem** prüfen.
4. Verantwortliches Team und nächsten Aktualisierungszeitpunkt dokumentieren.
5. Bei Rückkehr des Triggers zu OK den Monitoring-Status prüfen; Dienstzustand separat bewerten.

### Abschlussnotiz (fiktiv)

Um 10:10 Uhr zeigt der Trigger im Szenario OK. Die Alarmbedingung ist damit nicht mehr aktiv. Da keine Dienstbeeinträchtigung bestätigt wurde, wird der Übungsfall mit dem Hinweis **„Root Cause nicht bestimmt“** geschlossen.

## 4. Optional: Verifikation in einem EIGENEN Zabbix-Lab

Diese Schritte sind **nur** für eine bereits vorhandene, selbst verwaltete Zabbix-Testumgebung gedacht. Sie sind hier **nicht ausgeführt** worden.

1. Im Zabbix-Frontend unter **Data collection → Hosts** prüfen, ob der eigene Linux-Testhost erfasst ist.
2. Unter **Monitoring → Latest data** den tatsächlichen CPU-Messwert und dessen Item-Key identifizieren.
3. Unter **Data collection → Hosts → Triggers** eine Übungsregel auf Grundlage des **tatsächlich vorhandenen Items** definieren. Syntax und unterstützte Funktionen anhand der installierten Zabbix-Version prüfen.
4. Das Ergebnis in **Monitoring → Problems** und die Rückkehr zum OK-Status beobachten — ohne die Systemlast künstlich auf produktiven Systemen zu erhöhen.
5. Nur **selbst beobachtete**, anonymisierte Screenshots, verwendete Softwareversionen und Zeitstempel ergänzen.

**Keine Universal-Konfiguration:** Die konkrete Trigger-Expression wird hier absichtlich nicht vorgetäuscht, da CPU-Item-Key, Monitoring-Template und Versionsdetails erst an einer echten Testinstallation überprüft werden müssen.

## 5. Fragen zur Selbstkontrolle

1. Reicht ein einzelner CPU-Wert von 88 % aus, um „über 85 % für fünf Minuten“ nachzuweisen?
2. Warum ist ein Zabbix-Recovery-Event nicht automatisch ein Nachweis, dass jede Anwendung wieder funktioniert?
3. Was muss im Incident-Ticket stehen, wenn die Ursache unbekannt ist?

<details>
<summary>Musterantworten anzeigen</summary>

1. **Nein.** Ein einzelner Messwert belegt keine durchgehend erfüllte Zeitbedingung.
2. Er bestätigt nur den definierten Trigger-Zustand; der betroffene Dienst muss je nach Impact separat verifiziert werden.
3. Bestätigte Beobachtungen, Hypothesen, bisherige Schritte, Owner, aktueller Status und nächster Prüfschritt; Ursache als **nicht bestätigt** kennzeichnen.

</details>

## 6. Prüfkriterien für das Portfolio

- [ ] Ich kann PROBLEM und OK/Recovery unterscheiden.
- [ ] Ich erkenne den Unterschied zwischen Alarm-Schweregrad und Incident-Priorität.
- [ ] Ich bezeichne fiktive Werte nicht als gemessene Daten.
- [ ] Ich kann ein Incident-Ticket mit unbestätigter Ursache sauber abschließen.
- [ ] Ich weiß, was in einem echten Zabbix-Lab noch nachgewiesen werden muss.

## Nächster kleiner Schritt

**Lab 08 — Eigene Zabbix-Installation verifizieren:** Zabbix-Version, laufende Services, Item-Key und einen echten, anonymisierten Screenshot aus der eigenen Testumgebung dokumentieren. Erst danach echte Trigger-Expressions konfigurieren oder praktische Monitoring-Kompetenz behaupten.

---

*Dieses Dokument enthält ausschließlich hypothetische Übungsdaten und keine realen Kundendaten, BTS-Konfigurationen oder Betreiberinformationen.*
