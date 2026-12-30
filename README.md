# word2vec Gender Axis

Interaktives Tool: Wörter auf einer Achse zwischen he und she. Die Position ist die Kosinus-Ähnlichkeit zur Richtung she − he (nach Bolukbasi et al., 2016).

**Live:** https://olivaluno.github.io/word2vec-gender-axis/

Modelle: word2vec (Google News), GloVe, fastText, ConceptNet Numberbatch, hard-debiased word2vec, HistWords (Jahrzehnte 1900–1990), CLIP-Textencoder und fastText Deutsch.

Das Tool lädt die Datendateien (vocab.js, v-*.js) im selben Ordner. Ohne Internetzugang funktioniert es komplett lokal, sobald alle Dateien im Ordner liegen. Zum lokalen Öffnen am besten einen kleinen Server im Ordner starten (`python3 -m http.server`) und http://localhost:8000 aufrufen.
