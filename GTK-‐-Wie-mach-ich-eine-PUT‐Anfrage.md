## Body bei PUT-Methode im Backend nicht erkannt??

**Problem:** In PHP ist es aufgrund von Sicherheitsmaßnahmen nicht erlaubt, einen Body zu einem PUT-Request hinzuzufügen.

## Lösung 

Es wird ein Post Request erstellt, welcher als Body-Parameter den Eintrag "_method=PUT" hat.