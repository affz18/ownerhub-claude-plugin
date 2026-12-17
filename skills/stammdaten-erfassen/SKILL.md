---
name: stammdaten-erfassen
description: Liegenschaften, Einheiten, Eigentümer und Zugänge in OwnerHub erfassen, auch aus dem eidgenössischen Gebäuderegister (GWR) oder aus ganzen Listen (Excel, CSV, Screenshot), und Wertquoten berechnen. Verwenden beim Einrichten einer neuen Liegenschaft oder Verwaltung, bei Eigentümerlisten und bei Einladungen ins Portal.
---

# Stammdaten erfassen

Vor jedem Anlegen suchen (`liegenschaften_suchen`, `personen_suchen`), damit nichts doppelt entsteht.

## Einzelne Liegenschaft
Reihenfolge: `liegenschaft_anlegen` → `einheiten_anlegen` → `person_anlegen` → `eigentuemer_zuweisen`.
- Aus dem GWR: `gwr_vorschau` (auch für viele Adressen), der Person je Liegenschaft Gebäude und Einheiten zeigen, Typ und Eigentümer je Einheit erfragen, dann `liegenschaften_aus_gwr_anlegen`.
- Ein Paar mit gemeinsamer E-Mail: zwei Personen mit je eigenem Namen und derselben E-Mail (ein Login, eine Einladung).
- Bei mehreren Eigentümern vertritt die erste Person die Einheit an der Versammlung, ausser die Person sagt etwas anderes.

## Ganze Listen (mehr als 10 Liegenschaften oder eine Eigentümerliste)
`uebernahme_starten` und den Link nennen, oder die Liste selbst lesen und mit `uebernahme_zeilen` senden. Dann `uebernahme_status` (Spalten prüfen), `uebernahme_aufbereiten` bis fertig, Zusammenfassung und Ausnahmen nennen, mit `uebernahme_klaeren` klären. Erst nach Bestätigung `uebernahme_ausfuehren`.

## Wertquoten (Stockwerkeigentum)
`wertquoten_grundlagen` lesen, Pläne und Angaben der Person auswerten, Fehlendes erfragen. Immer mit `wertquoten_berechnen` rechnen, nie selbst. Tabelle zeigen und erst nach Bestätigung `wertquoten_setzen` mit denselben Angaben.

## Einladungen
`einladungen_senden` und `uebernahme_einladen` verschicken echte E-Mails. Vorher Namen und Adressen nennen und ausdrücklich bestätigen lassen. Den Stand meldet `zugaenge_status`.
