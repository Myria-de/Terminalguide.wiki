**cat:** Zur Ausgabe von Text- und Konfigurationsdateien auf dem Terminal gibt es mit cat, less, more, head, tail eine Reihe von Alternativen. Für den interaktiven Einsatz bei kleineren Dateien genügt meistens cat: 
```
cat /etc/fstab
```
cat ist wichtig, wenn größere Textdateien durchsucht (grep, awk) oder sortiert (sort, column) werden sollen: 
```
cat .bash_history | sort -u
```
