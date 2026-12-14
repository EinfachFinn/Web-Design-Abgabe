# Campus Runner Website – Seitenstruktur

## Absprachen

- Wir nutzen GitHub (Finn richtet ein)
- Wer macht was:
  - Vivi macht Inhalt + stellt Bilder zur Verfügung + Logos
  - Stylesheet: Merle
  - Paula: Events
  - Vivi: Über uns + Impressum
  - Merle: Startseite + Header + Footer
  - Finn: Mitlaufen
  - Final-Check: Finn

## Ressourcen
Campus Runner Drive Ordner: https://drive.google.com/drive/folders/1BCbrgpWcqdTDsniIru4SIJdO6tugyJBb?usp=drive_link

## Rahmen der Hausarbeit

Ihr studiert alle vier GIE, und Campus Runner zählt als euer Startup-Projekt. Damit nutzt ihr die GIE-Alternative: eine Website, auf der ihr euer eigenes Produkt oder Startup vorstellt. Alle Seiten müssen einheitlich gestaltet sein, gemeinsame Stile dürfen in einer CSS-Datei liegen.

**Worauf es bei der Produktwebsite ankommt:**

- **Inhalt (40 Punkte):** Die Seite muss klar machen, was ihr anbietet, für wen es gedacht ist und welchen Nutzen es hat. Die Seitenstruktur unten ist danach aufgebaut.
- **Technik (40 Punkte):** Je 8 Punkte für korrekte HTML-Struktur, semantische Tags, aussagekräftige Klassen und IDs, passenden CSS-Einsatz für Layout und Gestaltung sowie einheitliche, saubere Formatierung. Ein Fehler, der sich auf mehreren Seiten wiederholt, kostet mehr als ein einzelner.
- **Präsentation (20 Punkte):** ab 04.01.2027, 15 Minuten plus 5 Minuten Fragen. Alle vier sprechen und zeigen zwei bis drei Bereiche im Browser und im Code.

Abgabe ist Sonntag, 03.01.2027, 23:59 Uhr. Die Prüfungsanmeldung in FlexNow lief vom 07. bis 11.12.2026, 12:00 Uhr.

---

## Sitemap

**Start führt zu drei Unterseiten, Header und Footer sind überall gleich**

```mermaid
flowchart TD
    Header["Auf jeder Seite oben: Header mit Name und Navigation, sticky"]
    Start["Startseite (index.html)<br/>Mission und Claim, Donnerstag 16 Uhr, Campelle<br/>So funktioniert's in drei Schritten<br/>Zahlen, nächste Events, Zitat"]
    Mitlaufen["Mitlaufen (mitlaufen.html)<br/>Wann und wo, Ablauf<br/>Strecke mit Foto vom Treffpunkt<br/>Für wen, gut zu wissen<br/>Häufige Fragen"]
    Events["Events (events.html)<br/>Tabelle der nächsten Termine<br/>Run Rave<br/>Staffeln beim Marathon<br/>Adventlauf"]
    UeberUns["Über uns (ueber-uns.html)<br/>Geschichte seit 2025<br/>Orga-Team und Helfende<br/>Wie es ab 2027 weitergeht<br/>Partner und Unterstützer"]
    Footer["Auf jeder Seite unten: Footer mit Treffpunkt, E-Mail, Instagram, Unterstützern"]

    Header --- Start
    Start --> Mitlaufen
    Start --> Events
    Start --> UeberUns
    Mitlaufen --- Footer
    Events --- Footer
    UeberUns --- Footer
```

*Sitemap · 4 Seiten mit gemeinsamem Header und Footer*

Die Navigation verbindet alle vier Seiten miteinander. Die Startseite verlinkt zusätzlich über ihre Teaser auf die Unterseiten.

---

## Seite für Seite

Vier Seiten passen zu vier Personen: die Startseite und drei Unterseiten. Kontakt und Social Media stehen im Footer jeder Seite, dafür braucht es keine eigene Seite. Was im Interview fehlte, steht unten unter „Geklärt“.

### Startseite (`index.html`)

Zweck: In zehn Sekunden klar machen, was Campus Runner ist, für wen und warum man kommen sollte.

- **Einstieg (Hero):** Name, ein kurzer Claim, die wichtigste Info „Jeden Donnerstag, 16 Uhr, vor der Campelle“ und ein Link zur Seite Mitlaufen.
- **Mission:** Menschen verbinden, Anfänger sein dürfen, Gemeinschaft statt Silo-Denken (Interview, Frage 2 und 13).
- **So funktioniert's in drei Schritten:** Treffen und Warm-up, gemeinsam laufen, danach zusammensitzen. Drei Karten nebeneinander.
- **Campus Runner in Zahlen:** Start mit 3 Laufenden, heute 10–15 pro Woche, Run Rave mit ca. 70, 10 Staffeln mit über 60 Laufenden, Adventlauf mit 55.
- **Nächste Events:** zwei oder drei Karten mit Link zur Seite Events.
- **Stimme aus der Community:** Zitat von Finn-Lukas Hoppe.
- **HTML:** `header`, `nav`, `main`, `section` je Abschnitt, `article` je Karte, `blockquote` in einer `figure` mit `figcaption` für das Zitat.

### Mitlaufen (`mitlaufen.html`)

Zweck: Alle Fragen beantworten, die jemand vor dem ersten Mal hat.

- **Wann und wo:** Donnerstag, 16 bis ca. 18 Uhr, Treffpunkt vor der Campelle auf dem Campus.
- **Ablauf:** 16:00 Warm-up und Gruppenfoto, dann 2 Runden um den Campus à ca. 2 km, wer mag läuft eine dritte Runde mit Amelie, ab ca. 17 Uhr Snacks und Getränke in der Campelle, im Sommer davor. Als nummerierte Liste.
- **Die Strecke:** Runde um den Campus, Aussteigen nach jeder Runde möglich. Eine Karte oder ein Foto vom Treffpunkt hilft beim ersten Mal.
- **Für wen:** alle, auch Beschäftigte, Ehemalige und Externe. Wer 1 km am Stück laufen kann, schafft es. Anfänger werden betreut, manchmal gibt es Fahrradbegleitung. Ansprache auf Deutsch und Englisch.
- **Gut zu wissen:** kostenlos, Snacks zahlt der AStA, Taschen bleiben in der Campelle. Studierende der HS Flensburg sind über den AStA versichert, Externe laufen auf eigene Gefahr.
- **Häufige Fragen:** zum Beispiel „Bin ich zu langsam?“, „Muss ich mich anmelden?“, „Was, wenn es regnet?“. Jede Frage als Überschrift mit Absatz darunter.
- **HTML:** `ol` für den Ablauf, `dl` für Wann/Wo/Kosten, `figure` mit `figcaption` für Karte oder Foto.

### Events (`events.html`)

Zweck: Zeigen, was neben dem Donnerstags-Run passiert, und zum Mitmachen einladen.

- **Kommende Termine:** eine Tabelle mit Datum, Event, Ort und wie man teilnimmt.
- **Run Rave:** Gruppenlauf mit Musik, der erste in Flensburg mit ca. 70 Laufenden. Künftig organisiert über Zwischen Ebbe und Flut, ein Silvester-Special ist in Planung.
- **Hochschul-Staffeln beim Flensburg liebt dich Marathon:** 10 Staffeln mit über 60 Laufenden. Die Hochschule übernimmt die Startgebühren und stellt Shirts und Laufwesten. Für das nächste Jahr ist vorher eine Kennenlern-Aktion für die Staffeln geplant.
- **40. Flensburger Adventlauf:** Teilnahme der Hochschule mit 55 Laufenden, ausgerichtet vom 1. Flensburger Lauftreff.
- Jedes Event als eigener Block mit Foto, kurzem Text, Zahlen und dem Link oder Weg zur Anmeldung.
- **HTML:** `table` mit `thead` und `th`, ein `article` pro Event, Bilder in `figure`.

### Über uns (`ueber-uns.html`)

Zweck: Die Menschen und die Geschichte hinter Campus Runner zeigen.

- **Unsere Geschichte:** von der anonymen Hochschul-Staffel 2025 über die Zusage der Campelle bis zum ersten Lauf am 30.04.2026 mit 3 Personen. Danach Wahl ins AStA-Sportreferat, Run Rave, Staffeln, Adventlauf.
- **Orga-Team:** Viviane Mehlhardt (Strecken, Pacing) und Amelie Petersen (Marketing, Einkauf, Fotos und Videos), je mit Foto und eigenem Satz aus dem Interview.
- **Helfende aus der Community:** Erik Jäger (Warm-up), Finn-Lukas Hoppe (Anfänger), Fabian Keller (Vertretung).
- **Wie es weitergeht:** Ab Mitte 2027 übernimmt eine neue Generation im AStA-Sportreferat. Ein Aufruf an Studierende, die mitmachen wollen.
- **Partner und Unterstützer:** HS Flensburg, AStA (Sport- und Kulturreferat), Campelle, Alumni-Verein, Techno Running Club Kiel, Flensburger Brauerei, Zippel's Läuferwelten, Sportzentrum der Europa-Universität.
- **HTML:** `article` pro Person, `ol` oder eigene Zeitleiste für die Geschichte, `ul` für die Partner.

---

## Geklärt

- **Run Rave:** Datum und Silvester-Special stehen im Instagram-Post von Campus Runner, oder Vivi schickt eine Tabelle mit den Terminen.
- **Staffeln 2027:** Der Flensburg liebt dich Marathon ist am 05.09.2027. Eine Woche vorher gibt es das Event „Get to know your Staffel“, Details folgen.
- **Fotos:** Ihr dürft alle vorhandenen Fotos nutzen, jeweils mit Namen der Fotografin oder des Fotografen.
- **Helfende:** Ihre Namen dürfen auf der Seite stehen.
- **Kontakt:** per E-Mail an `asta.sport@stud.hs-flensburg.de` oder über Instagram. Den Instagram-Namen sucht sich die Person heraus, die den Footer baut.

---

## Texte für die Seiten (Rohfassung)

Die Texte kommen aus dem Interview und sind ein erster Wurf zum Weiterschreiben. Ihre Reihenfolge folgt den Abschnitten in den HTML-Dateien. Was noch fehlt, steht in `[eckigen Klammern]`.

### Startseite

#### Einstieg

> **Campus Runner**
>
> Jeder war mal Anfänger.
>
> Jeden Donnerstag um 16 Uhr laufen wir gemeinsam vor der Campelle los. Kostenlos, ohne Anmeldung, für alle.
>
> Button: Beim nächsten Lauf dabei sein

#### Unsere Mission

> Wir möchten Menschen wieder miteinander verbinden. Beim Laufen und danach bei Snacks in der Campelle lernen wir voneinander und fühlen uns lebendig. Social Media zeigt meist nur Extreme. Wir zeigen das Gegenteil: Jeder war mal Anfänger, und genau das darfst du bei uns sein. Weg vom Silo-Denken, hin zu mehr Gemeinschaft.

#### So funktioniert's (drei Karten)

> **1. Ankommen:** Donnerstag, 16 Uhr, vor der Campelle. Deine Tasche kannst du drinnen lassen. Wir starten mit Warm-up und Gruppenfoto.
>
> **2. Laufen:** zwei Runden um den Campus, je etwa 2 km. Nach jeder Runde kannst du aussteigen. Wer mag, läuft eine dritte.
>
> **3. Zusammensitzen:** Ab etwa 17 Uhr gibt es Snacks und Getränke in der Campelle. Hier lernen wir uns richtig kennen.

#### Campus Runner in Zahlen

- **3** Laufende beim ersten Lauf am 30.04.2026
- **10–15** Laufende jede Woche
- **ca. 70** beim ersten Run Rave in Flensburg
- **10** Hochschul-Staffeln mit über 60 Laufenden beim Flensburg liebt dich Marathon
- **55** Laufende beim 40. Flensburger Adventlauf

#### Nächste Events

> **Run Rave:** gemeinsam laufen mit Musik. `[Datum laut Instagram-Post]`
>
> **Stadtwerke Flensburg Lauf:** Am 14.03.2027 sind wir als Campus Runner dabei.
>
> **Hochschul-Staffeln 2027:** Lauf mit der Hochschule beim Flensburg liebt dich Marathon am 05.09.2027.
>
> Link: Alle Events

#### Stimme aus der Community

> „Bei den Campus Runnern habe ich vieles von dem gefunden, was mir sonst fehlt: einen festen, regelmäßigen Termin, Gesellschaft und Gemeinschaft sowie konkrete Ziele.“
>
> Finn-Lukas Hoppe, läuft seit dem letzten Semester mit

---

### Mitlaufen

#### Einleitung

> Du willst mitlaufen? Dann komm einfach beim nächsten Lauf vorbei. Wir wissen, wie es ist, niemanden zu kennen und ganz neu zu sein. Jeder von uns stand genau an diesem Punkt.

#### Wann und wo

- **Wann:** jeden Donnerstag, 16 bis ca. 18 Uhr
- **Wo:** vor der Campelle auf dem Campus der Hochschule Flensburg
- **Kosten:** keine
- **Anmeldung:** nicht nötig

#### Ablauf

1. 16 Uhr: Treffen vor der Campelle. Deine Tasche kannst du in der Campelle lassen.
2. Warm-up und Gruppenfoto. Sind neue Leute dabei, stellen wir uns und den Ablauf kurz vor.
3. Zwei Runden um den Campus, je etwa 2 km. Vivi läuft vorne und gibt das Tempo vor.
4. Wer Lust hat, läuft mit Amelie eine dritte Runde.
5. Ab etwa 17 Uhr: Snacks und Getränke in der Campelle, im Sommer davor. Bis etwa 18 Uhr.

#### Die Strecke

> Wir laufen eine Runde um den Campus, etwa 2 km lang. Nach jeder Runde kommst du wieder an der Campelle vorbei und kannst aussteigen. `[Foto oder Kartenbild der Runde]`

#### Für wen

> Für alle: Studierende aller Studiengänge, Beschäftigte der Hochschule und der Europa-Universität, Ehemalige und Leute von außerhalb. Wenn du 1 km am Stück laufen kannst, schaffst du das. Bist du neu beim Laufen, kümmert sich Finn-Lukas um dich. Wer verletzt oder noch nicht so fit ist, war auch schon mit dem Fahrrad dabei.
>
> Jede Woche laufen internationale Studierende mit. Bei Bedarf erklären wir alles auf Deutsch und Englisch.
>
> Everyone is welcome. If needed, we explain everything in German and English.

#### Gut zu wissen

- Die Teilnahme ist kostenlos. Snacks und Getränke bezahlt der AStA der Hochschule Flensburg.
- Studierende der Hochschule Flensburg sind über den AStA versichert. Alle anderen laufen auf eigene Gefahr.
- Mitbringen: Laufschuhe und Kleidung fürs Wetter. `[ergänzen]`
- Wir sind Hobbyläufer ohne Trainerausbildung. Fragen zum Laufen beantworten wir trotzdem so gut wir können.

#### Häufige Fragen

> **Bin ich zu langsam?** Nein. Wir laufen gemeinsam, und jeder war mal Anfänger. Nach jeder Runde kannst du aussteigen.
>
> **Muss ich mich anmelden?** Nein, komm einfach vorbei. Wenn du vorher Fragen hast, schreib uns eine E-Mail an `asta.sport@stud.hs-flensburg.de` oder auf Instagram.
>
> **Ich kenne dort niemanden. Ist das komisch?** Im Gegenteil, genau dafür gibt es uns. Fast jedes Mal sind neue Gesichter dabei.
>
> **Lauft ihr auch 10 km oder am Wochenende?** Nein, wir bleiben bei unserem festen Termin am Donnerstag. Für längere Strecken gibt es in Flensburg andere tolle Run Clubs.
>
> **Was ist, wenn es regnet?** `[Antwort ergänzen]`

---

### Events

#### Einleitung

> Neben dem Lauf am Donnerstag organisieren wir gemeinsame Laufevents. Gemeinsame Erlebnisse sind für uns der schönste Weg, neue Freundschaften zu schließen.

#### Kommende Termine (Tabelle)

| Datum | Event | Ort | Teilnahme |
| --- | --- | --- | --- |
| jeden Donnerstag, 16 Uhr | Campus Run | vor der Campelle | einfach vorbeikommen |
| `[laut Instagram-Post]` | Run Rave Silvester Special | `[Ort]` | `[Anmeldung]` |
| 14.03.2027 | Stadtwerke Flensburg Lauf | Flensburg | `[Anmeldung]` |
| Ende August 2027, eine Woche vor dem Marathon | Get to know your Staffel | `[Details folgen]` | `[Details folgen]` |
| 05.09.2027 | Flensburg liebt dich Marathon, Hochschul-Staffeln | Flensburg | `[Anmeldung]` |

#### Run Rave

> Laufen mit Musik: Beim ersten Run Rave in Flensburg waren an die 70 Laufende dabei. Mit seiner Erfahrung geholfen hat uns der Techno Running Club aus Kiel. Die Flensburger Brauerei und Zippel's Läuferwelten waren als Sponsoren dabei.
>
> Damit der Run Rave regelmäßig stattfinden kann und wirklich allen offensteht, auch mit Versicherung, organisiert ihn künftig Zwischen Ebbe und Flut. In Planung ist ein Run Rave Silvester Special. `[Datum und Anmeldung]`

#### Stadtwerke Flensburg Lauf

> Am 14.03.2027 sind wir beim Stadtwerke Flensburg Lauf wieder als Campus Runner vertreten. Lauf mit uns! `[Strecken, Anmeldung und Treffpunkt]`

#### Hochschul-Staffeln beim Flensburg liebt dich Marathon

> 2026 haben wir 10 Hochschul-Staffeln mit über 60 Laufenden zusammengestellt. Die Hochschule Flensburg hat die Startgebühren für Hochschulangehörige übernommen und Laufshirts und Laufwesten gestellt. Eine Rückmeldung danach: Die Staffeln waren die beste soziale Integration überhaupt.
>
> 2027 geht es weiter: Der Flensburg liebt dich Marathon ist am 05.09.2027. Eine Woche vorher lernen sich die Staffeln beim Event „Get to know your Staffel“ kennen. Details folgen. `[Wie man sich für eine Staffel meldet]`

#### 40. Flensburger Adventlauf

> Beim 40. Adventlauf des 1. Flensburger Lauftreffs war die Hochschule mit 55 Laufenden dabei. Auch hier hat die Hochschule die Teilnahmegebühren für Hochschulangehörige übernommen und Shirts und Laufwesten gestellt.

---

### Über uns

#### Unsere Geschichte

> Im September 2025 lief Vivi bei einer Hochschul-Staffel des Flensburg liebt dich Marathons mit. Sie war neu in Flensburg und kannte niemanden. Ihre Staffel bestand aus Fremden, und ausgerechnet die Person, der sie den Staffelstab übergeben sollte, kam nicht. Gemeinschaft fühlte sich anders an.
>
> Im nächsten Jahr wollte sie eine eigene Staffel zusammenstellen. Alle, die sie fragte, sagten: Dann müssen wir vorher auch mal zusammen laufen. Sie suchte auf dem Campus einen Ort für die Taschen, und die Campelle sagte sofort zu. Am 30.04.2026 war der erste Lauf, mit drei Leuten. Seitdem laufen wir (fast) jede Woche zusammen.

Zeitleiste (nummerierte Liste):

1. **September 2025:** Vivi läuft in einer Staffel mit Fremden. Die Idee entsteht.
2. **30.04.2026:** erster Campus Run mit 3 Laufenden
3. **Sommer 2026:** Das Studierendenparlament wählt uns ins AStA-Sportreferat.
4. **`[Datum]`:** erster Run Rave in Flensburg mit ca. 70 Laufenden
5. **September 2026:** 10 Hochschul-Staffeln beim Flensburg liebt dich Marathon
6. **Herbst 2026:** Campus Runner geht in den AStA über.
7. **Advent 2026:** 55 Laufende beim 40. Flensburger Adventlauf
8. **ab Mitte 2027:** Übergabe an eine neue Generation von Studierenden

#### Orga-Team

> **Viviane Mehlhardt** wählt die Strecken aus und gibt beim Laufen das Tempo vor.
>
> „Ich wollte eine Gemeinschaft erschaffen, in der es wieder erlaubt ist, Anfänger zu sein, in der man Fragen stellen kann und gemeinsam seine Fortschritte feiert.“
>
> **Amelie Petersen** macht das Marketing, kauft ein, sorgt für gute Stimmung und für die Fotos und Videos.
>
> „Campus Runner zeigt mir, was wir gemeinsam auf die Beine stellen können.“

#### Helfende aus der Community

> Viele laufen fast jede Woche mit und übernehmen Aufgaben:

- **Erik Jäger** leitet das Warm-up.
- **Finn-Lukas Hoppe** kümmert sich um alle, die neu mit dem Laufen anfangen.
- **Fabian Keller** vertritt das Orga-Team.

#### Wie es weitergeht

> Campus Runner gehört inzwischen zum AStA der Hochschule Flensburg. Ab Mitte 2027 übergeben wir den Lauftreff an eine neue Generation von Studierenden. Du möchtest Campus Runner mit derselben Leidenschaft weiterführen? Dann schreib uns eine E-Mail an `asta.sport@stud.hs-flensburg.de` oder auf Instagram.

#### Partner und Unterstützer

> Wir bekommen von vielen Seiten Unterstützung und sind dafür sehr dankbar:

- **Hochschule Flensburg:** Startgebühren, Laufshirts, Laufwesten und Werbung für unsere Events
- **AStA der Hochschule Flensburg:** Snacks und Getränke über das Sportreferat, Unterstützung vom Kulturreferat
- **Campelle:** Räume und Platz für eure Taschen
- **Alumni-Verein der Hochschule Flensburg**
- **Techno Running Club Kiel:** Erfahrung beim Run Rave
- **Flensburger Brauerei und Zippel's Läuferwelten:** Sponsoren beim Run Rave
- **Sportzentrum der Europa-Universität Flensburg**

---

## Gemeinsame Elemente auf allen Seiten

Die Seiten müssen einheitlich aussehen. Sobald die Texte stehen, legt ihr gemeinsam fest, was auf jeder Seite gleich ist. Danach gestaltet jede Person ihre eigene Seite.

### Ordnerstruktur

```text
index.html
mitlaufen.html
events.html
ueber-uns.html
style.css
bilder/
namen.txt
beitraege.txt
```

Dateinamen ohne Umlaute, Leerzeichen und Großbuchstaben, alle Pfade relativ (`bilder/start-gruppe.jpg`). Sonst fehlen nach dem Entpacken auf einem anderen Rechner schnell Bilder.

### Grundgerüst jeder Seite

- Gleicher Kopf auf allen Seiten: Doctype, `lang="de"`, Zeichensatz, Viewport, ein eigener `title` pro Seite und der Link auf `style.css`.
- **Header:** Name „Campus Runner“ und die Navigation mit Start, Mitlaufen, Events, Über uns. Sticky wie im Labor 8 (`position: sticky; top: 0`), mit dem Anker-Trick, damit Sprungziele unter dem Menü landen.
- **Aktuelle Seite markieren:** eine Klasse am aktiven Link, zum Beispiel `class="aktiv"`.
- **Footer:** Treffpunkt und Uhrzeit in einer Zeile, E-Mail-Adresse und Instagram, Unterstützer, darunter „Webdesign – Hochschule Flensburg“ und eure Namen. Die E-Mail-Adresse steht als normaler Text da, weil `mailto:`-Links in den Vorlesungsfolien nicht vorkommen.
- Header und Footer werden ohne JavaScript in jede Seite kopiert. Legt sie deshalb früh endgültig fest. Jede spätere Änderung muss in allen vier Dateien nachgezogen werden.

### Gemeinsames `style.css`

- Oben die allgemeinen Regeln für alle: Schrift, Farben, Abstände, Header, Navigation, Footer, Buttons, Karten.
- Darunter je ein Block pro Seite, klar abgegrenzt. Dann arbeitet niemand in den Regeln der anderen.
- Seitenrahmen mit `grid-template-areas`, Kartenreihen mit Flexbox oder `repeat(auto-fill, minmax(...))`, Inhalt mit `max-width` und `margin: auto` mittig.
- Mobile first mit Media Queries wie `(width > 700px)`.
- Ein Hover-Effekt mit `transition` für Links und Buttons, gleich auf allen Seiten.

### Regeln für alle

- Nur Inhalte aus den Vorlesungen 01 bis 10. Also kein JavaScript und kein `iframe`; den Treffpunkt zeigt ihr deshalb als Foto oder Kartenbild statt eingebetteter Karte.
- Gleiche Schreibweise im Code: gleiche Einrückung, Klassen klein und mit Bindestrich, einheitlich deutsch oder englisch benannt. Die Formatierung ist ein eigenes Bewertungskriterium.
- Barrierefreiheit wie im Labor 9: Alt-Texte an allen Bildern, Kontrast mindestens 4,5:1, sichtbarer Fokus, Farbe nie als einziges Signal.
- Jedes Foto mit Credit: Darunter steht, wer es gemacht hat, zum Beispiel in einer `figcaption` mit „Foto: Name“. Bilder vorher auf Webgröße verkleinern.

---

## Aufteilung und Abgabe

### Wer macht was

Jede Person baut eine Seite und stellt sie in der Präsentation vor. Dazu kommt je eine gemeinsame Aufgabe.

| Person | Seite | Gemeinsame Aufgabe |
| --- | --- | --- |
| 1 | Startseite | Header, Navigation, Footer und die allgemeinen Regeln in `style.css`, als Vorlage für alle |
| 2 | Mitlaufen | Fotos sammeln, verkleinern, benennen, Alt-Texte |
| 3 | Events | Folien für die Präsentation |
| 4 | Über uns | `namen.txt`, `beitraege.txt`, ZIP und Upload |

Texte, Zahlen, Termine und Fotos kommen von Vivi, weil sie Campus Runner organisiert. Tragt in `beitraege.txt` laufend ein, wer was gemacht hat. Die Datei soll auch beschreiben, wie die Aufteilung funktioniert hat.

---

## Zeitplan bis zur Abgabe

Ziel: am Dienstag, 29.12., fertig. Design follows Content: Erst stehen die Texte, dann kommt das Design.

- **bis Mi 16.12.:** Texte fertig, auf Basis der Rohfassung unten. Fotos ausgewählt.
- **bis Fr 18.12.:** jede Seite in HTML mit echtem Text und Bildern, noch ohne Gestaltung.
- **bis Sa 19.12.:** gemeinsames Design steht: Farben, Schrift, Header, Footer und die allgemeinen Regeln in `style.css`.
- **bis Mi 23.12.:** jede Seite gestaltet.
- **Mo 28.12.:** gegenseitig prüfen: einheitliches Aussehen, Links, schmale und breite Fenster, Kontrast.
- **Di 29.12.:** letzte Fehler beheben, ZIP bauen, entpacken, testen, hochladen. Folien fertig.
- **bis Sa 02.01.:** Puffer, falls etwas schiefgeht. Die offizielle Abgabe ist am So 03.01., die Präsentation ab 04.01.

---

## Checkliste für die Abgabe

- [ ] ZIP heißt nach euren Nachnamen, alphabetisch, mit Unterstrichen getrennt (Muster: `bayer_mueller_walter.zip`)
- [ ] `index.html` liegt im Hauptverzeichnis der ZIP
- [ ] `namen.txt` mit einer Zeile pro Person: Nachname (Matrikelnummer)
- [ ] `beitraege.txt` mit Aufgaben, Beiträgen und wie die Aufteilung funktioniert hat
- [ ] ZIP entpackt und getestet: Website öffnet sich über `index.html`, CSS, Bilder und Links funktionieren
- [ ] Eine Person lädt hoch, in Stud.IP im Ordner „Abgabe Hausarbeit“, bis So 03.01.2027, 23:59 Uhr
- [ ] Folien zur Präsentation mitbringen
