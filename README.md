# mmmusik

Eine Web-App zum Klavierlernen: Songs laden, die Noten fallen als farbige Balken auf eine Klaviatur zu, und du spielst sie auf deinem MIDI-Keyboard mit.

**Direkt im Browser öffnen:** `index.html` (eine einzige Datei, keine Installation; für die Notenansicht wird VexFlow vom CDN geladen). Für die Verbindung zum Keyboard Chrome, Edge oder Opera verwenden.

## Funktionen

- **Notenregen**: farbige Balken über einer Klaviatur, Farben als Regenbogen pro Oktave (C rot bis H violett, Halbtöne dunkler) oder nach Hand.
- **Regen / Straße**: ein Knopf für beides. Fährst du darüber, öffnet sich ein Schieberegler: ganz oben fallen die Noten als Regen von oben, je weiter du ihn nach unten ziehst, desto flacher kommen sie wie auf einer Straße aus der Tiefe auf dich zu. Der Knopf heißt dann „Straße“, ganz oben „Regen“. Der Knopf „Tasten“ darunter wählt, ob die Klaviatur die Perspektive fortsetzt oder senkrecht bleibt.
- **Linien**: Klaviersystem mit kräftig-dunklen farbigen Notenköpfen und Längen-Schweifen. Eine kommende Note kündigt sich wie eine brennende Lunte an: ab Höhe der schwarzen Tasten wandert ihre Farbe die Taste hinauf und wird dabei kräftiger; den Vorlauf stellt in den Notenansichten derselbe Mini-Knopf ein, der im Notenregen die Ziellinie regelt.
- **Leuchtstreifen**: Ist die Note fällig, kommt die Farbe oben an und bleibt als kräftiger Streifen mit Leuchten nach oben stehen, solange die Taste gehalten werden soll; triffst du sie richtig, blitzt das Leuchten auf.
- **Blatt**: derselbe Notensatz wie auf einem Notenblatt, Zeile für Zeile über die ganze Breite; die Zeilen wandern beim Spielen langsam nach oben, sodass die nächste Zeile schon zu sehen ist.
- **Gleichmäßige Marke in Noten und Blatt**: Die Noten stehen dort, wo ihre Zeit ist (jedes Viertel gleich breit), daher läuft die Marke ohne Haken mit immer gleichem Tempo, auch über Taktstriche.
- **Noten**: echter Notensatz (VexFlow) mit Notenwerten, Balken, Pausen, Vorzeichen und farbigen Notenköpfen; Swing-Achtel werden wie in Jazz-Noten gerade notiert.
- **MIDI-Keyboard** per Web MIDI, mit Geräte- und Kanalwahl, Transponierung und Haltepedal. „Keyboard suchen“ hört auf allen Geräten und Kanälen und stellt das Keyboard ein, auf dem du die erste Taste drückst. Verweigert der Browser den Zugriff, steht direkt dort, wie man ihn erlaubt, mit einem Knopf, um die App als ZIP herunterzuladen. Ziellinie und Vorlauf sitzen als kleiner Knopf in der unteren Leiste. Ohne Keyboard gehen die Bildschirmtasten und die Computertastatur (`A W S E D F T G Z H U J K`, `Y`/`X` für die Oktave).
- **Drei Modi**
  - *Zuhören*: die App spielt alles vor.
  - *Frei*: das Lied wird beiseitegelegt, es sind keine Noten mehr zu sehen, auch nicht im Hintergrund; ein anderer Modus holt es zurück.
  - *Üben* (Auswahl): *Üben* hält den Song an, bis alle Töne des Moments gedrückt sind; die nächsten Tasten leuchten. *50 %*, *75 %*, *90 %* und *100 %* lassen den Song im gewählten Tempo laufen (ein anderswo eingestelltes Tempo erscheint als eigene Stufe). Fehler werden beim Üben nicht eingeblendet; die Treffer-Anzeige gibt es nur, wenn „Treffer beim Üben anzeigen“ eingeschaltet ist.
  - Am Ende zeigt eine Analyse die Takte, in denen es gehakt hat (verpasst, daneben, wie lange das Lied gewartet hat, zu früh oder zu spät), welche Hand mehr Fehler hatte und ob die nächste Tempostufe passt. *Schwierige Stellen üben* wiederholt genau diese Takte, bis jede zweimal fehlerfrei klappt; ohne vorherigen Durchlauf nimmt es die dichtesten Takte.
  - *Highscore*: Echtzeit mit Punkten, Genauigkeit (Perfekt / Gut / Okay), Kombo-Faktor bis ×4, Note S bis D und Bestenliste pro Song (im Browser gespeichert).
- **Hände**: zwei Hand-Symbole (von oben gesehen). Voll heißt: du spielst diese Hand, Umriss heißt: die App spielt sie. Klick schaltet um.
- **Vollbild**: Knopf oben rechts.
- **Kopfleiste**: Tempo als Schieberegler (25–110 %) mit − und + an den Enden und drei Drehregler für die Lautstärke: *Vorlage* (wie es klingen soll), *Du* (dein Spiel) und *Begleitung*. Sie zeigen den Wert in Prozent und werden beim Darüberfahren zum senkrechten Schieberegler.
- **Übersichtsleiste** oben über den Noten, schmal und halb durchsichtig; beim Darüberfahren wird sie groß: das ganze Lied als kleine Notenrolle, der gerade sichtbare Ausschnitt ist hervorgehoben. Ausschnitt ziehen verschiebt die Stelle; ein Klick springt dorthin und zeigt die Noten, bis du weiterspielst.
- **Zoom auf Tastaturbereiche**: Ausschnitt verschieben und vergrößern (Buttons, Mausrad, Shift+Mausrad, Zwei-Finger-Geste), „Auto“ passt den Ausschnitt an den Song an. War zu stark gezoomt, wächst der Bereich beim Start automatisch auf den Umfang des Liedes.
- **Goldenes Band** am oberen Rand der Tasten: seitlich ziehen verschiebt den Oktavbereich, nach oben ziehen vergrößert die Tasten, nach unten ziehen zeigt mehr davon.
- **Songs**
  - Suche nach frei lizenzierten MIDI-Dateien auf Wikimedia Commons direkt in der App.
  - Eigene `.mid`-Dateien per Drag & Drop, Dateiauswahl oder URL.
  - **Mein Ordner**: Mit „Ordner öffnen“ zeigt die App alle MIDI-Dateien eines Ordners (auch Unterordner). Chrome und Edge merken sich den Ordner, beim nächsten Start reicht ein Klick. Läuft die App auf GitHub Pages oder einem anderen Webserver, findet sie MIDI-Dateien im Ordner `songs/` neben `index.html` von selbst.
  - Eingebaute Lieder: sechs gemeinfreie Klassiker und Kinderlieder plus Jazz & Ragtime (Swing-Blues mit Walking Bass, When the Saints Go Marching In, The Entertainer).
  - Pro Stimme wählbar: rechte Hand, linke Hand, Begleitung oder stumm.
- **Alles bleibt im Browser**: Aufnahmen, bearbeitete Versionen, zuletzt geöffnete Dateien, Bestenlisten und Einstellungen. Jeder Song lässt sich einzeln löschen oder als .mid herunterladen; unter Einstellungen → „Gespeichert in diesem Browser“ gibt es „Alles exportieren“ (Sicherung als .json), „Sicherung laden“ und „Alles löschen“.
- **Instrumente**: Der Knopf vor dem Tempo zeigt das aktuelle Instrument als Icon und öffnet in der Mitte des Fensters eine nach Gruppen sortierte Auswahl mit allen Instrumenten und Schlagzeug-Stilen (auch unter Einstellungen → Klang).
  - Klavier: Konzertflügel aus echten Aufnahmen, Flügel (synthetisch), Cembalo.
  - Elektrisch: E-Piano im Rhodes- und im Wurlitzer-Stil, Clavinet, Jazz-Orgel.
  - Synthesizer: Analog-Lead und Analog-Bass im Moog-Stil (verstimmte Sägezähne, Sub-Oszillator, resonantes Tiefpassfilter mit Hüllkurve), Synth-Brass, Flächenklang, Theremin (fast reiner Ton, gleitet immer vom letzten Ton zum nächsten, mit wachsendem Vibrato; spielt einstimmig).
  - Streicher (echte Aufnahmen): Streichorchester (Violinen, Celli und Kontrabass je nach Lage, leicht verstimmt gedoppelt), Violine, Cello, Kontrabass.
  - Bläser (echte Aufnahmen): Blechbläser-Satz (Trompete, Horn, Posaune, Tuba je nach Lage), Trompete, Posaune, Waldhorn, Tuba, Querflöte, Klarinette, Saxophon.
  - Gitarre (echte Aufnahmen): Konzertgitarre.
  - Gleitklänge: Theremin, Ondes Martenot, singende Säge, Glasharfe, Gesang („Aah“) und Slide-Gitarre.
  - **Glas-Keyboard**: Bei Streichern, Blechbläsern und allen Gleitklängen legt der Knopf „Glas“ (links über den Tasten) eine durchsichtige Scheibe über die Klaviatur. Von links nach rechts läuft die Tonhöhe stufenlos, von unten (pp) nach oben (ff) wird es lauter. Mehrere Finger spielen mehrere Töne (das Theremin bleibt einstimmig).
    - Leichtes Wackeln mit dem Finger ist ein Vibrato. Der Regler „frei … rastet ein“ zieht den Ton sanft oder ganz zum nächsten Halbton.
    - Über dem Finger steht der Ton mit seiner Abweichung in Cent. Eine Tonspur zeichnet jeden Ton nach: beim freien Spiel in den Farben der Töne, im Lied grün (sauber), gelb (knapp daneben) oder rot (zwischen den Tönen). In der Ansicht Linien läuft sie durch die Notenköpfe, und auf dem Glas leuchtet die Bahn des Tons, der gerade dran ist.
    - **Luft (Theremin per Kamera)**: Der Knopf „Luft“ neben „Glas“ schaltet die Kamera ein, und du spielst mit den Händen in der Luft. Die rechte Hand schwebt über ihrer Taste und bestimmt die Tonhöhe, die linke die Lautstärke (oben ist laut). Eine Hand allein macht beides, eine Faust ist eine Pause. Das geht mit allen Gleitklängen, im freien Spiel und zu Liedern. Die Erkennung (`vendor/mediapipe`) läuft ganz im Browser: Das Kamerabild wird weder gespeichert noch verschickt.
    - Aufnahmen und Wertung kennen nur Halbtöne: Gespeichert wird der jeweils nächste Ton, auf dem der Finger kurz bleibt.
  - Glissando: Bei Streichern und Posaune gleitet ein Ton, der gedrückt wird, während der vorige noch gehalten ist, von dort hinüber (gleichzeitig gedrückte Akkorde nicht). Das Pitch-Bend-Rad eines MIDI-Keyboards biegt die Orchester-Instrumente um bis zu zwei Halbtöne.
  - Die Orchester-Aufnahmen liegen in `samples/orchester` (Lizenz CC BY 3.0, Quelle in `samples/orchester/LIZENZ.md`) und werden beim ersten Ton geladen; lange Töne werden per Schleife gehalten. Bis sie geladen sind, klingt ein synthetischer Ersatz.
  - Weitere: Vibraphon, Marimba, Harfe, Spieluhr.
  - Aus aller Welt: Kalimba, Koto, Sitar, Steeldrum, Gamelan-Glocken, Panflöte.
  - Der Konzertflügel spielt echte Klavieraufnahmen (*Salamander Grand Piano* von Alexander Holm, Lizenz CC BY 3.0). Sie liegen im Ordner `samples/salamander` neben der App. Läuft die App ohne Webserver direkt aus einem Ordner, holt sie die Aufnahmen aus dem Programmordner (nach „Ordner öffnen“) oder aus dem Internet; „Flügel-Aufnahmen im Programmordner speichern“ legt sie dann dort ab.
- **Schlagzeug zur Begleitung**: Pop, Rock, Swing (Besen-Ride), Shuffle/Blues, Bossa Nova, Walzer, Percussion (Conga, Shaker, Cowbell), Klanghölzer (Son-Clave) oder Tabla (Keherwa, Dadra, Tintal). Das Schlagzeug folgt Takt und Tempo des Liedes und läuft über den Regler „Begleitung“. Schlagzeugspuren aus MIDI-Dateien klingen jetzt als Schlagzeug mit; „Aus“ schaltet alles ab.
  - **Rhythmus-Knopf** (gekreuzte Drumsticks oben neben dem Instrument): die Rhythmen stehen als Liste in Reihen, jeder mit seinem Takt (alle eingebauten im 4/4-Takt, Walzer und Dadra im 3/4-Takt, eigene Pattern in ihrem Takt), gruppiert nach Modern, Jazz/Latin/Walzer, Indien und Eigene. Beim freien Spielen übernimmt das Spiel den Takt des gewählten Rhythmus. Oben im selben Menü stehen die Metronom-Einstellungen mit ihrem Wert (z. B. „4/4“, „Klang“, „Holz“); ein Tippen darauf öffnet eine Auswahl zum Ändern.
  - Die Schlaginstrumente auf den Tasten liegen auf einer eigenen Ebene vor der Instrumenten-Auswahl (der Band). Die Band verschwindet, sobald etwas anderes gezeigt wird: eine andere Ansicht, die Spuren, eine Aufnahme oder die Theorie; „Frei“ holt sie wieder.
  - **Schlaginstrumente als Knöpfe**: Jedes Instrument auf den Tasten lässt sich direkt anklicken oder antippen, auch die Becken über der Klaviatur und mehrere zugleich. Sie stehen in zwei Reihen, ohne sich zu verdecken: die der weißen Tasten vorn, die der schwarzen dahinter. Beim freien Spielen zeigt die Klaviatur gleich das ganze Schlagzeug. Unter der Maus steht der Name des Instruments. Ganz rechts stehen die Tabla mit ihren Schlägen Ge, Ke, Na, Te, Tin und Tun und tiefe Klanghölzer; die hohen (Claves) liegen auf B4.
  - **Eigene Pattern**: „＋ Eigenes Pattern“ in der Instrument-Auswahl öffnet ein Raster mit Sechzehnteln für Crash, Ride, Hi-Hat, Toms, Snare, Rimshot, Klatschen, Bass, Shaker und Kuhglocke, in 3/4 oder 4/4 und über einen oder zwei Takte. Ein Klick setzt einen Schlag, weitere Klicks machen ihn betont, leise und wieder leer. Probehören mit eigenem Tempo; das Pattern wird sofort gespeichert und erscheint als eigener Schlagzeug-Stil. Nochmal auf ein ausgewähltes eigenes Pattern klicken öffnet es wieder zum Bearbeiten; bei einem fertigen Rhythmus öffnet sich eine Kopie davon. Der Editor füllt das Fenster; über „＋ Sound als Spur hinzufügen“ kommen weitere Klänge dazu (Toms, Becken, Bongos, Congas, Timbales, Agogo, Klanghölzer, Tabla, Holzblock, Tamburin und mehr), ✕ am Namen entfernt eine Spur. Ein Swing-Regler verschiebt jedes zweite Sechzehntel bis hin zum Triolen-Gefühl. Ein Klick auf einen gesetzten Schlag öffnet ihn groß im Effekt-Editor: Lautstärke, Timing (früher/später), Tonhöhe, Ausklang, Equalizer (Bässe, Mitten, Höhen), Echo mit Abstand 1/4, 1/8, 1/8-Triole oder 1/16, Rauschen (dunkel, mittel oder hell) und Wirbel (2–4 Schläge). „Kopieren“ (oder Strg/⌘+C) merkt sich einen Schlag samt allen Effekten; Shift+Klick auf ein beliebiges Feld, „Einsetzen“ oder Strg/⌘+V setzt ihn dort ein.
  - **In beiden Pattern-Editoren**: Eine Kopie heißt nach dem Rhythmus, auf dem sie beruht („Trap 2“). „Schlagzeug dazu“ und „Bass dazu“ zeigen das andere Pattern darunter auf denselben Sechzehnteln und spielen es beim Probehören mit; ein Klick auf seinen Namen wechselt in seinen Editor. Lange auf einen Schlag oder Ton drücken zeigt einen Punkt im Balken: hoch und runter für lauter und leiser, seitlich für früher und später. Je lauter ein Klang, desto intensiver seine Farbe.
  - **Pattern im Track**: „Zum Track hinzufügen“ setzt das Pattern von Takt x bis y als Spur ins Lied, auf Wunsch mit leichten oder stärkeren Variationen (Lautstärken, kleine Zusätze, alle vier Takte ein Übergang). In den Spuren hat es einen Rahmen mit Namen; ein Klick darauf öffnet es wieder im Editor, und Änderungen gelten für alle Takte des Rahmens.
  - **Bass zur Begleitung**: Im Rhythmus-Menü schaltet „Schlagzeug | Bass“ auf die Basslinien um: Achtel-Rock, Funk-Slap, Disco-Oktaven, Walking Bass, Reggae, Polka-Tuba, Boogie-Klavier, Acid, Hip-Hop 808 und eigene. Der Bass läuft allein oder mit dem Schlagzeug, folgt Takt und Tempo und hängt am Regler „Begleitung“. Seine Tonhöhen bleiben, wie sie im Pattern stehen; er folgt nicht den Akkorden des Liedes. Nochmal auf eine gewählte Linie klicken öffnet sie im Editor (eine eingebaute als Kopie).
  - **Bass-Pattern-Editor**: ein Raster aus Tonhöhen (E1 bis G3, in gedeckten Oktavfarben) und Sechzehnteln, in 3/4 oder 4/4 über 1, 2 oder 4 Takte, mit 19 Klängen: E-Bass, Kontrabass (gezupft oder gestrichen), Cello, Gitarre, Tuba, Posaune, Baritonsax, Bassklarinette, Klavier, Orgelpedal, E-Piano, Clavinet, Marimba, Analog-Bass, 808, Acid, Reese und FM-Bass. Klick setzt einen Ton, Ziehen verschiebt ihn, am rechten Rand ziehen ändert die Länge. „Grundton“ transponiert die ganze Linie, „Töne“ zeigt nur Dur, Moll, Moll-Pentatonik oder Blues. Ein Klick auf einen Ton öffnet seine Spielweise: Finger, Plektrum, Slap, Pop, Palm Mute, Ghost Note oder Flageolett; Übergang mit Anschlag, Hammer-on/Pull-off oder Slide; hineinrutschen und abrutschen; dazu Länge, Lautstärke, Timing, Bending, Vibrato, Klangfarbe und Verzerrung. Tasten: Pfeile verschieben, Shift+←/→ ändert die Länge, Entf löscht, Strg/⌘+C und V übertragen die Spielweise, Leertaste spielt.
- Ziellinie: dünne Linie unter jeder Note, die zur Taste zeigt (an der Note kräftig, zur Taste hin auslaufend); Länge über den Mini-Regler neben der Ansicht.
- Alle Noten sind so breit wie eine schwarze Taste und gleiten auf eigenen, dunkleren Spuren heran.
- Auf der Straße sind die Noten erhabene Blöcke mit Schatten; nähere Blöcke stehen immer vor ferneren. Eine klingende Note bleibt auf der Kante ihrer Taste stehen und wird kürzer, statt unter den Tasten zu verschwinden. Ab einem steileren Winkel steht der Notenname vorn auf dem Block. Wird die Straße so flach, dass ein Horizont entsteht, fließen darüber die Notenlinien. Das Leuchten über einer fälligen Taste ist rund und in der Mitte am hellsten; ist die Note vorbei, blendet es langsam aus.
- **Noten-Editor** (Feder unten oder die Feder „Bearbeiten“ rechts unten über den Noten): korrigiert Noten in den Ansichten Linien, Noten und Blatt (aus Regen und Straße wechselt er zu Linien). Eine Note anklicken wählt sie aus. Korrekturen werden als eigene Version in der Bibliothek gespeichert, das Original bleibt unverändert.
  - Pfeiltasten bewegen die Auswahl (links/rechts zur nächsten Note, hoch/runter durch den Akkord).
  - Shift + Pfeile verschieben die Note: hoch/runter in der Tonhöhe, links/rechts um ein Sechzehntel in der Zeit.
  - Eine Note nach oben oder unten ziehen ändert die Tonhöhe, nicht die Zeit; der Notenname steht dabei über der Note.
  - Mit der rechten Maustaste nach rechts oder links ziehen, oder die Zahlen `1` `2` `4` `8` `6` (Ganze, Halbe, Viertel, Achtel, Sechzehntel), ändern die Dauer; `.` macht sie punktiert.
  - `+` und dann Buchstaben (`C D E F G A H`, `B` = B♭) fügen Noten nach der Auswahl ein, `#` erhöht, `−` fügt eine Pause ein. Die folgenden Noten derselben Hand rücken dabei nach hinten.
  - `S` teilt eine gebundene (übergebundene) Note an der Taktlinie oder am Schlag in zwei Noten, `V` verbindet sie mit der nächsten gleichen Note.
  - `Alt` + links/rechts verschiebt die gewählte Note und alles danach (in allen Stimmen) um ein Sechzehntel; mit `Shift` dazu um einen ganzen Takt. So entsteht Platz, um ein Stück einzufügen. Zurück geht es nur, wenn davor Platz frei ist.
  - `F` und dann `1`–`5` notiert den Fingersatz (1 = Daumen), `0` entfernt ihn. Er erscheint in den Noten, auf den fallenden Noten und auf Wunsch auf den Tasten.
  - `H` legt eine Note auf die andere Hand, wenn das bequemer ist.
  - In den Notenansichten trennt „Hände trennen bei“ (unten links) die Hände an einer einstellbaren Taste; die Linie erscheint kurz auf der Tastatur.
  - `Entf` löscht, `Strg+Z` macht rückgängig, `Esc` beendet.
- **Spuren** (Ebenen-Knopf unten oder das Tonband vor „mmmusik“): Rechts neben dem Menü zeigt ein Sequenzer jede Spur als Band über die ganze Breite, mit Taktstrichen und Abspielmarke; ein Klick springt dorthin. Beim Aufnehmen erscheint die neue Spur live. Der Notenknopf an einer Spur zeigt nur diese Spur als Notenblatt (und druckt sie so als PDF). „Neues Stück aufnehmen“ (auch „Neuen Song einspielen“ oben in der Songliste) öffnet zuerst den ganzen Bildschirm zum Einstellen (Tempo, Takt, Einzählen, Klick, Hände, Instrument); los geht es erst mit dem Knopf. Neue Spuren heißen nach ihrem Instrument (oder nach dem Standardnamen aus den Einstellungen) und nehmen, wenn nicht anders gewählt, beide Hände auf. Jede Spur kann ein anderes Instrument bekommen. Metronom und Schlagzeug klingen nur beim Aufnehmen und sind nie Teil der Aufnahme. Ein Menü links, das die Tasten frei lässt, zeigt alle Spuren des Lieds mit Name und Rolle. „Neue Spur aufnehmen“ zählt einen Takt ein und spielt das Lied ab, während du eine weitere Spur dazu spielst. So entstehen Stücke aus mehreren Spuren, gespeichert unter „Meine Aufnahmen“.
  - Im Sequenzer springt ein Klick (oder Tippen) an diese Stelle, Ziehen über eine Spur markiert eine Passage, auch mit dem Finger.
  - Das Spuren-Menü ist in genau die Reihen geteilt wie der Sequenzer daneben: jede Zeile im Menü läuft als Band ihrer Spur über die ganze Breite weiter.
  - Beim Aufnehmen entsteht zuerst eine **vorläufige Spur** (rot, gestrichelt): ihre Noten sind sofort zu sehen, im Sequenzer und in den Ansichten (in einer Loop-Aufnahme kommen die früheren Runden als Noten wieder), gespeichert wird sie aber erst mit „Als Spur hinzufügen“. So bleibt die Spur sauber: Was gelingt, fügst du hinzu, statt hinterher löschen zu müssen.
- **Noten als PDF**: Der Knopf oben im Seitenmenü druckt das ganze Lied als Notenblatt; im Druckdialog „Als PDF speichern“ wählen.
- **Einspielen (Aufnahme)**: Der rote Punkt (oder R) blendet die Noten aus und zeigt ein Metronom. Tempo (Drehknopf auf dem Fuß des Metronoms, auch per Tippen), Takt (2/4, 3/4, 4/4, 6/8), Einzählen (aus, 1 oder 2 Takte), Klick (immer, nur beim Einzählen, stumm) und die Lautstärke des Klicks sind einstellbar. Ist ein Lied geladen, wählst du unter „Dazu“ zwischen Metronom und Spuren: Mit „Spuren“ spielt das Lied mit, und du nimmst eine neue Spur dazu auf. Nach dem Einzählen läuft die Aufnahme taktgenau; Auftakte bleiben erhalten. So spielt die Lehrerin ein Stück ein, und der Schüler übt es danach mit Notenregen, Linien oder Notensatz, auf Wunsch mit demselben Metronom-Klick. Zeitpunkt, Anschlagstärke und Haltepedal bleiben so erhalten, wie gespielt wurde. Aufnahmen werden im Browser gespeichert, lassen sich umbenennen, als Notenregen abspielen und als .mid-Datei mit Tempo und Taktart herunterladen.
  - Die Karte zum Einspielen ist ein graues Blatt mit leichtem Schatten, auf dem das schwarze Metronom steht. Sie öffnet und schließt sich über dem Metronom in der Ecke, das Metronom gleitet dabei an seine neue Stelle. Unter dem Metronom stehen Klick (immer, nur Einzählen, stumm) und Klang (Holz, elektronisch, Schlagzeug); eingezählt wird immer ein Takt.
  - Ein Tippen auf das kleine Metronom beendet Metronom und Aufnahme, die Karte öffnet sich wieder. Was eingespielt war, lässt sich dort mit „Letzte Aufnahme als Spur hinzufügen“ noch übernehmen.
  - In der Ansicht Noten (und Blatt) schreibt beim Aufnehmen unten ein Streifen parallel mit, was du spielst.
  - Das kleine Metronom steht ohne Rahmen am rechten Rand, sein Pendel schwingt genau bis an den Rand.
  - In der Ansicht Linien wird beim Aufnehmen am Metronom geschrieben: die Spiellinie sitzt über dem Pendel, die Noten wandern von dort nach links, und jeder Taktstrich entsteht im Takt genau über dem Metronom als senkrechte Linie durch das ganze Bild. In den anderen Ansichten blitzt das Metronom auf jeder Eins kurz auf.
  - Mit R oder dem roten Punkt erscheint sofort das kleine Metronom unten rechts („Bereit“, Antippen startet), die Karte mit den Einstellungen steht links daneben.
  - Ist ein Stück geladen, fragt die App zuerst: **Spur zu diesem Stück**, **Neu** (leeres Stück) oder **Suchen** (ein anderes Stück wählen, danach öffnet sich die Aufnahme dazu).
  - Auf der Karte steht jede Einstellung mit ihrem Wert (Hände, Instrument, Einzählen, Klick); ein Tippen öffnet die Auswahl. Auch das große „4/4“ lässt sich antippen und z. B. auf 6/8 ändern; die Punkte für die Schläge stehen direkt darunter.
  - Beim Einzählen (Knopf oder eine Taste) läuft mitten auf dem Bildschirm ein Countdown: nur die große Zahl ohne Hintergrund und ein dünner Ring, der sich in jedem Schlag einmal schließt; beides in der Kontrastfarbe zur Ansicht (hell auf dunklen, dunkel auf hellen Ansichten). Das kleine Metronom zählt mit herunter.
  - Beim Mitschreiben in Linien entsteht jeder Taktstrich über dem Metronom; rechts davon stehen keine Taktstriche. Im Moment seiner Entstehung geht er als kurzer Lichtimpuls durch das ganze Bild, danach nur noch durch die Notenlinien.
  - Auch aus „Spielen“ (freies Spiel) heraus wird die Aufnahme ein neues Stück: Die Noten erscheinen sofort in der gewählten Ansicht, das Metronom steht rechts unten.
- Springen, Notennamen (deutsch mit H oder englisch).

## Veröffentlichen mit GitHub Pages

Settings → Pages → *Deploy from a branch* → `main` / `(root)`. Danach läuft die App unter `https://<benutzer>.github.io/mmmusik/`.

## Tastenkürzel

| Taste | Aktion |
| --- | --- |
| Leertaste | Start / Pause. Die Pause springt an den Anfang des gerade gespielten Takts, so geht es dort weiter |
| Eingabe | Ganz nach vorn |
| Pos1 | Von vorn spielen |
| ← / → | Einen Takt zurück / vor |
| ↑ / ↓ | Tempo |

`Midi.html` ist die ursprüngliche Keyboard-Testseite.

## Lizenz

mmmusik steht unter einer Bildungslizenz (siehe [LICENSE.md](LICENSE.md)):
- Schulen und Bildungseinrichtungen dürfen die App kostenlos auf ihrer eigenen Hardware installieren und im Unterricht nutzen.
- Privatpersonen dürfen sie zum eigenen Üben nutzen.
- Ohne Gewähr und ohne Haftung für Schäden, auch nicht für Beschwerden durch zu langes oder zu intensives Üben. mmmusik ersetzt keinen Klavierunterricht: Dort werden die richtige Haltung und Technik vermittelt, ohne die übermäßiges Üben ungesund werden kann. Übe mit schonender Haltung und mache Pausen.
- Kommerzielle Anbieter brauchen eine ausdrückliche schriftliche Genehmigung. Das gilt auch für Dienstleister im Auftrag von Schulen oder Schulträgern, sobald sie die App auf Hardware außerhalb der Schule installieren (eigene Server, Rechenzentrum, Cloud).

Die Klavier- und Orchester-Aufnahmen stehen unter CC BY 3.0, VexFlow unter der MIT-Lizenz.
