# Lab 10 – SNMP-Interface-Monitoring (Lernlabor)

> **Status: Konzept und Übungsszenario – nicht praktisch verifiziert.** Alle Hostnamen, IP-Adressen, Interface-Werte und Ereignisse in diesem Dokument sind fiktiv. Es wurden keine echten SNMP-Abfragen oder Zabbix-Messungen durchgeführt. Keine Ucell-/Nokia-Konfigurationen, Kundendaten oder produktiven Systeme verwenden.

## 1. Lernziel

Die grundlegenden SNMP-Informationen einer Netzwerkschnittstelle verstehen und einen Interface-Ausfall aus NOC-Sicht dokumentieren.

SNMP besteht vereinfacht aus:
- **Manager:** Monitoring-System, z. B. Zabbix.
- **Agent:** SNMP-Dienst auf dem überwachten Gerät.
- **OID:** Kennung eines Messwerts.
- **GET:** Abfrage eines Werts.
- **WALK:** Lesen eines OID-Unterbaums.
- **Trap:** Vom Gerät gesendete Ereignismeldung.

## 2. Relevante Interface-Objekte

| Objekt | Bedeutung |
|---|---|
| ifName | Schnittstellenname |
| ifOperStatus | Betriebszustand der Schnittstelle |
| ifAdminStatus | Administrativ konfigurierter Zustand |
| ifInOctets / ifHCInOctets | Empfangene Bytes |
| ifOutOctets / ifHCOutOctets | Gesendete Bytes |
| ifInErrors | Empfangsfehler |
| ifOutErrors | Sendefehler |

Die Objekte gehören zur IF-MIB. Für produktive Auswertungen sind geeignete 64-Bit-Zähler (HC) und deren zeitliche Differenz zu bevorzugen. Ein Byte-Zähler allein ist keine Bandbreitenangabe.

## 3. Fiktives Übungsszenario

| Merkmal | Beispielwert |
|---|---|
| Gerät | SW-LAB-01 |
| Interface | eth0 |
| ifAdminStatus | up |
| ifOperStatus | down |
| Ereignis | Interface nicht betriebsbereit |
| Severity | Average (Übungsannahme) |
| Ticket | LAB-SNMP-010 |

**Interpretation:** Administrativ ist das Interface eingeschaltet, operativ jedoch nicht betriebsbereit. Die Ursache ist damit noch nicht bekannt. Mögliche Prüfbereiche sind Kabel/Link, Gegenstelle, Portzustand und Gerätemeldungen. Dies sind Hypothesen, keine bestätigten Ursachen.

## 4. NOC-Analyse und Ticket

**Titel:** Interface eth0 – operativer Status DOWN  
**Status:** Offen – im fiktiven Szenario  
**Priorität:** Vorläufig P2; abhängig von Redundanz und Dienstauswirkung neu bewerten.

**Beobachtung:** ifAdminStatus = up, ifOperStatus = down.

**Prüfschritte:**
1. Prüfen, ob das Ereignis aktuell und wiederholbar ist.
2. Betroffene Schnittstelle und abhängige Dienste identifizieren.
3. Gegenstelle und Link-Status durch das zuständige Team prüfen lassen.
4. Fehlerzähler und Ereignisverlauf vergleichen.
5. Bei bestätigter Auswirkung nach Runbook eskalieren.
6. Recovery erst nach erneutem UP-Status und erforderlicher Dienstprüfung dokumentieren.

**Abschluss:** Nicht schließen, solange Ursache, Auswirkung oder Wiederherstellung ungeklärt sind.

## 5. Sichere Verifikation im eigenen Lab

Nur in einer selbst verwalteten Testumgebung und mit ausdrücklicher Berechtigung arbeiten.

Auf einem Linux-Testhost zunächst lokal die Schnittstellen anzeigen:

```bash
ip -br link
ip -s link
```

Falls ein SNMP-Agent bereits bewusst eingerichtet wurde, kann ein autorisierter SNMP-Manager die IF-MIB lesend abfragen. Beispielsyntax (Zieladresse und Zugangsdaten sind Platzhalter; keine echten Secrets in GitHub speichern):

```bash
snmpwalk -v3 -l authPriv -u <BENUTZER> \
  -a SHA -A '<AUTH_SECRET>' -x AES -X '<PRIV_SECRET>' \
  <LAB-IP> IF-MIB::ifName
```

Die konkrete SNMPv3-Konfiguration hängt von Agent, Paketversion und Betriebssystem ab. Secrets ausschließlich interaktiv bzw. über sichere lokale Konfiguration bereitstellen; niemals in Shell-History, Screenshots oder Repository veröffentlichen. Keine SNMPv1/v2c-Community-Strings wie `public` in erreichbaren Netzen verwenden.

## 6. Prüfkriterien

- [ ] Unterschied zwischen Admin- und Oper-Status erklären.
- [ ] ifName, ifOperStatus und Fehlerzähler zuordnen.
- [ ] Einen Messwert nicht mit einer bestätigten Ursache verwechseln.
- [ ] Incident mit Beobachtung, Auswirkung, Hypothesen und nächstem Schritt dokumentieren.
- [ ] Erst nach eigener Durchführung echte, anonymisierte Nachweise ergänzen.

## 7. Nächster Schritt

**Lab 11 – Interface-Status und Fehlerzähler vergleichen:** Im eigenen Linux-Testsystem `ip -s link` ausführen, Ausgabe lokal interpretieren und nur anonymisierte, tatsächlich erhobene Ergebnisse dokumentieren.

---
*Dieses Dokument ist Lernmaterial mit einem fiktiven Szenario. Es belegt keine praktische SNMP-Installation oder produktive Monitoring-Erfahrung.*
