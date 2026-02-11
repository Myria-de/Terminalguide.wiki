Infos zur Distribution sind je nach Linux an unterschiedlichen Stellen zu finden. Eine zuverlässige Quelle unter jedem Linux sind Dateien /etc/*_ver* und /etc/*-rel*. Der Befehl
```
cat /etc/*_ver* /etc/*-rel*
```
sollte auf jedem System ähnliche Infos liefern wie diese kleinen Tools:
```
lsb_release -a
uname -a
```
Eine interessante Info liefert 
```
stat /
```
zur Anzeige der Ersterstellung („Geburt“ oder „Birth“) des Wurzelverzeichnisses. Dies ist nämlich das Installationsdatum des aktuellen Systems.

