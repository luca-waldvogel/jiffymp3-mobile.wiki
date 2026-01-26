# Kompetenznachweis 335 - Mobile App

Mobile-App mit erarbeiteten Kompetenzen aus dem Modul 335.

Ich habe mich für einen YouTube zu MP3 Converter entschieden, da ich ein Teil des Backends bereits aufgesetzt habe und nun eine App damit bauen will.

# TODO:
Es gab Schwierigkeiten mit dem Download von YouTube Videos über yt-dlp auf externen Geräten. Da auf den Geräten keine verfügbaren Cookies vorhanden sind, funktioniert der Download aktuell nicht. Mit einem vom Browser heruntergeladenen Cookie-File ebenfalls nicht. Da die Zeit nicht ausreicht, um das Problem genauer anzugehen, habe ich zum Zweck vom Abschluss des Schulprojektes die API so angepasst, dass sie nur den Video-Titel zurückgibt. Im Frontend wird dann eine Mock-MP3 Datei mit dem Video-Titel in Firebase Storage gespeichert um die persistente Speicherung einzubinden.

Es gibt somit offene TODOs die ich nach der Abgabe angehen will, die Konvertierung fixen, so dass eine Konvertierung auf allen Geräten möglich ist und diese Datei anschliessend in Firebase Storage speichern.