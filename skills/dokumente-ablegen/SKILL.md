---
name: dokumente-ablegen
description: Dokumente in OwnerHub ablegen, einzeln oder als ganzen Ordner (Sammelablage), mit Liegenschaft, Kategorie, Ordner und Sichtbarkeit. Verwenden, wenn jemand eine Datei, einen Ordner oder Unterlagen einer Liegenschaft ablegen, hochladen oder verteilen will.
---

# Dokumente in OwnerHub ablegen

1. Liegenschaft bestimmen: `liegenschaften_suchen`. Nie eine ID raten.
2. `ablage_optionen` liest Kategorien, Ordner und Sichtbarkeiten dieser Verwaltung.
3. Die Sichtbarkeit genau so übernehmen, wie die Person sie nennt: «nur Verwaltung» = `verwaltung`, «Ausschuss» = `ausschuss`, «alle Eigentümer» = `alle`. Im Zweifel nachfragen, nicht raten: Ein Dokument für alle ist sofort für alle Eigentümer sichtbar.
4. Ablegen:
   - Datei direkt übergeben: `dokument_ablegen_aus_datei` mit den bestätigten Angaben.
   - Sonst `dokument_ablage_vorbereiten` und der Person den Link nennen. Der Link gilt 15 Minuten und zeigt vor dem Hochladen, was wohin abgelegt wird.
5. Viele Dateien (ein Ordner, Dutzende Dokumente): `sammelablage_vorbereiten`, der Person den Link nennen. Danach `sammelablage_dateien` lesen, die Zuordnung je Ordner zusammengefasst vorschlagen (Kategorie, Ordner, Sichtbarkeit), bestätigen lassen, dann `sammelablage_ablegen` und `sammelablage_abschliessen`.
6. Den Stand mit `ablage_status` prüfen und kurz melden, was abgelegt wurde und für wen es sichtbar ist.

Ob Eigentümer per E-Mail über neue Dokumente informiert werden, steuert OwnerHub selbst nach den Einstellungen der Verwaltung. Keine zusätzliche Mail versprechen.
