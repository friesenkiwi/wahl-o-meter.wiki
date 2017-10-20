### Problem/Aufgabenstellung
Die Thesen der Wahl-O-Maten stehen jeweils einzeln für sich und sind nicht untereinander in Beziehung gesetzt, weder innerhalb eines Wahl-O-Mat (z.B. durch Einordnung in Themenkomplexe) noch zwischen den Wahl-O-Maten. Es gibt aber viele Themen und auch komplette Thesen, die über die verschiedenen Jahre, Wahlen, Parlamente und Länder in ähnlicher oder sogar komplett identischer Form/Formulierung immer wieder auftreten, z.B. die Frage nach dem Wahlrecht ab 16.
Bislang haben wir die Thesen manuell ganz grob in "Kategorien" einsortiert, die wir willkürlich gebildet haben. Diese sind aber unterschiedlich umfangreich bzw. abgegrenzt, umfassen also unterschiedlich weit gefasste Fragen.
Dieser Umstand sollte in Zukunft verbessert werden.

### Anforderungen
Es gibt verschiedene Anforderungen, die berücksichtigt werden sollten. Die einzelnen Punkte könnten Schrittweise angegangen werden, weil sie zunehmend komplexer bzw. Aufwands-Umfangreicher werden:
1.  **Hierarchie**
    Jede These sollte genau einer generalisierten These zugeordnet werden, es sollte eine Kategorien-Hierarchie gebildet werden, also eine Art Baum, in mehreren Ebenen, z.B. der Art
Politikfeld -> Thema -> These
    Als erste Ebene, also Politikfelder könnte man die Arbeitsbereiche des Bundestages nutzen:
    https://dipbt.bundestag.de/dip21.web/bt (so wie https://offenesparlament.de/)
    Als zweite Ebene dann wieder willkürliche Themen (evtl. auch nochmals unterteilen in Ober- und Unterthema?)
"These" wäre dann so eine aus den ganzen Variationen abgeleitete generelle These. Bei Thesen, die nur einmal vorkommen, wäre das genau diese eine, bei Thesen, die sehr häufig vorkommen, müssten wir die hearusdestillieren, dabei wird die automatisch etwas "genereller", also sowas wie "Das aktive Wahlrecht sollte auf 16 Jahre festgelegt werden" käme dann raus und würde halt die Thesen zu Kommunal, Landtags, Europa- und Bundestagswahlrecht beinhalten. Die kann man nämlich natürlich eigentlich nicht alle gleichsetzen/identisch betrachten.
2.    **Gewichtung**
    Die Einzelthesen  müssten dann zu der generalisierten These in Beziehung gesetzt werden, und zwar auf einer Skala -1 (genau entgegengesetzt) bis 1 (identisch), Zwischenwerte können entstehen, z.B. Generalisierte These "Ehe für Alle", Einzelthese: "Homosexuelle Paare sollen ein gemeinsames Adoptionsrecht erhalten." entspricht der generalisierten zu 0.8 (Achtung, wieder willkürlich festgelegt!)
Evtl. ist es für einige generalisierte Thesen (oder Kategorien?) sinnvoll, Skalen festzulegen, also Namen für das 1 und -1-Extrem, z.B. "Abitur": -1=G8, 1=G9
3. **Automatisierung**
Durch die Positionierung der Parteien zu den Thesen (und unserer schon erfolgten Vereinheitlichung der Parteien) sind automatisch auch die Thesen selbst zueinander in Beziehung gesetzt: Thesen sind ähnlich, wenn die gleichen Parteien für oder gegen sie stimmen.
Hier ist das Prinzip des Hierarchical Clustering beschrieben und auf den WOM2017 angewendet: http://www.dkriesel.com/blog/2017/0904_wahl-o-mat-auswertung_teil_2_thesen-_und_parteienverwandtschaften#gruppierung_der_thesen
Dieses Prinzip könnte man entweder als zusätzliche Dimension nutzen, oder zumindest als Grundlage für die manuelle Kategorisierung
4. **Schlagwörter mit Mehrfach-Zuordnung**
Zusätzlich sollten den Thesen jeweils noch Schlagwörter/Tags zugeordnet werden können, z.B. "Schule", "Bildung", "Unterricht", "Abitur". Von diesen können dann jeweils mehrere pro These vergeben werden, evtl. können sie auch an generalisierte Thesen oder Themen/Kategorien vergeben werden und werden dann "vererbt".
Die Schlagwörter können helfen Thesen, die mehrere Felder berühren, aber ja nur in ein Feld fest eingeordnet/kategorisiert werden können, besser zu fassen.
5. **Semantik**
Bislang ist diese Einordnung lediglich textuell, was fehlt, ist eine Erfassung des Sinn-Inhalts. Dies könnte möglicherweise durch die Nutzung bzw. Verknüpfung einer Ontologie z.B. über Wikidata geschehen: https://www.wikidata.org/wiki/Q1007356 , etwa per https://de.wikipedia.org/wiki/JSON-LD
6. **Verknüpfung mit Informations-Artikeln**
Zu jeder generalisierten These könnte ein Informations-Artikel verlinkt werden, z.B. in der Wikipedia oder auf der Website der bpb (bei neueren Wahl-O-Maten gibt es das schon am Ende bei den Überprüfungen der Parteipositionen, kleines i)
7. **Pro/Contra-Argumente**
Es könnte spannend sein, die dafür- und dagegensprechenden Argumente aus den Parteipositionen herauszudestillieren, das ist aber sehr viel manuelle Arbeit!
8. **Verknüpfung** mit Parteiprogrammen, Wahlprogrammen, Koalitionsverträgen, Parlamentsprotokollen, Abstimmungsergebnissen, Politiker-Aussagen
Es gibt schon einige andere Projekte, mit denen man sich da verbinden könnte, z.B. deinwal.de, abgeordnetenwatch.de, offenesparlament.de, https://manifestoproject.wzb.eu/


### Technik/Werkzeuge
Bislang ist das Vorgehen so:

Vorbereitung:
1. CSV-Dump (erzeugt eindeutige globale IDs)
2. Manuelle Kategorisierung in LibreOffice
3. Export der reinen Kategorisierung nach globaler ID (also zwei Spalten: ID, Kategorisierung) als CSV
4. Konvertierung CSV->JSON

Während der Laufzeit:
1. Laden der theses_categories.json 
2. Vereinigung mit den Wahl-O-Mat-Daten (Meta, Thesen, Parteien, Positionen, Begründungen)

Um hierarchische Kategorien, Gewichtung und mehrfache Schlagwörter zu unterstützen, müsste man wahrscheinlich zusätzliche Datenstrukturen erzeugen, möglicherweise doch eine echte Datenbank nutzen und ein Werkzeug zum Kategorisieren/Verschlagworten entwicklen.
http://jeremydorn.com/json-editor/