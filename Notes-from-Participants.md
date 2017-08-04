### Steven

* Visualisierung gefunden für "Wie PBTs den Test-Scope erweitern können". 
* Sandwich-Style funktioniert gut
* Tests ohne Mocks und Stubs zwingen einen zum Sandwich-Style
* Man kann sehr klein-schrittig PBT machen
* Muss mir Haskell anschauen

### Robin

* PBT von puren Funktionen war die große Lernerkenntnis.
* Eher Haskell als Clojure vertiefen
* Typ-getriebene Entwicklung verschafft die Möglichkeit, fokussiert über die Domäne nachzudenken

### Dierk

* Example-Tests vs. PBTs 
  * Example Tests sind Repräsentanten der Äquivalenzklasse
  * Properties sind die Dimensionen der Äquivalenzklasse
  * _Nachtrag_: Man könnte mit einem Beispiel-test anfangen und dafür eine funktionale FITYMI Lösung mit konstanten Werten erstellen (-> API design). Dann verallgemeinert man das Beispiel zu einer Property. Das zwingt die Lösung zur Verallgemeinerung. => So löst man das TDD-Problem wie man von n Beispielen zu einer allgemeinen Lösung kommt.
* Der "Ablaufplan" als Abstraktion macht Effekt-behafteten code testbar ohne die Effekte auszuführen (keine Mocks nötig). Man kann auf Eigenschaften des Ablaufplans (Grösse, Struktur) testen.
* Kombination aus 3 Dingen:
  * So viel wie möglich Unit-Testen, kombiniert mit
  * Keine Mocks
  * Führt dazu, dass "dirty" Code nicht unit-getestet wird - sondern wenn dann mit Integration Tests.
  * Insgesamt: Wenn wir so viel wie möglich Unit-Testen wollen, dann muss so viel wie möglich pure (echt funktional) sein.
* PBT reicht nicht, um puren Code zu erzwingen.
* TDD hilft nicht dabei, zu erkennen wo wir fehlerhafte Zustände nicht repräsentierbar machen könnten.
* System mit dynamischen Typen ist länger lebensfähig, _obwohl_ es (in Teilen) nicht korrekt funktioniert. Im Umkehrschluss: Wenn System zwingend korrekt sein muss, möchte ich die stärkst mögliche Typisierung; zu dem Preis, dass es vielleicht nicht so lange lebt.
* Leider nicht angesprochen: Warum machen wir TDD? Es war bislang Voraussetzung für inkrementelle Entwicklung. Dieser Aspekte wird in FP zu weiten Teilen durch Funktionale Abstraktion, das Typsystem und Bedarfsauswertung erreicht.  

### Peter

* Clojure ist cool. Aufm Mac.
* Mehr Verständnis für PBT als Werkzeug.
* Nachdenklichkeit: _wieviel_ wird _wo_ getestet?
* Jqwik als neues Werkzeug. 
* Mixen von PBTs und Example-Tests ist eine echte Option.
* Dynamische Sprachen sind mehr erweiterbar. 
* Sandwich-Style war für mich neu.

### Walery

* Vortrag von John Huges anschauen: https://www.youtube.com/watch?v=zi0rHwfiX1Q
* Evil Pairing
* PBT: Das erste mal ein Gefühl dafür bekommen, wie es wirklich funktionieren könnte. Doch nicht so blöd.
* Wie könnte man Postleitzahlen so modellieren, dass sie immer korrekt sind? Fallen dann alle Tests dafür weg?
* Zwischenrepräsentationen machen Testen und Komposition von Funktionen leichter.
* Seiteneffekte kann man als Integrationstests testen. 
* Erfordert reverse (in Haskell) vollständige Materialisierung der Weak Head Normal Form (WHNF) einer Liste?
* Hohes Knowledge-Level
* Scoreboard muss auch ohne State möglich sein in Java
* Ist Debuggen mit dem Debugger wirklich böse?
* FP ist WIRKLICH eine andere Perspektive aufs Programmieren.
* Funktion gibt keinen Wert zurück, sonder IST der Wert.

### Matthias

* Einfacher Example-Test kann großen Teil der Domäne abdecken und macht dadurch Properties einfacher.
* Ablaufplan, Interpreter-Pattern: Leuchtet ein bei linearer Kombination. Bei komplexerer Logik baut man sich aber eine Workflow-Engine.
* Unendliche Streams erinnern an die Wellen-Funktion der Quantenmechanik.
* Problem des Logging? Kann laut Sandwich-Muster nur Außen erfolgen.
* Tolle Kombination von Clojure-Praktiker und Frege-Guru.
* Clojure-Vorzüge nur bedingt erkennbar.
* Was könnten die IDEs, wenn sie die Typisierung wirklich nutzen würden?

### Christoph

### Johannes

* Mehrere Möglichkeiten die Seiteneffekte zu beschreiben:
  * Ablaufplan: z.B. Liste von Ausgabestrings, oder Command-Pattern (Zeichnen, etc)
  * Verändertes Zustandsobjekt, jemand anders findet heraus, welche Seiteneffekte notwendig sind.
  * Free Monads see https://deque.blog/2017/07/06/hexagonal-architecture-a-less-declarative-free-monad/
  * Noch adere Abstraktionen möglich?
* Wie kann man lazy evaluation in nicht-lazy Sprachen (z.B. Java) "simulieren":
  * Streams: Leicht zu programmieren/verstehen, haben aber State
  * Reactive Streams: Vorteil, dass Observer keinen Zugriff auf dem Stream selbst haben. Observer ist fachlich, Erzeuger mach Konfiguration.
* Kombination aus Examples und Properties ist sinnvoller Mittelweg
* Was für mich offen bleibt: 
  - Wieviele Tests werden durch statische Typisierung wirklich unnötig?
  - REPL-based, Notebooks, Beweise, Dependent Types, andere Feedback-Mechanismen