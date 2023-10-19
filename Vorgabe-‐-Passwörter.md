## Wie müssen sich Passwörter gestalten?
### RegEx

```regEx
^(?=.*[a-zäöüß])(?=.*[A-ZÄÖÜ])(?=.*\d)(?=.*[$&§+,:;=?@#|'<>.^*()%!_-])[A-Za-zäöüßÄÖÜ\d$&§+,:;=?@#|'<>.^*()%!_-]{8,120}$
```
Der RegEx ergibt folgende Pflichtangaben:

- einen kleinen Buchstaben,
- einen Großbuchstaben,
- eine Zahl,
- ein ausgewähltes Sonderzeichen,
- eine Mindestlänge von 8 Zeichen und
- eine Maximallänge von 120 Zeichen.

### RegEx Breakdown

(positive lookahead wird für die oben genannten Mindestanforderungen benutzt)
- ^ Bedeutet Zeilenanfang
- (?=.*[a-zäöüß]) "positive lookahead" für kleine Buchstaben
- (?=.*[A-ZÄÖÜ]) "positive lookahead" für Großbuchstaben
- (?=.*\d) "positive lookahead" für Zahlen
- (?=.*[$&§+,:;=?@#|'<>.^*()%!_-]) "positive lookahead" für ausgewählte Sonderzeichen
- [A-Za-zäöüßÄÖÜ\d$&§+,:;=?@#|'<>.^*()%!_-] Sammlung an erlaubten Zeichen
- {8,120} Erlaubte Länge, linker Wert = Minimum, rechter Wert = Maximum
- $ Bedeutet Zeichenkettenende