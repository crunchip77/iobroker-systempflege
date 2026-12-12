# Systempflege für Normalnutzer – Vorschläge aus dem Forum

Zusammenfassung der Diskussion im ioBroker-Forum: [Updates & Systempflege – geht das für Normalnutzer einfacher?](https://forum.iobroker.net/topic/85889/updates-systempflege-geht-das-für-normalnutzer-einfacher)

> **Stand:** 12. Dezember 2026 – die Diskussion läuft noch. Privat zusammengestellt, nichts Offizielles von ioBroker. Gedacht als Grundlage, falls die Punkte z. B. im Dev-Meeting besprochen werden. Ein Großteil der Admin-Änderungen steckt in **8.3.17**, aktuell ist **8.3.29**. js-controller **8.0.0** („Nicole“) ist seit dem 10.12. im Latest ([Forum](https://forum.iobroker.net/topic/86059/js-controller-8.0.0-nicole-im-latest)); **stable** bleibt **7.2.5**. Im Admin nur mit Repository „Beta (latest)“, Admin mindestens **8.3.25**.

## Worum es geht

Viele Nutzer wollen ihr Haus automatisieren, müssen sich aber nebenbei um Betriebssystem, Node.js, js-controller und Adapter kümmern. Im Thread hat sich gezeigt: ioBroker bringt dafür schon einiges mit (Updates und Controller-Upgrade aus dem Admin, automatische Adapter-Updates, Hinweise auf OS-Updates und Neustart in der Glocke, eine empfohlene Node-Version im Repository). Vieles ist aber verstreut oder nur im Terminal sichtbar, z. B. über `iob diag`.

Ein kuratiertes Gesamt-Release wie bei Debian oder Home Assistant passt nicht zu ioBroker, weil die Adapter bewusst unabhängig sind. Die Vorschläge unten bauen deshalb auf vorhandenen Teilen auf.

## Übersicht

| Thema | Stand | Begründung |
|------|------|-------------|
| Widerspruch in der Update-Doku (Punkt 6) | erledigt | [ioBroker.docs #1013](https://github.com/ioBroker/ioBroker.docs/issues/1013), behoben mit [PR #1014](https://github.com/ioBroker/ioBroker.docs/pull/1014) |
| Node nicht mehr empfohlen (Teil von Punkt 1) | in Admin **8.3.17** | [ioBroker.admin #3746](https://github.com/ioBroker/ioBroker.admin/issues/3746) / [PR #3747](https://github.com/ioBroker/ioBroker.admin/pull/3747). Systemstatus-Kachel: Node-Check von Bluefox zugesagt, PR noch nicht da |
| OS-Version läuft aus (Teil von Punkt 1) | Admin **8.3.23** + js-controller **8.0.0**, Issue geschlossen | [ioBroker.admin #3535](https://github.com/ioBroker/ioBroker.admin/issues/3535): js-controller 8.0.0 legt `osUnsupported` / `osOutdated` an (`distro-info-data`, nicht in Docker). Die Kachel „Systemstatus“ zeigt „Achtung“ bei offenen Systemmeldungen. Restliche `iob diag`-Punkte nicht Teil dieses Fixes |
| Warnung vor Major-Update (Punkt 2) | in Admin **8.3.17** | [ioBroker.admin #3161](https://github.com/ioBroker/ioBroker.admin/issues/3161) / [PR #3763](https://github.com/ioBroker/ioBroker.admin/pull/3763) |
| Letztes Backup anzeigen, Backup vor Update (Punkt 3) | in Admin **8.3.17**, Issue geschlossen | [#3750](https://github.com/ioBroker/ioBroker.admin/issues/3750) zu (6.12.): letztes BackItUp-Backup in Dialogen und Übersicht, Backup vor dem Update startbar, ohne BackItUp Hinweis auf `iob backup`. Ab **8.3.27** in Docker ohne BackItUp kein Hinweis. Zweiter Speicherort (CIFS/FTP/Cloud) laut Bluefox nicht Teil davon |
| Vorherige Adapter-Version markieren (Punkt 7) | in Admin **8.3.23** + js-controller **8.0.0**, Issue geschlossen | Hinweis im Dialog: Admin **8.3.17**. js-controller 8.0.0 speichert `previousVersion` ([#3645](https://github.com/ioBroker/ioBroker.js-controller/issues/3645) / [PR #3667](https://github.com/ioBroker/ioBroker.js-controller/pull/3667)). „(previous)“ in Admin **8.3.23** ([#3751](https://github.com/ioBroker/ioBroker.admin/issues/3751)). Nicht Teil des Fixes: Hinweis nach Fehlstart, Dialog weiter Expertenmodus |
| Adapter braucht neuere Node, Plus installiert trotzdem (Punkt 10) | in Admin **8.3.17** | [ioBroker.admin #3753](https://github.com/ioBroker/ioBroker.admin/issues/3753) / [PR #3762](https://github.com/ioBroker/ioBroker.admin/pull/3762). [#3752](https://github.com/ioBroker/ioBroker.admin/issues/3752) geschlossen |
| Docker: Image-Tag statt `latest` (Punkt 8) | Issue da, PR zugesagt, noch nicht da | [ioBroker.docs #1016](https://github.com/ioBroker/ioBroker.docs/issues/1016). Bluefox: Abschnitt in `install/docker.md` (Backup, Tag merken, pull, up, Rollback). Kein PR, `docker.md` dazu unverändert |
| Eine Übersicht statt vier Stellen (Teil von Punkt 1) | an vorhandene Issues gehängt | Kommentare an [#3750](https://github.com/ioBroker/ioBroker.admin/issues/3750), [#1914](https://github.com/ioBroker/ioBroker.admin/issues/1914), [#3746](https://github.com/ioBroker/ioBroker.admin/issues/3746) |
| `iob diag` in der Kachel „Systemstatus“ (Punkt 1) | teilweise in **8.3.23** + js-c **8.0.0** | Offene Systemmeldungen: [#3535](https://github.com/ioBroker/ioBroker.admin/issues/3535) geschlossen. Node-Check in der Kachel eigener PR (zugesagt, noch nicht da). Rest (root, 32 Bit, Vorabversionen, leeres Backup-Verzeichnis, ausdrückliches „alles in Ordnung“) war [Kommentar](https://github.com/ioBroker/ioBroker.admin/issues/3535#issuecomment-7224474368), Issue ist zu |
| Planbare Node-Empfehlung (Punkt 4) | ausstehend, eher Dev-Meeting | Thomas Braun vorgeschlagen, mcm1957 einverstanden als Empfehlung. Kein Code, sondern Absprache |
| Ablauf der Releases in der Doku (Punkt 5) | ausstehend, eher Dev-Meeting | Vorschlag von OliverIO, gehört ins Docs-Repo |
| Rücksprung auf die alte Controller-Version bei fehlgeschlagenem Update | noch klären | mcm1957: „muss man sich ansehen“. Technisch unklar, ob das mit npm so einfach ginge wie bei HA OS |
| Abkündigungen mit Datum | bewusst nicht als Issue | mcm1957: beim Core in den letzten Jahren kaum etwas weggefallen, bei Adaptern nur der Maintainer. Bleibt im Auge |
| Kuratiertes Gesamt-Release, fester Rhythmus, Reparaturen-Seite wie bei HA | bewusst nicht | Passt nicht zu unabhängigen Adaptern bzw. müsste jeder Adapter-Entwickler umsetzen |

## Vorschläge

### 1. Ergebnis von `iob diag` im Admin anzeigen

**Heute:** `iob diag` prüft schon vieles und markiert es farbig: Ausführung als root, 32-Bit-System, Abweichung von der empfohlenen Node-Hauptversion, nicht mehr unterstütztes OS (über `distro-info`), Vorabversionen von Node oder js-controller. In der nächsten Version kommen weitere Bereiche dazu, z. B. ein leeres Backup-Verzeichnis. Sichtbar ist das aber nur, wenn man `iob diag` im Terminal aufruft.

Die Übersicht im Admin hat schon eine Kachel „Systemstatus“. Ab Admin **8.3.23** zeigt sie „Achtung“, wenn der Host offene Systemmeldungen hat (z. B. OS ohne Security-Updates); ein Klick listet sie. Ob Node unter der Empfehlung liegt oder lange kein Backup lief, steckt nicht in diesem Check.

**Vorschlag:** Diese Ampel im Admin anzeigen, prominent, aber ohne dass man sie ständig wegklicken muss, z. B. in der vorhandenen Kachel „Systemstatus“. Die Regeln müssen nicht neu definiert werden, sie werden in `iob diag` schon gepflegt.

Dazu gehört, die verstreuten Infos an einer Stelle zu sammeln. Heute liegen letztes Backup, freier Speicher, neuer js-controller, Adapter-Updates und die Glocke auf verschiedenen Seiten. Die Übersicht kann das aufnehmen, ohne eine neue Seite: Systemstatus (dieser Punkt), letztes Backup ([#3750](https://github.com/ioBroker/ioBroker.admin/issues/3750)), sichtbares Controller-Update ([#1914](https://github.com/ioBroker/ioBroker.admin/issues/1914)). Kommentare dazu an den drei Issues.

**Aus dem Thread:** Thomas Braun ([#53](https://forum.iobroker.net/post/1364694), [#31](https://forum.iobroker.net/post/1364633)), mcm1957: umsetzbar, wenn die Regeln definierbar sind ([#47](https://forum.iobroker.net/post/1364687)), OliverIO: prominent, ohne wiederholtes Wegklicken ([#45](https://forum.iobroker.net/post/1364684))

**Status:** teilweise erledigt. Node-Meldung in der Glocke ab Admin **8.3.17**. Systemstatus-Kachel ab **8.3.23**: „Achtung“ bei offenen Systemmeldungen; die OS-Meldungen kommen vom js-controller **8.0.0** (#3535 geschlossen). Node-Check in der Kachel: eigener PR zugesagt, noch nicht da. Restliche `iob diag`-Punkte (root, 32 Bit, Vorabversionen, leeres Backup-Verzeichnis) nicht Teil von #3535. Letztes Backup in der Übersicht ab 8.3.17 (#3750 geschlossen).

Zwei Teile davon:

- **Node-Version nicht mehr empfohlen:** Das Repository nennt `nodeJsRecommended`, eine Meldung gab es bisher aber nicht. Idee aus dem Thread: wiederkehrende Erinnerung plus Log-Eintrag, kein hartes Abschalten – mcm1957 ([#35](https://forum.iobroker.net/post/1364641)). → [ioBroker.admin #3746](https://github.com/ioBroker/ioBroker.admin/issues/3746), in Admin **8.3.17** ([PR #3747](https://github.com/ioBroker/ioBroker.admin/pull/3747)): Warnung im Log und Meldung in der Glocke, höchstens alle 7 Tage, bei Docker mit Hinweis auf ein neueres Image. Die Kachel „Systemstatus“ soll laut Bluefox in einem eigenen PR nicht mehr OK zeigen, wenn Node unter der Empfehlung liegt; der PR ist noch nicht da.
- **OS-Version läuft aus:** Es gibt eine Meldung für Paket-Updates, aber keine, wenn die Debian-Version selbst ausläuft. → [ioBroker.admin #3535](https://github.com/ioBroker/ioBroker.admin/issues/3535) (von mcm1957), ergänzt um den Hinweis auf `distro-info` von Thomas Braun ([#31](https://forum.iobroker.net/post/1364633)). js-controller **8.0.0** prüft beim Start `/etc/os-release` und `distro-info-data` und legt `osUnsupported` (alert) bzw. `osOutdated` (notify) an; gelöschte Meldungen kommen beim nächsten Start wieder. In Docker und ohne `distro-info-data` entfällt das. Admin **8.3.23** zeigt die Kachel „Systemstatus“ auf „Achtung“, Issue geschlossen. Die übrigen `iob diag`-Punkte (root, 32 Bit, Vorabversionen, leeres Backup-Verzeichnis, ausdrückliches „alles in Ordnung“) waren als [Kommentar](https://github.com/ioBroker/ioBroker.admin/issues/3535#issuecomment-7224474368) vorgeschlagen, sind in diesem Fix nicht enthalten.

Verwandt, zum Node-Update aus dem Admin: [ioBroker.admin #2553](https://github.com/ioBroker/ioBroker.admin/issues/2553) (Dialogtext missverständlich, der Knopf aktualisiert nur innerhalb der installierten Hauptversion) und [#3152](https://github.com/ioBroker/ioBroker.admin/issues/3152) (bei einer neuen Hauptversion zeigt der Knopf ein Update an, führt es aber nicht aus)

### 2. Große Versionssprünge in der Glocke kennzeichnen

**Heute:** Die Meldung „Adapter-Updates verfügbar“ ist eine einfache Liste. Ein Major-Update (z. B. BackItUp 4 → 5) steht genauso drin wie ein kleiner Patch. Nur der js-controller bekommt einen eigenen Text.

**Vorschlag:** Major-Updates markieren und darauf hinweisen, vorher den Changelog zu lesen.

**Aus dem Thread:** Vorschlag von mcm1957 ([#44](https://forum.iobroker.net/post/1364681))

**Status:** in Admin **8.3.17** → [ioBroker.admin #3161](https://github.com/ioBroker/ioBroker.admin/issues/3161), [PR #3763](https://github.com/ioBroker/ioBroker.admin/pull/3763). Bestätigung bei Major-Wechsel wie auf der Konsole, Majors in der Liste „alle aktualisieren“ markiert.

### 3. Backup vor dem Controller-Update per Knopf

**Heute (ab Admin 8.3.17):** Update-Dialoge und Übersicht zeigen das letzte Backup von BackItUp, vor dem Update kann ein Backup gestartet werden ([Changelog](https://github.com/ioBroker/ioBroker.admin/releases/tag/v8.3.17) zu #3750). Der Upgrade-Manager des js-controllers selbst enthält weiter keinen automatischen Backup-Schritt. Automatisch gesichert werden sonst Objekte und States (jsonl alle 2 Stunden, Redis nicht) bzw. BackItUp.

**Vorschlag:** Vor dem Update per Knopf anbieten, `iob backup` auszuführen. Einrichten muss der Nutzer dafür nichts, der Befehl ist eingebaut.

**Aus dem Thread:** mcm1957 ([#44](https://forum.iobroker.net/post/1364681)), OliverIO ([#45](https://forum.iobroker.net/post/1364684))

**Status:** in Admin **8.3.17**, [#3750](https://github.com/ioBroker/ioBroker.admin/issues/3750) geschlossen (6.12.). Bluefox: zweiter Speicherort (CIFS/FTP/Cloud) ist nicht Teil davon. Ohne BackItUp verweist der Dialog auf `iob backup`; ab Admin **8.3.27** entfällt dieser Hinweis in Docker, wenn BackItUp nicht installiert ist.

**Verwandt:** [ioBroker.admin #1914](https://github.com/ioBroker/ioBroker.admin/issues/1914) – ein verfügbares js-controller-Update auffälliger im Admin anzeigen

### 4. Planbare Node-Empfehlung

**Heute:** Die empfohlene Node-Version ändert sich „irgendwann, wenn das Bauchgefühl sagt, es ist langsam an der Zeit“ – Thomas Braun ([#38](https://forum.iobroker.net/post/1364646)).

**Vorschlag:** Die Empfehlung an den Release-Plan von Node.js koppeln, z. B. immer zum gleichen Zeitpunkt im Jahr. Adapter-Entwickler und Nutzer könnten den Wechsel dann einplanen. Ausdrücklich als Empfehlung, nicht als Pflicht.

**Aus dem Thread:** Thomas Braun ([#33](https://forum.iobroker.net/post/1364638)), mcm1957 einverstanden, solange es eine Empfehlung bleibt ([#40](https://forum.iobroker.net/post/1364659))

**Status:** offen

### 5. Ablauf der Releases in der Doku beschreiben

**Heute:** Für den js-controller gibt es im Forum Ankündigungen wie „jetzt für alle User im STABLE“, für Adapter legt ein Automatismus ein Issue an, wenn eine Version reif für stable ist. Nachlesen kann man den Ablauf aber nirgends.

**Vorschlag:** Eine Seite „Releases“ in der Doku: wie js-controller und Admin von beta nach stable kommen, ungefähre Mindestzeit, wo angekündigt wird. Für Adapter eine kurze Beschreibung des Wegs von latest nach stable bzw. eine Empfehlung im README-Template.

**Aus dem Thread:** OliverIO ([#43](https://forum.iobroker.net/post/1364680), [#50](https://forum.iobroker.net/post/1364691))

**Status:** offen

### 6. Widerspruch in der Update-Doku beheben

**Vorher:** [Updaten](https://www.iobroker.com/docs/install/update.md) nannte die Reihenfolge Adapter → js-controller → Node.js, [Updates einspielen](https://www.iobroker.com/docs/tutorial/updates.md) genau umgekehrt. Docker kam auf beiden Seiten nicht vor.

**Status:** erledigt → [ioBroker.docs #1013](https://github.com/ioBroker/ioBroker.docs/issues/1013), behoben mit [PR #1014](https://github.com/ioBroker/ioBroker.docs/pull/1014) (gemergt am 23.11.2026). Beide Seiten nennen jetzt Adapter → js-controller → Node.js. Neu dazugekommen sind ein Hinweis für Docker (neues Image statt `iobroker nodejs-update` bzw. `apt`) und, auf Anregung von mcm1957 im Issue, ein Abschnitt für den Fall, dass ein Adapter schon eine neuere Node-Version verlangt. Was im Admin daraus folgt, steht unter Punkt 10. Was beim Docker-Weg noch fehlt, unter Punkt 8.

### 7. Rückweg nach einem Adapter-Update

**Heute:** Absturzschleifen werden gestoppt und in der Glocke gemeldet. Hinweis im Dialog, dass ein Downgrade nur den Code ersetzt: Admin **8.3.17**. js-controller **8.0.0** speichert `common.previousVersion` / `previousInstalledFrom` ([PR #3667](https://github.com/ioBroker/ioBroker.js-controller/pull/3667)). Admin **8.3.23** markiert diese Version als „(previous)“; fehlt sie in der Liste, gibt es eine Zeile mit Quelle und Knopf „Use this version“. Der Dialog bleibt Expertenmodus.

**Vorschlag (offen):** Nach fehlgeschlagenem Start auf die vorherige Version hinweisen.

**Status:** [#3751](https://github.com/ioBroker/ioBroker.admin/issues/3751) geschlossen (Admin **8.3.23**). Bluefox: Hinweis nach Fehlstart und Expertenmodus sind nicht Teil dieses Fixes.

### 8. Docker: Image-Tag statt `latest`

**Heute:** Die Glocke kann `dockerUpdate` melden, wenn ein neues offizielles Image da ist. Die Doku sagt seit #1013, dass Node und OS mit dem Image kommen. Viele Compose-Dateien nutzen trotzdem `latest`. Dann ist unklar, auf welchem Stand man ist, und zurück geht schwer.

**Vorschlag:** In der Doku die Schritte festhalten: Tag pinnen, neues Image ziehen, Container neu anlegen (Daten im Volume bleiben). In der Übersicht oder in der Glocke den aktuellen und den neuen Tag nennen, wenn die Meldung schon kommt.

**Status:** → [ioBroker.docs #1016](https://github.com/ioBroker/ioBroker.docs/issues/1016). Bluefox sagt zu: Abschnitt in `install/docker.md` (Backup, aktuellen Tag merken, `docker compose pull` / `up -d`, Rollback) und Verweise von den Update-Seiten. PR noch nicht da (Stand 12.12.).

### 9. Adapter-Updates nach Größe gruppieren

Siehe Punkt 2. Die Markierung in der Liste „alle aktualisieren“ ist ab Admin **8.3.17** dabei. Die Glocke bleibt eine flache Liste.

### 10. Adapter braucht neuere Node.js – Plus installiert trotzdem

**Vorher:** Updates: Version rot, Bestätigen-Knopf im Dialog deaktiviert. Neuinstallation: Plus prüfte nur das Betriebssystem, npm brach mit exit 25 ab (Testhost Admin 8.3.15, js-controller 7.2.5, Node 22, Adapter aus latest mit `>= 24`).

**Status:** in Admin **8.3.17** → [ioBroker.admin #3753](https://github.com/ioBroker/ioBroker.admin/issues/3753) / [PR #3762](https://github.com/ioBroker/ioBroker.admin/pull/3762). [#3752](https://github.com/ioBroker/ioBroker.admin/issues/3752) geschlossen. js-controller **8.0.0** prüft Abhängigkeiten vor `iobroker upgrade` (auch vom Admin genutzt) und lehnt ab, bevor Instanzen stoppen; automatische Upgrades mit unerfüllten Deps gelten nicht mehr als Erfolg.

## Gesehen bei Home Assistant (noch nicht diskutiert)

Verglichen mit einer HA-OS-Installation (Stand 2026.11) und der HA-Doku. Vieles davon hat ioBroker auch: Changelog im Update-Dialog, Version ignorieren, Warnung vor Major-Updates auf der Konsole, BackItUp bei der Neuinstallation über den Installer mit täglichem Minimal-Backup ab Werk (02:48 Uhr, lokal, 10 Tage aufbewahrt), letztes und nächstes Backup im BackItUp-Reiter, freier Speicherplatz und neuer js-controller unter „Hosts“, Meldungen in der Glocke z. B. bei wenig Speicherplatz, bei einer ständig abstürzenden Instanz (wird gestoppt) oder einer zurückgezogenen Version (Instanz wird deaktiviert).

Was HA anders macht:

| Bei Home Assistant | Bei ioBroker heute |
|------|-------------|
| Im Update-Dialog steht „Letztes automatisches Backup vor 6 Stunden“, daneben ein Schalter „Automatisches Backup vor dem Update“ (Voreinstellung wählbar, pro Update änderbar) | Ab Admin 8.3.17: letztes BackItUp-Backup in Update-Dialogen und Übersicht, Backup vor dem Update startbar. [#3750](https://github.com/ioBroker/ioBroker.admin/issues/3750) geschlossen; ab 8.3.27 in Docker ohne BackItUp kein Hinweis. Zweiter Speicherort nicht Teil davon |
| Bei App-Updates „Backup der letzten Version behalten“ als Rückweg per Knopf | Ab Admin 8.3.23 markiert „bestimmte Version installieren“ die vorherige als „(previous)“ (js-controller **8.0.0**). Daten des Adapters kommen dabei nicht mit zurück. Dialog weiter Expertenmodus. → [#3751](https://github.com/ioBroker/ioBroker.admin/issues/3751) geschlossen. Verwandt, aber nicht dasselbe: [#2973](https://github.com/ioBroker/ioBroker.admin/issues/2973) (Downgrade auf die Version im Repository) |
| Startet HA nach einem Core-Update nicht, spielt der Supervisor die alte Version zurück, sichert das Log und meldet das | Das Controller-Update per Knopf stoppt den Controller, installiert und startet neu. Ein Fehler wird gemeldet, ein Rücksprung auf die alte Version passiert nicht. mcm1957: „muss man sich ansehen“ ([#56](https://forum.iobroker.net/post/1364786)) |
| Der Supervisor prüft stündlich, u. a. „kein aktuelles Backup“, Speicherplatz, Neustart nötig. Behobene Probleme verschwinden von selbst, ohne Probleme steht dort „Aktuell stehen keine Reparaturen an“ | Speicherplatz und „Neustart nötig“ meldet der js-controller auch in der Glocke. Ab Admin 8.3.23: Kachel „Systemstatus“ auf „Achtung“ bei offenen Systemmeldungen (#3535). Eine Prüfung auf ein aktuelles Backup gibt es nicht (`iob diag` merkt in der noch nicht veröffentlichten Version ein leeres Backup-Verzeichnis an). Siehe Punkt 1 |
| Wichtige Infos gesammelt in der Systemübersicht, z. B. „Letzte Datensicherung vor 6 Stunden“, „39 % belegt“ | Auch vorhanden, aber verteilt auf BackItUp-Reiter, Hosts und Glocke |
| Regel für die Entwickler: Was für Nutzer wegfällt, muss mindestens 6 Monate vorher angekündigt werden, mit Meldung, ab welcher Version es nicht mehr geht ([Doku](https://contributors.home-assistant.io/core/development/deprecating/)) | Siehe „Abkündigungen mit Datum“ unten. mcm1957: Beim Core ist in den letzten Jahren kaum etwas weggefallen, bei Adaptern kann nur der Maintainer ankündigen. Weil niemand eine neue Major-Version sofort einspielen muss, ist die Ankündigung im Grunde gegeben ([#56](https://forum.iobroker.net/post/1364786)) |

Zur Einordnung:

- Rücksprung und die stündlichen Systemprüfungen macht bei HA der Supervisor. Den gibt es nur auf HA OS (und der Supervised-Installation), nicht bei der reinen Docker-Installation.
- Auf der Reparaturen-Seite landen zwei Arten von Meldungen: zentrale vom System (Supervisor und HA-Core, z. B. Backup, Speicherplatz, Neustart, veraltete Konfiguration) und Meldungen der Integrationen selbst (laut HA-Doku z. B. zu alte Gerätefirmware, abgeschaltete API, nicht mehr unterstützte Konfiguration). Letztere müssen die Integrationen tatsächlich selbst umsetzen, wie mcm1957 angemerkt hat ([#44](https://forum.iobroker.net/post/1364681)).
- Bei ioBroker gibt es für beides schon Gegenstücke: Adapter können eigene Meldungen in der Glocke anlegen (BackItUp z. B. bei fehlgeschlagenen Backups), zentrale Meldungen kommen vom js-controller. Außerdem kann ein Entwickler über die Admin-Meldungen gezielt alle Installationen mit einer bestimmten Adapterversion anschreiben, z. B. wenn eine API abgeschaltet wurde. Das wird laut mcm1957 aber kaum genutzt, und API-Abschaltungen sind meist Reaktion statt Ankündigung ([#57](https://forum.iobroker.net/post/1364787)). Was fehlt, sind vor allem die Prüfungen aus `iob diag` im Admin und eine Prüfung auf ein aktuelles Backup (Punkt 1).

## Bewusst nicht weiterverfolgt

| Idee | Warum nicht |
|------|-------------|
| Kuratiertes Gesamt-Release (wie Debian oder Home Assistant) | Adapter sind bewusst unabhängig, zu viel „Wildwuchs“, den man nicht beeinflussen kann – Thomas Braun ([#29](https://forum.iobroker.net/post/1364616)) |
| Fester Release-Rhythmus | Bei Freiwilligen kann niemand Termine garantieren – mcm1957 ([#44](https://forum.iobroker.net/post/1364681)). Besser: angekündigter Termin mit Vorlauf – OliverIO ([#43](https://forum.iobroker.net/post/1364680)), siehe Punkt 5 |
| Reparaturen-Seite wie bei Home Assistant | Müsste von den Adapter-Entwicklern umgesetzt werden – mcm1957 ([#44](https://forum.iobroker.net/post/1364681)). Alle Zustände und Kombinationen vorauszudenken wird schwierig – OliverIO ([#45](https://forum.iobroker.net/post/1364684)) |
| Abkündigungen mit Datum | Für js-controller und Admin denkbar, im Auge behalten – mcm1957 ([#44](https://forum.iobroker.net/post/1364681)) |

## Herkunft

Ursprünglich stand hier der Entwurf „Stack Care“, ein Konzept für versionierte Gesamt-Releases und eine eigene Admin-Seite „Systempflege“. Im Thread hat sich gezeigt, dass das nicht zu ioBroker passt und vieles schon vorhanden ist. Der alte Entwurf liegt unter [`archiv/`](archiv/).

## Lizenz

Texte: [CC BY-SA 4.0](LICENSE)
