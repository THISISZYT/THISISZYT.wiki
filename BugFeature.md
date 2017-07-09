# Bug1

## Autor
Yanting Zhang
## Modul
dcdisplay
## Beschreibung des Fehlers

Command lcd.blink() war inopportune und machte den Schirm durcheinander.

## Wie ist der Fehler zu reproduzieren

commit 4e614fdfdc5c9bbb9caadd0d2fd82f732b1d226b

Befehl "delay (2000) " hinter "lcd.blink()" zu addieren.

# Bug2

## Autor
Yanting Zhang
## Modul
Zusammenfassung
## Beschreibung des Fehlers
Die Zusammenfassung von Teilprogramm funktioniert aber nicht richtig. Das Signal von den Tasten wird nicht gesammelt.
## Wie ist der Fehler zu reproduzieren
Befehl "prebuttonState= buttonState" muss innerhalb die "while" Zeitschleifen stellen.




