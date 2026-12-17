---
name: finanzen-lesen-und-buchen
description: Liegenschaftsbuchhaltung in OwnerHub lesen (Saldenliste, Kontenblatt, Budget, Jahresbild, offene Posten, Kontoauszug eines Eigentümers) und Monatsläufe oder Zahlungen nur mit Vorschau buchen. Verwenden bei Fragen zu Zahlen, Ausständen, Budget oder dem monatlichen Lauf.
---

# Finanzen

Beträge immer als CHF 1'234.50, Daten als TT.MM.JJJJ.

## Lesen
`finanzen_stand`, `saldenliste`, `kontenblatt`, `budget`, `jahresbild`, `offene_posten`, `kontoauszug_schuldner`, `rechnungen_liste`, `zahlungen_offen`, `finanzen_laeufe`.

## Schreiben, immer mit Vorschau
- Monatslauf: `monatslauf_vorschau` → der Person zeigen → nach Bestätigung `monatslauf_ausfuehren` mit dem `vorschau_code`.
- Zahlung zuordnen: aus `zahlungen_offen` den Vorschlag zeigen → nach Bestätigung `zahlung_zuordnen` mit dem Code.
- Budget: `budget_entwurf_speichern` legt nur einen Entwurf an. Positionen vorher zeigen und bestätigen lassen.
- Rechnungen: `rechnungen_einlesen` legt Belege in den Rechnungseingang, bucht aber nichts. `rechnung_zuordnen` ordnet sie zu.

Rechnungen visieren, Zahlungen auslösen und Bankfunktionen gehen nur im Portal mit zweitem Faktor. Das nicht über den Assistenten versuchen, sondern auf das Portal verweisen.
