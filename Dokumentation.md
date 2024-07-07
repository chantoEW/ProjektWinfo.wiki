# Kundenverwaltung / CRM  

In diesem Repository dokumentieren wir unsere technischen Tätigkeiten im Projekt "Erstellung einer Kundenverwaltung und eines CRM-Systems für die Autovermietung (Fall A)".  
Das Projekt beinhaltet 4 Geschäftsanwendungsfälle ([Lastenheft](https://moodle.w-hs.de/pluginfile.php/485234/mod_resource/content/3/20240411_Lastenheft_DVProjektWinfo_SS2024_Autovermietung.pdf)):  
- A1: Kunde aufnehmen
- A2: Kundendaten aktualisieren/löschen
- A3: Kundendaten auswerten
- A4: Marketingaktionen durchführen

## Zieldefinition

"Unser Team von 4 Personen wird bis zum 08.07.2024 ein CRM-System und ein Kundenportal für eine Autovermietung entwickeln und implementieren. Die Systeme basieren auf den Anforderungen und Spezifikationen des Lastenhefts. Der Erfolg wird durch die Abnahme des Kunden und die Erfüllung der im Lastenheft definierten Kriterien gemessen."

- Spezifisch: Wir werden ein CRM-System und ein Kundenportal für eine Autovermietung basierend auf den Anforderungen im Lastenheft entwickeln.  
- Messbar: Die Fertigstellung des CRM-Systems und des Kundenportals erfolgt anhand der Abnahme durch den Kunden gemäß den im Lastenheft definierten Anforderungen und Spezifikationen. Zudem werden regelmäßige Zwischenziele und Meilensteine festgelegt, um den Fortschritt zu überwachen.  
- Attraktiv: Die Entwicklung des CRM-Systems und des Kundenportals wird die Kundenbindung verbessern und die Effizienz der internen Prozesse der Autovermietung steigern. Dadurch wird die Kundenzufriedenheit erhöht und die Verwaltung erleichtert.  
- Realistisch: Mit einem Team von 4 qualifizierten Personen und einer klaren Aufteilung der Aufgaben sowie einer realistischen Zeitplanung ist die Entwicklung des CRM-Systems und des Kundenportals im vorgegebenen Zeitrahmen machbar.  
- Terminiert: Das Projekt wird bis zum 08.07.2024 abgeschlossen sein.

## Ansprechpartner  
| Name | System |
| ---- | ------ |
| Maximilian Wehning | CRM Frontend |
| Fabian Schlaghecken | CRM Backend |
| Chantal Ewig | Kundenportal |
| Joel Kerff | DB-System | 

## Technische Dokumentation

### Systemaufbau 

![Systemübersicht](https://github.com/chantoEW/ProjektWinfo/assets/114980414/a7ba2f55-d390-4713-a09b-db67c439c055)

**Detailiertes Komponentendiagramm:**[Komponentendiagramm](https://github.com/chantoEW/ProjektWinfo/blob/main/Komponentendiagramm.drawio)   

### Verwendete Software

**Benötigte Software**  
- XAMPP  
- IDE  
- Browser  
- Composer für PHPMailer
- grafana

### System-Einrichtungsleitfaden (Checkliste)

- [ ] IDE oder Quelltexteditor (z.B. Intellij oder VS Code) downloaden  
- [ ] Github Repository in IDE clonen (Zugriff auf Github-Repo wird benötigt)   
- [ ] [XAMPP Downloaden](https://www.apachefriends.org/de/download.html)  
- [ ] XAMPP öffnen -> MySQL Admin: Importieren der Datenbank mit [DB-Datei](https://w-hs.sciebo.de/f/316459423)    
- [ ] XAMPP Apache und MySQL starten  
  
*Starten des Kundensystems*  
- [ ] Datei "login.html" starten  
  - [ ] Registrieren über "Registrieren"-Button  
  - [ ] Login über Anmeldedaten und "Login"-Button  
  
*Starten des CRM-Systems*  
- [ ] Datei "index.html" starten
- [ ] Anmelden mit User: JoelKerff Passwort: test1234 für Marketing-Bereich
- [ ] Anmelden mit User: MaxWehning Passwort: test1234 für Verwaltungs-Bereich


### Einrichtung Composer für PHPMailer
Um von der eingerichteten Mailadresse autovermietung.jomaface@outlook.de E-Mails mit einem php-Skript versenden zu können, muss der PHPMailer für XAMPP wie folgt installiert werden:
- Download und Installation von "Composer": https://getcomposer.org/download/
- Installation ins "php"-Verzeichnis von XAMPP
- per CMD-Befehl im Projekt-Verzeichnis "composer require phpmailer/phpmailer" ausführen
- der dadurch erstellte "vendor"-Order muss nun ausgeschnitten und in "C:/XAMPP/php" eingefügt werden
- anschließend kann der Mailversand durch die php-Skripte erfolgen

### Einrichtung grafana
Um die Auswertungen der aktuellen Daten aus der Datenbank für die Marketingabteilung darstellen zu können, wird grafana benötigt und muss wie folgt eingerichtet werden:
- grafana herunterladen und installieren: https://grafana.com/grafana/download?platform=windows (Version 11.0)
- grafana ist nach der Installation über localhost:3000 erreichbar
- über die genannte URL mit Benutzer admin und Passwort admin anmelden und Kennwort neu vergeben
- in der Übersicht "Data Source" die Datenbankverbindung hinzufügen
- nun kann das erstellte Dashboard per .json-Datei importiert werden

## Prjektdokumentation

### Hilfsmittel
  
- ChatGPT  
- Gemini  
- Know-How 
   - aus der Praxis (aus der täglichen Arbeit im Ausbildungsbetrieb)  
   - aus der Theorie (Diagramme und Methoden des Projektmanagements bei Kruse & Herding)  

### Projektlearnings
**Aufgabenverwaltung/-organisation**  
- Die Projektarbeit mit zu vielen Tools ist nicht sinnvoll. Wir haben unsere Aufgaben zu Beginn des Projektes im Trello Board verwaltet. Da das Team überwiegend im Github unterwegs ist und zu viele Plattformen viel Pflegeaufwand mit sich bringen, haben wir uns dazu entschieden die Aufgaben in den Issues zu pflegen.

### Risikoanalyse

**Technische Risiken**  
- Unvollständige Anforderungsanalyse (A1 - A4)  
Risiko: Missverständnisse oder Lücken in den Anforderungen könnten zu einer unvollständigen oder fehlerhaften Implementierung führen.  
Maßnahmen: Regelmäßige Abstimmungen mit den Stakeholdern, kontinuierliche Überprüfung und Validierung der Anforderungen, detaillierte Dokumentation im Lastenheft.  
- Integration von Altsystemen (A1 - A4)  
Risiko: Schwierigkeiten bei der Integration bestehender Systeme und Datenbanken könnten Verzögerungen verursachen.  
Maßnahmen: Vorab-Kompatibilitätstests, Implementierung von Schnittstellen, Nutzung standardisierter Protokolle.
- Technologische Unsicherheiten (A1 - A4)  
Risiko: Neue oder unerprobte Technologien könnten zu unerwarteten Problemen führen.  
Maßnahmen: Verwendung bewährter Technologien, Durchführung von Prototyping und Machbarkeitsstudien.  

**Sicherheitsrisiken**  
- Datenschutzverletzungen (A1 - A4)  
Risiko: Unsachgemäße Handhabung personenbezogener Daten könnte zu Datenschutzverletzungen und rechtlichen Konsequenzen führen.  
Maßnahmen: Implementierung strenger Sicherheits- und Datenschutzrichtlinien, Schulung der Mitarbeiter, regelmäßige Audits und Penetrationstests.
- Unberechtigter Datenzugriff (A2)  
Risiko: Unautorisierte Benutzer könnten auf sensible Kundendaten zugreifen.  
Maßnahmen: Einsatz von Rollen- und Rechtemanagement, Zwei-Faktor-Authentifizierung, Verschlüsselung sensibler Daten.  

**Projektmanagementrisiken**  
- Zeitplanüberschreitungen (A1 - A4)  
Risiko: Verzögerungen bei der Fertigstellung einzelner Projektphasen könnten den gesamten Projektzeitplan gefährden.  
Maßnahmen: Erstellung eines detaillierten Projektplans, regelmäßiges Monitoring des Projektfortschritts, Pufferzeiten einplanen.
- Kostenüberschreitungen (A1 - A4)  
Risiko: Unerwartete Kostensteigerungen könnten das Budget überschreiten.  
Maßnahmen: Detaillierte Budgetplanung, kontinuierliches Kostencontrolling, Identifikation und Implementierung von Kostensenkungspotenzialen.  

**Operative Risiken**  
- Benutzerakzeptanz (A4)  
Risiko: Die Nutzer könnten das neue System nicht akzeptieren oder Schwierigkeiten bei der Bedienung haben.  
Maßnahmen: Benutzerfreundliche Gestaltung der Oberfläche, umfassende Schulungen, Einbindung der Nutzer in die Entwicklungsphase.
- Fehlende Skalierbarkeit (A1 - A4)  
Risiko: Das System könnte nicht ausreichend skalierbar sein, um zukünftigen Anforderungen gerecht zu werden.  
Maßnahmen: Planung und Implementierung einer skalierbaren Architektur, regelmäßige Performance-Tests.  

**Externe Risiken**  
- Änderungen gesetzlicher Rahmenbedingungen (A1 - A4)  
Risiko: Gesetzesänderungen könnten Anpassungen im System erfordern, die nicht geplant waren.  
Maßnahmen: Kontinuierliche Beobachtung der rechtlichen Rahmenbedingungen, flexible Systemarchitektur zur schnellen Implementierung notwendiger Änderungen.


