# Lab 11 – Linux-Netzwerkschnittstellen systematisch prüfen

> **Datentransparenz:** Dieses Lab ist eine Anleitung für ein eigenes, lokales Testsystem. Alle Hostnamen und Beispielwerte sind fiktiv. Es wurden in diesem Repository keine Live-Messungen durchgeführt. Keine produktiven Ucell-/Nokia-Systeme, echten Standortnamen, Kundeninformationen oder Betreiberkonfigurationen verwenden.

## Lernziel

Eine erste Netzwerkdiagnose auf einem Linux-Testhost strukturiert durchführen und Beobachtungen von Vermutungen trennen.

## 1. Schnittstellen und Status anzeigen

```bash
ip -br link
ip -br address
```

- `ip -br link` zeigt den Link-Zustand der Schnittstellen.
- `ip -br address` zeigt IPv4-/IPv6-Adressen.
- `lo` ist normalerweise das Loopback-Interface.
- Ein Interface mit `UP` ist administrativ aktiviert. Das allein beweist nicht, dass ein entfernter Dienst erreichbar ist.

## 2. Routing prüfen

```bash
ip route
ip route get 1.1.1.1
```

Die erste Ausgabe zeigt die Routing-Tabelle. Die zweite fragt die lokale Routing-Entscheidung für ein Ziel ab. **Sie sendet selbst keinen Ping.** Die Adresse 1.1.1.1 ist hier nur ein öffentliches Beispielziel; in abgeschotteten Labs kann dieser Test erwartungsgemäß nicht funktionieren.

## 3. Zähler und Fehler prüfen

```bash
ip -s link
```

Die Ausgabe enthält unter anderem RX (Empfang) und TX (Senden) mit Bytes, Paketen, Fehlern und Drops. Zähler sind kumulativ seit dem Start bzw. Zurücksetzen des Interfaces. Ein einzelner Wert beweist keine aktuelle Störung; bei Bedarf zwei Messzeitpunkte vergleichen.

## 4. Erreichbarkeit und DNS getrennt prüfen

Nur wenn das eigene Lab eine erlaubte Verbindung nach außen hat:

```bash
ping -c 4 1.1.1.1
getent ahosts example.com
```

- Ping zu einer IP prüft grundlegende IP-Erreichbarkeit, sofern ICMP nicht gefiltert wird.
- `getent ahosts` prüft die Namensauflösung über die konfigurierte System-NSS-Konfiguration.
- Ein fehlgeschlagener Ping allein beweist keinen Netzwerkausfall; ICMP kann blockiert sein.
- Funktionierende IP-Erreichbarkeit bei fehlgeschlagener Namensauflösung kann auf ein DNS-Problem hindeuten, muss aber weiter untersucht werden.

## 5. NOC-Entscheidungsablauf

| Beobachtung | Nächster Prüfschritt |
|---|---|
| Interface DOWN | Kabel/virtuellen Adapter und Gegenstelle im eigenen Lab prüfen |
| Keine IP-Adresse | DHCP-Status bzw. statische Konfiguration prüfen |
| Keine passende Route | Default-/statische Route und Gateway prüfen |
| IP erreichbar, Name nicht auflösbar | DNS-Konfiguration und Resolver prüfen |
| RX/TX-Errors oder Drops steigen | Zwei Zeitpunkte vergleichen; Treiber, Link und Gegenstelle untersuchen |

Keine Konfiguration ändern, bevor Ausgangszustand und mögliche Auswirkungen dokumentiert sind.

## 6. Fiktiver Incident-Eintrag

**Ticket:** LAB-NET-011  
**Host:** LINUX-LAB-01 (fiktiv)  
**Meldung:** „Netzwerkverbindung nicht verfügbar“ (fiktive Übungsmeldung)

**Beobachtung:** In dieser Übung wird angenommen, dass ein Interface keinen IPv4-Eintrag zeigt. Es liegen keine echten Messdaten vor.

**Hypothesen:** DHCP nicht erreichbar, falsches virtuelles Netzwerk oder fehlende statische IP-Konfiguration.

**Prüfplan:**
1. `ip -br link` und `ip -br address` erfassen.
2. `ip route` kontrollieren.
3. DHCP-/Netzwerkdienststatus und VirtualBox-Netzwerkmodus im eigenen Lab prüfen.
4. Erst nach bestätigter Ursache eine Änderung planen.
5. Erreichbarkeit und neue Adress-/Routeninformationen verifizieren.

**Status:** Offen – Ursache nicht bestätigt.  
**Eskalation:** Bei einer verwalteten Umgebung an das zuständige Netzwerkteam; in diesem Lab keine produktive Eskalation.

## 7. Prüfliste

- [ ] Interface-Namen und Link-Zustand erkannt
- [ ] IP-Adressen geprüft
- [ ] Routing-Tabelle interpretiert
- [ ] RX/TX-Fehler und Drops geprüft
- [ ] IP-Erreichbarkeit und DNS-Auflösung unterschieden
- [ ] Beobachtungen und Hypothesen im Ticket getrennt

## Nächster kleiner Schritt

Die Befehle auf dem eigenen Ubuntu-Testhost ausführen und nur anonymisierte, tatsächlich beobachtete Ausgaben ergänzen. Danach kann ein separater Lab-Schritt DHCP/DNS gezielt untersuchen.

---

*Alle Szenarien und Ticketdaten in diesem Dokument sind fiktiv. Reale Messwerte dürfen nur nach eigener Durchführung und ohne vertrauliche Informationen ergänzt werden.*
