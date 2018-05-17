# Einstellungen
Im Administrationsbereich kann man unter **Erweiterungen -> Privacy protection -> Einstellungen** die Einstellungen der Erweiterung verändern.

## Datenschutz-Einstellungen
[[/images/settings/settings.png|Datenschutz-Einstellungen]]
* **URL zu Deiner Datenschutzerklärung**<br>Hier kann eine beliebige URL zur Datenschutzerklärung angegeben werden, alle Links zur phpBB Datenschutzerklärung werden durch den hier angegebenen Link ersetzt. Falls das Feld leer ist wird die phpBB Datenschutzerklärung angezeigt.
* **URL für die Ablehnung**<br>Hier kann eine beliebige URL angegeben werden die aufgerufen wird wenn ein Benutzer die Datenschutzerklärung ablehnt. Wenn das Feld leer ist wird kein Button zum ablehnen angezeigt. Die Variable `{SID}` wird durch die Session-ID des Benutzers ersetzt, so kannst du den Benutzer mit `https://example.com/ucp.php?mode=logout&sid={SID}` abmelden.
* **Link in Footer**<br>Soll ein Link zur Datenschutzerklärung auf jeder Seite im Footer angezeigt werden?
* **In Gruppe verschieben**<br>Hier kann eine Gruppe ausgewählt werden in die alle Benutzer verschoben werden die der Datenschutzerklärung nicht zugestimmt haben. Benutzer werden nach dem aktualisieren der Datenschutzerklärung bei ihrem nächsten Besuch in die ausgewählte Gruppe verschoben. So hat man die Möglichkeit mit dem Recht "nie" für eine Gruppe bestimmte Funktionen zu verbieten bis der Benutzer der Datenschutzerklärung zugestimmt hat.<br>Wenn man die Checkbox "Aus alter Gruppe verschieben" aktiviert werden falls man die Gruppe geändert hat alle Mitglieder aus der bisher ausgewählten Gruppe in die neu ausgewählte Gruppe verschoben.
* **Datenschutzerklärung beim registrieren**<br>Wenn aktiviert muss man beim registrieren die Datenschutzerklärung akzeptieren um sich registrieren zu können.
* **Massenmail beim registrieren**<br>Wenn aktiviert kann man beim registrieren dem Empfang von Massenmails zustimmen.






## IP Adressen
[[/images/settings/ip.png|IP Adressen]]

## Daten Download
[[/images/settings/download.png|Daten Download]]
