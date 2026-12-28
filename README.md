# Kleines Wunder

Interaktive Baby-Zeitreise als statische Website. Öffne index.html im Browser. Kein Account und kein eigener Server erforderlich.

- Tagesregler (4+0 bis 40+0), Navigation um je einen Tag, Heute-Taste.
- Voraussichtlichen Geburtstermin über „Termin“ lokal im Browser speichern; ein persönlicher Geschenk-Link legt den Standardtermin fest, jederzeit lokal änderbar. Ohne Geschenk-Link beginnt die Seite im neutralen Beispielmodus.
- Hell, Dunkel und Systemdarstellung.
- NHS-Längenrichtwerte (4, 6, 8, 9, 10, 12, 14, 16, 17, 18, 19, 20, 24, 28, 32, 36, 40 Wochen), ab Woche 20 Wechsel der Messmethode. WHO-Referenzmedian ab Woche 14 aus Tabelle 11 (https://doi.org/10.1371/journal.pmed.1002220). Lineare Interpolation der vorhandenen Referenzpunkte, keine individuellen Messwerte. Symbolische Größenvergleiche.
- 3D-Demo: beim Seitenaufruf öffnet sich der offizielle Sketchfab-Viewer automatisch in einem getrennten Data-URL-Rahmen ohne Zugriff auf lokale persönliche Angaben. Die 13,333-Sekunden-Morphanimation von arloopa (Take 001) wird über beide Tagesregler gesteuert. Die Zuordnung der Animationszeit zu 4+0 bis 40+0 ist illustrative Interpolation, keine medizinisch validierte Datierung. Die Modellseite weist Editorial-Lizenz aus, ist nicht herunterladbar, und wird nicht kopiert. Öffentliche Einbettung nutzt ausschließlich die offizielle Viewer-Funktion mit Attribution, keine Modelldatei oder kopierte Frames; Lizenzbedingungen für heruntergeladene Assets gelten getrennt. Keine Umgehung von Einschränkungen. Kein bezahltes Abo; Branding unverändert. 
- Personalisierung per URL-Fragment (`#to=EMPFAENGER&from=ABSENDER&due=JJJJ-MM-TT`, URL-kodierte Werte). Das Fragment wird nicht beim normalen HTTP-Aufruf an GitHub gesendet; die Anzeige wird lokal erzeugt. Wer den vollständigen Link erhält, kann die Angaben sehen. Namen, Widmung und tatsächlichen Termin niemals in Repository-Dateien oder Workflow-Logs aufnehmen.

- Vergleichsobjekte: gemeinsame relative Skala (50 cm Referenzhöhe), proportional zum aktuellen Längenrichtwert; deutlich größeres, vollbreites 3D-Feld.

- Aufrufstatistik über GoatCounter: fest kodierter neutraler Pfad `/kleines-wunder` (normalisiert wie im GoatCounter-Dashboard), ausschließlich auf der veröffentlichten Website aktiv. Fünf kurze aufeinanderfolgende Klicks auf die Widmung öffnen den Gesamtzähler; das ist kein Zugriffsschutz. Kein externes JavaScript, keine Übermittlung des Geschenk-Fragments, des Namens oder des Termins. Der Dienst verarbeitet die IP-Adresse für die ungefähre Länder-/Regionsstatistik; keine Tracking-Cookies. Der Zähler ist ab Aktivierung verfügbar und kann verzögert sein.
