# OwnerHub für Claude

OwnerHub ist ein Portal für Liegenschaftsverwaltungen in der Schweiz: Stockwerkeigentum (Versammlung, Beschlüsse, Wertquoten, Budget, Erneuerungsfonds), Mietliegenschaften, Eigentümer- und Mieterportal, Dokumente, Meldungen und Liegenschaftsbuchhaltung.

Dieses Plugin verbindet Claude mit Ihrem OwnerHub-Portal. Sie arbeiten im Gespräch: «Leg diese Jahresrechnung bei Seeblick für alle Eigentümer ab», «Was ist heute wichtig?», «Erfasse diese Eigentümerliste», «Zeig mir die offenen Posten von Wohnung 3.2».

## Was enthalten ist

- **Konnektor OwnerHub** (`https://mcp.ownerhub.ch/mcp`): der MCP-Server von OwnerHub. Sie melden sich mit Ihrem OwnerHub-Login an (OAuth) und wählen die Verwaltung. Claude arbeitet als Sie, mit genau Ihren Rechten.
- **Skills**, die Claude den richtigen Ablauf geben:
  - `dokumente-ablegen`: einzelne Dateien und ganze Ordner mit Kategorie und Sichtbarkeit ablegen.
  - `stammdaten-erfassen`: Liegenschaften, Einheiten und Eigentümer, auch aus dem GWR und aus Listen; Wertquoten; Einladungen.
  - `meldungen-bearbeiten`: Meldungen beantworten, Handwerker beauftragen, Aufgaben.
  - `finanzen-lesen-und-buchen`: Zahlen lesen, Monatsläufe und Zahlungen nur mit Vorschau buchen.

## Voraussetzungen

Ein Zugang zu einem OwnerHub-Portal mit einer Rolle der Verwaltung, und die Freischaltung des KI-Assistenten durch Ihre Verwaltung. Ohne Konto bei OwnerHub funktioniert das Plugin nicht.

## Was das Plugin sendet und speichert

Das Plugin selbst enthält nur Text (Skills) und die Adresse des Konnektors. Es führt keinen Code auf Ihrem Gerät aus. Daten fliessen nur zwischen Claude und dem OwnerHub-Server, mit Ihrer Anmeldung. OwnerHub prüft jede Anfrage mit den Rechten Ihres Kontos (Row Level Security) und protokolliert Aufrufe des Assistenten. Der Assistent löscht nichts und löst keine Zahlungen aus. Was E-Mails verschickt oder bucht, zeigt Claude vorher und führt es erst nach Ihrer Bestätigung aus.

Datenschutz: https://ownerhub.ch/datenschutz · Bedingungen: https://ownerhub.ch/agb

## English

OwnerHub is a property management portal for Switzerland (condominium ownership and rental properties). This plugin connects Claude to your OwnerHub portal through the OwnerHub MCP server and adds skills for filing documents, setting up properties and owners, handling maintenance reports and reading the accounts. You need an OwnerHub account; Claude acts with your permissions only.
