# Lab 08 – Zabbix-Installation verifizieren

> Status: **Geplant, nicht ausgeführt.** LINUX-LAB-01 ist ein fiktiver Beispielhost. Keine produktiven Systeme, keine Ucell-Daten. Echte Ergebnisse dürfen erst nach eigener Durchführung in einer autorisierten lokalen VM ergänzt werden.

## Ziel
Die Betriebsbereitschaft einer eigenen Ubuntu-VM mit Zabbix prüfen und nachvollziehbare Nachweise dokumentieren. Voraussetzung: Zabbix Server, Agent oder Agent 2 und Datenbank wurden bereits installiert. Falls nicht, zuerst die zur eigenen Version passende [offizielle Installationsanleitung](https://www.zabbix.com/download) verwenden.

## 1. Lesende Prüfungen im eigenen Linux-Lab

```bash
# Betriebssystem und Version
cat /etc/os-release
# Installierte Zabbix-Pakete
dpkg -l 'zabbix*'
# Serverversion, sofern installiert
zabbix_server -V
# Dienstzustand
systemctl is-active zabbix-server
# Je nach Installation genau einen Agent prüfen
systemctl is-active zabbix-agent
systemctl is-active zabbix-agent2
```

Ein nicht installierter alternativer Agent ist kein Fehler. Wenn der Server nicht aktiv ist, zunächst den Dienststatus lokal prüfen: `systemctl status zabbix-server --no-pager`. Keine unbereinigten Logs, Adressen oder Zugangsdaten veröffentlichen.

## 2. Frontend prüfen

1. Unter Data collection → Hosts den eigenen Testhost auswählen.
2. Unter Monitoring → Latest data nach diesem Host filtern.
3. Ein aktuelles CPU-Item auswählen und Zeitstempel sowie Einheit prüfen.
4. Den tatsächlichen Item-Key in der Item-Konfiguration nachsehen; nicht raten.
5. Zwei aufeinanderfolgende Aktualisierungen beobachten. Ein grüner Dienststatus allein beweist keine Datenerfassung.

## 3. Nachweisprotokoll (noch nicht ausgefüllt)

| Prüfung | Tatsächliches Ergebnis |
|---|---|
| Ubuntu-Version | Offen |
| Zabbix-Version | Offen |
| Server aktiv | Offen |
| Installierter Agent und Status | Offen |
| CPU-Item-Key | Offen |
| Zwei aktuelle Messzeitpunkte | Offen |
| Anonymisierter Screenshot | Offen |

Screenshot vor Veröffentlichung auf IP-Adressen, Benutzernamen, Tokens und andere identifizierende Informationen prüfen. Keine erfundenen Messwerte eintragen.

## 4. Erfolgskriterien

- [ ] Server und tatsächlich installierter Agent sind aktiv.
- [ ] Ein CPU-Item liefert mindestens zwei aktuelle Messwerte.
- [ ] Version, Item-Key und Zeitstempel sind dokumentiert.
- [ ] Nachweis ist anonymisiert und im Repository nachvollziehbar.

Wenn die Installation fehlt, bleibt der Status **geplant**. Wenn ein Dienst aktiv ist, aber keine Daten ankommen, bleibt die Datenerfassung **nicht bestätigt**.

## Nächster Schritt
Auf Grundlage des verifizierten CPU-Items eine passende Trigger-Regel im eigenen Lab definieren und PROBLEM/OK dokumentieren. Siehe [Lab 07 – simuliertes Incident-Szenario](07-zabbix-trigger-incident.md).
