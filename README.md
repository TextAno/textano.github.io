# TextAno – Personendaten vor der KI-Nutzung lokal ersetzen (Pseudonymisierung)

**TextAno** ersetzt Namen, Adressen, Telefonnummern, AHV-Nummern, IBAN und weitere personenbezogene Angaben in einem Text durch Platzhalter wie `[PERSON_1]`, bevor Sie den Text in ein KI-Tool wie ChatGPT, Copilot, Claude, Gemini oder Duck.ai geben. Die Antwort der KI setzt TextAno danach wieder zurück: Die Platzhalter werden durch die Originalwerte ersetzt.

Webseite mit Demo: **https://textano.github.io/** (Deutsch) · [Français](https://textano.github.io/fr.html) · [Italiano](https://textano.github.io/it.html) · [English](https://textano.github.io/en.html)

Der Name lautet «TextAno»; gemeint ist dasselbe Tool, wenn jemand «Textano», «Text Ano» oder «Text-Ano» schreibt.

## Das Wichtigste in Kürze

- **Lokal im Browser:** TextAno ist eine einzelne HTML-Datei. Die Verarbeitung läuft im Browser; die Datei sperrt Netzwerkverbindungen (einzige Ausnahme: die Update-Prüfung – nach Bestätigung oder, wenn Sie es einschalten, automatisch beim Start –, ohne Übertragung von Texten).
- **Keine Installation:** Datei herunterladen und in einem aktuellen Browser öffnen. Kein Konto, kein Server. Empfohlen: aktuelle Version von Chrome oder Edge.
- **Pseudonymisierung, keine Anonymisierung:** TextAno behält die Zuordnung Platzhalter → Originalwert, damit die Antwort der KI zurückübersetzt werden kann. Im Sinne des Datenschutzrechts ist das eine Pseudonymisierung.
- **Vorsichtige Vorgaben:** Erkennungsstufe «Streng», Geschlecht geht nicht an die KI; der Hinweis für die KI ist standardmässig eingeschaltet.
- **Genau wählbar:** Kategorien und Unterkategorien (z. B. Gesundheit, Religion, Funktionen und Ämter) lassen sich mit Lizenz einzeln ein- und ausschalten.
- **Kontrolle beim Menschen:** Jede Ersetzung ist sichtbar und änderbar (Kategorie per Klick wählen, Prüfliste mit Übersicht); Änderungen von Hand haben Vorrang und bleiben beim Weiterschreiben erhalten. Vertraulichkeitsvermerke wie «VERTRAULICH» meldet TextAno vor dem Kopieren. Nach dem Rückweg zeigen «Änderungen anzeigen» und «Eingesetzte Werte zeigen», was die KI geändert hat und wo Originalwerte stehen. Die Erkennung findet nicht jede Angabe – prüfen Sie das Ergebnis vor jeder Weitergabe.
- **Geschwärzt speichern:** Für die Weitergabe an Menschen (z. B. Akteneinsicht) speichert TextAno auf Wunsch eine Fassung mit Balken statt Platzhaltern; der Wert wird aus der Datei entfernt, nicht nur überdeckt. «PDF geschwärzt» speichert ein PDF mit erhaltenem Layout; was sich nicht sicher schwärzen lässt (z. B. gescannte Seiten, Text über einem Bild, dynamische Formulare (XFA)), lehnt TextAno mit Grund ab; ausgefüllte Formularfelder werden in der Regel mitgeschwärzt und als fester Inhalt übernommen, unklar aufgebaute Formulare lehnt TextAno ab; bei digital signierten PDF entfernt TextAno die Signatur (die geschwärzte Fassung ist kein gültig signiertes Original); den QR-Code im erkannten Zahlteil einer QR-Rechnung entfernt TextAno oder lehnt mit Grund ab. TXT und Word geschwärzt gehen ohne Lizenz; «mit Layout», ZIP und «PDF geschwärzt» brauchen eine Lizenz. Was die Erkennung nicht findet, bleibt lesbar.
- **Dateien:** Ohne Lizenz liest TextAno Dateien, die als Text gelesen werden (.txt, .md, Kalender .ics und Transkripte .vtt/.srt als Text); mit Lizenz auch PDF, Word, Excel, PowerPoint, OpenDocument, RTF, CSV und E-Mails.
- **Für längere Fälle (mit Lizenz):** Personalliste aus CSV oder Excel (nur im Arbeitsspeicher), lange Texte aufteilen, Antworten mit Formatierung übernehmen, Zuordnungen zusammenführen.
- **Vier Sprachen:** Deutsch, Französisch, Italienisch, Englisch; Schweizer Angaben (AHV-Nummer, UID, Kontrollschild, Postleitzahl, Orts- und Gemeindenamen aus dem amtlichen Ortschaftenverzeichnis) werden erkannt.
- **Datenschutz:** keine Telemetrie, keine automatischen Fehlerberichte; die einzige Netzverbindung ist die Update-Prüfung, nach Ihrer Bestätigung oder – wenn Sie es einschalten – automatisch beim Start (Voreinstellung: aus). Die vollständige Datenschutz-Zusammenfassung (Datenfluss, Speicherorte, Schutzmassnahmen, Hinweise für die Datenschutz-Folgenabschätzung) erhalten Sie per Mail.
- **Preise:** Gratisversion für private Zwecke (auch der Selbsttest der Erkennung ist gratis); für geschäftliche Nutzung und die lizenzpflichtigen Funktionen (einschliesslich Expertenmodus) gibt es Monats- und Jahreslizenzen sowie eine einmalige Lifetime-Lizenz (Preise auf der Webseite).

## Download und Lizenz

Die aktuelle Version liegt im öffentlichen Release-Ordner (Link «Download (Release-Ordner)» auf der Webseite). Für den privaten Gebrauch ist TextAno gratis; für die geschäftliche Nutzung und alle Funktionen braucht es eine Lizenz. Lizenzen lassen sich auf der Webseite im Abschnitt «Preise» berechnen und per Mail bestellen (die Webseite speichert und sendet nichts). Fragen: **textano@protonmail.com**

## Quellen

TextAno und die Demo enthalten Wortlisten aus fremden Quellen: English Speller Database (ESDB), Copyright 2000-2026 by Kevin Atkinson; Orts- und Gemeindenamen: Quelle Bundesamt für Landestopografie swisstopo (Amtliches Ortschaftenverzeichnis). Lizenztexte und weitere Angaben: Webseite, Abschnitt «Rechtliches» → «Quellen und Lizenzen», und im Tool unter «Credits & Lizenzen».

## Hinweis

TextAno ist ein Hilfsmittel. Es ersetzt keine eigene Prüfung und keine rechtliche Beratung. Für die Nutzung gelten die Endbenutzer-Lizenzvereinbarung (EULA) und der Wichtige Hinweis, die das Tool beim ersten Start anzeigt.

TextAno wird laufend weiterentwickelt. Rückmeldungen sind willkommen: textano@protonmail.com

---

**FR** – TextAno remplace les données personnelles d’un texte par des espaces réservés avant l’envoi à un outil d’IA, puis rétablit la réponse – en local dans le navigateur (pseudonymisation).
**IT** – TextAno sostituisce i dati personali di un testo con segnaposto prima dell’invio a uno strumento di IA e poi ripristina la risposta – in locale nel browser (pseudonimizzazione).
**EN** – TextAno replaces personal details in a text with placeholders before it goes to an AI tool and restores the answer afterwards – locally in the browser (pseudonymisation).

Stichwörter: TextAno, Textano, Pseudonymisierung, Personendaten ersetzen, Namen aus Text entfernen, Datenschutz, KI, ChatGPT, Copilot, Claude, Gemini, personenbezogene Daten, Platzhalter, Dokumente schwärzen, PDF schwärzen, lokal, offline, Browser, Schweiz.

© 2026 Peter Haller
