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
* **IP Adressen anonymisieren**<br>Hier kannst du auswählen wie IP Adressen anonymisiert werden sollen. Die Einstellung greift sofort und betrifft alle IP Adressen die ab dem ändern der Einstellung erhoben werden. Es gibt verschiedene Möglichkeiten die IP Adresse zu anonymisieren:
    - **Nicht anonymisieren**<br>IP Adressen werden nicht anonymisiert
    - **Auf 127.0.0.1 setzen**<br>Alle IP Adressen werden auf _127.0.0.1_ gesetzt. Dabei verwenden alle Besucher die selbe IP Adresse was bei manchen Extensions zu Problemen führen kann.
    - **Hash verwenden**<br>Es wird ein Hash aus verschiedenen Browserdaten erstellt und statt der IP Adresse verwendet. So kann man jeden Besucher eindeutig identifizieren aber speichert keine IP Adressen der Besucher.
    - **<del>Letzten teil anonymisieren</del>**<br>Der letzte Teil der IP Adresse wird auf XXX umgewandelt so, dass die komplette IP-Adresse nicht gespeichert wird.
* **Automatisch anonymisieren**<br>Hier kann eine Zeit eingestellt werden nach der IP Adressen automatisch anonymisiert werden. Wähle "Deaktivieren" aus um IP Adressen nicht automatisch zu anonymisieren.
* **IP Adressen anonymisieren**<br>Über den Button kannst du alle bereits gespeicherten IP Adressen anonymisieren. Dabei wird die Einstellung von **Automatisch anonymisieren** beachtet. Um alle bisher gespeicherten IP Adressen zu anonymisieren wähle (0 Tage) aus.

Um IP Adressen nach einer bestimmten Zeit zu anonymisieren stelle **IP Adressen anonymisieren** auf **Nicht anonymisieren** um grundsätzlich IP Adressen nicht zu anonymisieren. Wähle bei **Automatisch anonymisieren** einen Zeitraum aus nach dem die IP Adressen dann anonymisiert werden sollen.

## Daten Download
[[/images/settings/download.png|Daten Download]]
* **Beiträge**<br>Wähle aus ob Benutzer Beiträge komplett inklusive des Textes oder nur die Meta-Daten wie Titel, Erstell-Datum, ... runterladen können.
* **Nur lesbare Beiträge**<br>Wähle aus ob Benutzer nur Beiträge runter laden können die sie auch im forum lesen dürfen oder ob auch Beiträge enthalten sein sollen die sich in Foren befinden in denen der Benutzer kein Leserecht hat.
* **Ungeprüfte Beiträge**<br>Wähle aus ob Ungeprüfte Beiträge im Download enthalten sein sollen oder nicht.
* **Gelöschte Beiträge**<br>Wähle aus ob als gelöscht markierte Beiträge im Download enthalten sein sollen oder nicht.

Wer Daten im Profil runter laden darf, kann über das Rechtesystem eingestellt werden.
