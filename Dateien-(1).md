**cat:** Zur Ausgabe von Text- und Konfigurationsdateien auf dem Terminal gibt es mit cat, less, more, head, tail eine Reihe von Alternativen. Für den interaktiven Einsatz bei kleineren Dateien genügt meistens cat: 
```
cat /etc/fstab
```
cat ist wichtig, wenn größere Textdateien durchsucht (grep, awk) oder sortiert (sort, column) werden sollen: 
```
cat .bash_history | sort -u
```
**chattr:** Der eng spezialisierte Befehl setzt mit Schalter „-i“ das „Immutable“-Bit: 
```
chattr +i config.php
```
Dann darf auch root die betreffende Datei (oder einen Ordner inklusive aller enthaltenen Dateien) nicht mehr verändern oder löschen. Nützlich ist dieses Attribut als Schutz vor eigenen Fehlern und vor Systemprozessen, die mit root-Recht laufen. Bei Bedarf kann man mit sudo oder als root
```
chattr -i config.php
```
die Datei wieder zugänglich machen.

**chmod & chown:** „Change Mode“ und „Change Owner“ sind unverzichtbar zur Rechteänderung und Besitzübernahme von Dateien auf Linux-Dateisystemen. chown erledigt mit Schalter „-R“ rekursiv den Dateibesitz („Benutzer:Gruppe“) aller Dateiobjekte eines kompletten Ordners:
```
chown -R sepp:sepp /srv/bigboss 
```
Den Dateibesitz vorausgesetzt, kann dann chmod die Rechte mit „-R“ rekursiv setzen:
```
chmod -R 777 ~/Dokumente
```
Das Oktalrecht „7“ erlaubt alles für alle (Stelle 1: Benutzerkonto, Stelle 2: Gruppe, Stelle 3: alle anderen). Da rekursives chown nicht zwischen Dateien und Ordnern unterscheidet, kann das zu Problemen führen. Dies kann die Zuhilfenahme von –› find (1) erfordern.

**cp:** „Copy“ kopiert nicht nur einzelne Dateien, sondern aktualisiert („-u“) auch rekursiv („-r“) ganze Verzeichnisse.
```
cp mein.pdf ~/Schreibtisch
cp -ru /mnt/transfer/* ~/transfer/
```
**file **ermittelt mit Header-Analyse den Dateityp und die genauen inhaltlichen Dateieigenschaften einer Datei
```
file bild.png
```
und lässt sich dabei nicht von falschen Extensionen täuschen. Um ganze Ordner zu prüfen, ist eine temporäre Datei erforderlich, die file mit Schalter „-f“ einliest: 
```
ls -A > liste.tmp && file -f liste.tmp
```
find ist Herr über alle Dateiattribute (Name, Alter, Größe, Rechte) und sucht, filtert, löscht, bearbeitet Dateien rekursiv. Die Basissyntax ist „find [Pfad] [Optionen]“ – etwa: 
```
find /media/ *.mkv
```
Wichtige Schalter sind -iname, -type, -delete, -exec. Folgender Befehl listet alle Dateien im Home-Verzeichnis, die jünger sind als drei Tage:
```
find $HOME -mtime -3 
```
Das nächste Beispiel zeigt alle JPG-Bilder, die höchstens fünf, mindestens vier Jahre alt sind,
```
find $HOME -mtime -1800 -mtime +1400 -iname *.jpg
```
und folgendes Kommando
```
find . -size +800M -size -2G
```
liefert alle Dateien mit einer Größe zwischen 800 MB und 2 GB. Bei typischen Rechteänderungen, die zwischen Dateien („-type f“) und Ordnern („-type d“) unterscheiden sollen, hilft find ebenfalls aus. 
```
find . -type f -exec chmod 664 {} \;
find . -type d -exec chmod 775 {} \;
```
**head / tail:** Diese Pager beschränken die Ausgabe auf die ersten oder die letzten zehn Zeilen der angegebenen Datei. Auf Wunsch kann auch mit 
```
tail -n 20 /var/log/syslog
```
eine andere Zeilenmenge angefordert werden (hier 20).

**less / more:** Diese sehr ähnlichen Pager eignen sich für größere Textdateien zum seitenweisen und zeilenweisen Blättern, was aber auch ein Terminaleditor wie nano übernehmen kann.

**ln** erstellt Softlinks (Schalter „-s“) für Dateien und Ordner sowie Hardlinks für Dateien.
```
ln -s /media/sepp/ISOs/ ~/Schreibtisch/ISOs
```
**locate:** Das Standardwerkzeug bietet turboschnelle Dateinamenssuche. Das Paket „plocate“ enthält neben dem Suchkommando locate das Indexierungstool updatedb, das in regelmäßigen Abständen gestartet werden muss – vorzugsweise mit sudo crontab -e in der Crontab (hier um 10 und 16 Uhr):
```
0   10,16   *   *   *   /usr/bin/updatedb
```
Suchkommandos wie 
```
locate -A -i steuer 2024
```
liefern sofort alle passenden Dateien mit Pfadangabe.

**ls:** Der Datei-Lister liefert und filtert Dateien und Verzeichnisse nach vielen Kriterien und beherrscht auch rekursive Listen:
```
ls *.odt 
ls -R /media/Archiv/
```
Da locate und find für rekursive Suche schneller und einfacher sind, ist ls vorzugsweise der Lister im aktuellen Verzeichnis.

**lsof:** „List open files“ offenbart ohne weitere Schalter alle aktuell geöffneten Dateien oder jene eines bestimmten Pfads:
```
lsof /media/
```
Wer ein laufendes Programm überprüfen will, kann die Ausgabe auf diesen einen Prozess einschränken: 
```
lsof -c nginx
```
Praktische Anlässe für lsof sind in der Regel Zugriffsprobleme oder Shutdown-Bremsen.

**md5sum** errechnet eine MD5-Prüfsumme für eine Datei (für eigene Uploads) oder verifiziert die Prüfsumme eines Downloads. Damit kann man etwa sicherstellen, dass ein Installations-ISO fehlerfrei vorliegt:
```
md5sum xyz.iso
```
Die ermittelte Hex-Folge mit 32 Zeichen muss dann jener entsprechen, die der Anbieter auf der Downloadseite angibt. 

**mimetype** ist einfacher als –› file, aber auch unpräziser
```
mimetype datei.txt
```
und lässt sich durchaus von falschen Extensionen täuschen. Nur mit Schalter „-a“
```
mimetype -a datei.txt
```
wird gegebenenfalls auch der tatsächliche Mimetype angezeigt. Andererseits kann mimetype mit mimetype -a * mühelos ganze Verzeichnisse analysieren.

**mv:** „Move“ benennt Dateien im gleichen Ordner um oder verschiebt sie in einen anderen Ordner:
```
mv datei.txt datei.old
mv /mnt/transfer/text.txt ~/.text.txt
```

**rm:** „Remove“ löscht einzelne Dateien
```
rm test.txt
```
und ganze Dateimuster innerhalb eines Ordners: 
```
rm /home/sepp/*.jpg 
```
Für rekursives Löschen ganzer Verzeichnisse ist der Schalter „-r“ zuständig:
```
rm -r /home/sepp/Bilder
```

**shred / wipe:** shred überschreibt Dateien oder Device-Files (z. B. Partitionen) und löscht sie danach, sofern gewünscht. Im Gegensatz zu logisch gelöschten Dateien (etwa mit rm) können diese auch mit forensischen Mitteln nicht wiederhergestellt werden. 
```
shred –uz datei.odt
```
„-z“ überschreibt mit Nullen, „-u“ sorgt für nachträgliches logisches Löschen.

**wipe** arbeitet ähnlich, bietet aber mehr Einstellungsmöglichkeiten und kann auch Ordner löschen. Die wichtigsten Schalter sind 
```
wipe -f datei.jpg 
```
zum Shreddern einer Datei und 
```
wipe -r Ordner/ 
```
zum rekursiven Löschen eines kompletten Ordners. 

**split** kann große Dateien, auch Binärdateien, in beliebig viele kleinere Dateien zerlegen (xa*, xb* etc.), etwa für den Mailversand:
```
split -b 100M film.mkv
```
Schalter „-b“ akzeptiert dabei Angaben mit „K“ (Kilobyte), „M“ (Megabyte) und „G“ (Gigabyte).
Die Teile können später mit
```
cat xa* > film.mkv
```
wieder zusammengeführt werden. Die richtige Reihenfolge hält cat automatisch ein, indem es alphabetisch sortiert. 

**stat** ermittelt exakt alle Dateisystemeigenschaften, also Größe, Rechte, Besitzer und alle Zeitstempel von Dateien oder Ordnern. Da auch das Erstelldatum („Geburt“ oder „Birth“) genannt wird, eignet sich etwa
```
stat /
```
auch dazu, das Installationsdatum eines Linux-Systems abzufragen.

**touch** dient oft nur dazu, mit
```
touch neu.txt
```
eine leere neue Datei zu erstellen. Der Befehl 
```
touch -m datei.txt
```
aktualisiert das Änderungsdatum einer Datei auf die aktuelle Zeit.

**xdg-mime:** Anders als –› file oder –› mimetype dient xdg-mime nicht nur der Info über Dateien (xdg-mime query filetype), sondern kann auch Programme zuweisen. 
```
xdg-mime default vlc.desktop application/ogg
```
Dies entspricht der Aktion im Dateimanager, eine Software „Als Vorgabe“ festzulegen. 
