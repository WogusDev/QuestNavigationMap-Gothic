**Deutsch** | [English](README.md)

**⬇️ [Download: Releases](https://github.com/WogusDev/QuestNavigationMap-Gothic/releases)**

# Wogus_QuestNavigationMap

## Inhaltsverzeichnis

1. [Überblick](#überblick)
2. [Installation](#installation)
3. [Kompatibilität](#kompatibilität)
4. [Minimap](#minimap)
5. [HD Karten](#hd-karten)
6. [Map Marker und Navigation](#map-marker-und-navigation)
7. [NPC Suche](#npc-suche)
8. [Abgestuftes Hinweissystem / Schlüsselsystem](#abgestuftes-hinweissystem--schlüsselsystem)
9. [Grenzen des Hinweissystems](#grenzen-des-hinweissystems)
10. [Gamepads](#gamepads)
11. [Eingabe](#eingabe)
12. [Empfehlungen zur Nutzung](#empfehlungen-zur-nutzung)
13. [Community Beta / Zustand](#community-beta--zustand)
14. [Danksagungen, verwendete Assets](#danksagungen-verwendete-assets)
15. [Lizenz und Haftung](#lizenz-und-haftung)

## Überblick

Wogus_QuestNavigationMap ist ein Union Plugin, welches das PC Spiel "Gothic 2 - Die Nacht des Raben" um folgende Funktionalitäten erweitert:

- Streifenkompass mit optionaler Nahbereichs-Minimap ("Explorative Minimap")
- Klassische Minimap
- Erkundungsnebel, also ein sichtbarer Bereich auf der Karte, den der Spieler schon besucht hat
- Map Marker
- Navigation über das Setzen eines Navigationsmarkers, inklusive Anzeige des Pfades in der Minimap und einem Navigationslicht, das den Spieler zum Ziel leitet; optional ist die Navigation in unbesuchte Bereiche (de)aktivierbar
- NPC Suche, die jedes Treffen eines NPCs protokolliert und einen Marker zur letzten bekannten Position anzeigen kann (Map, Minimap)
- Abgestuftes Hinweissystem
- Abgestuftes Schlüsselsuche-System

Das Plugin bietet außerdem eine vollständige Gamepad-Unterstützung (siehe [Gamepads](#gamepads)).

Es unterstützt die Sprachen Deutsch, Englisch und Russisch. Die gewünschte Sprache kann automatisch oder per Auswahl in den Optionen des Plugins erfolgen. "Russisch" erfordert dabei unbedingt eine russische Version von Gothic.

Zur automatischen Auswahl: Das Plugin ermittelt die Sprache, die in der Datei `[GOTHIC2]/System/SystemPack.ini` unter "[CORE] -> Language" eingetragen ist. Für Deutsch ist dort beispielsweise "DEU", für englisch "ENG" und für Russisch "RUS" zu wählen.

## Installation

Die VDF-Dateien in das Verzeichnis `[GOTHIC2]/Data/Plugins` kopieren. Zur Deinstallation die Dateien wieder entfernen.

"Union 1.0m" (oder höher) muss installiert sein.

## Kompatibilität

Das Plugin ist mit allen Spielen/Erweiterungen kompatibel, die UNION unterstützen.

Sämtliche Tests haben sich bisher (BETA Release) weitgehend auf "Gothic 2 - Die Nacht des Raben" konzentriert. Version 1.0 sollte aber auch mit dem Vorgänger "Gothic" wie auch dem überwiegenden Teil (hoffentlich allen?) Erweiterungen kompatibel sein.

Die Kompatibilität mit anderen Ninja/Union Plugins ist wahrscheinlich, wenn auch nicht garantiert. Insbesondere Plugins, welche die Map erweitern, sollten auf Zusammenarbeit mit dem vorliegenden Plugin geprüft werden.

## Minimap

Das Plugin unterstützt zwei Arten der Minimap.

**Explorative Minimap:**

| ![Explorative Minimap, nur Kompass](docs/img/IMG01a_ExpMinimap.png) | ![Explorative Minimap](docs/img/IMG01b_ExpMinimap.png) |
|:---:|:---:|
| *Explorative Minimap, nur Kompass* | *Explorative Minimap* |

In der Standardansicht entspricht sie einem klassischen Streifenkompass, der per Knopfdruck um eine nach vorne ausgerichtete Minimap erweitert werden kann. Diese Minimap zeigt nur die wichtigsten Informationen im unmittelbaren Nahbereich.

**Klassische Minimap:**

Vollständig konfigurierbare Minimap, die eine Vielzahl an Informationen über die nahe Umgebung des Spielers anzeigt.

| ![Klassische Minimap, Nahansicht (Terraingrafik)](docs/img/IMG02a_ClassicMinimap.png) | ![Klassische Minimap, Weitansicht](docs/img/IMG02b_ClassicMinimap.png) |
|:---:|:---:|
| *Klassische Minimap, Nahansicht (Terraingrafik)* | *Klassische Minimap, Weitansicht* |

In den Optionen sind zahlreiche Einstellungen zur Minimap vorhanden. Es ist empfehlenswert, mit diesen Einstellungen so weit herumzuspielen, bis man die Ansicht gefunden hat, die das eigene Spiel am besten unterstützt.

Die Explorative Minimap richtet sich eher an Spieler, die nur wenig Hilfe erhalten möchten.

Die Klassische Minimap richtet sich an Spieler, die dieses Feature von modernen Spielen gewohnt sind und mehr Infos über ihre Umgebung erhalten möchten.

<p align="center">
  <img src="docs/img/IMG06_Enemy.png" width="700" alt="Klassische Minimap mit Gegnern (Kartengrafik)"><br>
  <em>Klassische Minimap mit Gegnern (Kartengrafik)</em>
</p>

Die Klassische Minimap unterstützt eine Nah- und eine Weitansicht. Die Nahansicht kann so konfiguriert werden, dass die Anzeige anhand folgender Daten erfolgt:

- Kartengrafik: Als Hintergrund der Minimap wird die Grafik der Karte verwendet. Dies hat zur Folge, dass die Grafik sehr verpixelt aussehen kann, da der Kartenbereich auf den aktuell sichtbaren Nahbereich gestretcht wird. Abhilfe kann hier eine hochskalierte Kartengrafik schaffen. Außerdem ist es möglich, über externe Community Tools diese Kartengrafiken aus den Spieldaten zu extrahieren und selbst (z.B. über Upscayl) hochzuskalieren. Nähere Informationen hierzu sind unter [HD Karten](#hd-karten) zu finden.

  Mit dieser Option steht die Minimap nur zur Verfügung, wenn der Spieler im Besitz der Karte für das aktuelle Gebiet ist.

  Es ist zu beachten, dass die Kartengrafik nicht immer akkurat zur aktuellen Weltposition des Spielers sein kann und manchmal um einige Meter versetzt ist. Das ist KEIN Fehler des Plugins, sondern ein Genauigkeitsproblem der originalen Karte. Eine manuelle Korrektur des Versatzes ist möglich, widerspricht aber der Idee des Plugins, grundsätzlich alle Erweiterungen "out of the box" zu unterstützen.

  Da die Minimapgrafik der Kartengrafik entspricht, werden somit auch keine besonderen Bereiche wie Höhlen oder Hausinnenbereiche gesondert berücksichtigt.

- Terraingrafik: Das Spiel wertet zur Laufzeit die Weltdaten der Umgebung aus und generiert daraus die Minimapgrafik. Die Anzeige ist sehr genau und kann auch eine sinnvolle Anzeige in besonderen Gebieten wie Höhlen ermöglichen. Kleinere Ungenauigkeiten sind zu erwarten, wenn ein Bereich stärkere Höhenunterschiede hat.

  Die Terraingrafik ist die von mir persönlich bevorzugte Quelle für die Minimap.

  Zu beachten ist, dass die Weitansicht immer in Kartengrafik dargestellt wird.

Anmerkung: Eine Kombination aus beiden Datenquellen wäre sicherlich schön, leider scheitert das aufgrund der Ungenauigkeiten der Originalkarten zu häufig.

## HD Karten

Das Hinzufügen hochskalierter Karten-Grafiken ist optional! Die folgenden Schritte sind nur erforderlich, wenn HD Karten ausdrücklich erwünscht sind. Aus meiner Sicht profitiert das Spiel von hochskalierten Grafiken, wer es aber lieber "klassisch" möchte kann diesen Punkt überspringen.

Die Extraktion der Karten-Grafiken erfolgt über Community Tools, eine Beschreibung ist leicht zu ergoogeln oder in der Community zu erfragen.

Damit das Plugin die hochskalierten Maps findet, müssen sie nach einem festen Schema benannt sein. `<Karte>` steht dabei für den Namen der Original-Karte, zum Beispiel MAP_NEWWORLD (Khorinis) oder MAP_ADDONWORLD (Jharkendar).

`NAVIGATIONMAP_MINI_<Karte>.TGA` – für die Minimaps. Empfohlen: 4096 × 4096 Pixel.

`NAVIGATIONMAP_HD_<Karte>.TGA` – für die große Karte (und als Rückfall für die Minimaps, falls es keine MINI-Datei gibt). Empfohlen: 2048 × 2048 Pixel.

Beispiel: `NAVIGATIONMAP_HD_MAP_NEWWORLD.TGA`

Die Dateien müssen in das Verzeichnis `[GOTHIC2]/_work/Data/Textures/_compiled` abgelegt werden. Liegt dort schon eine kompilierte `NAVIGATIONMAP_..._<Karte>-C.TEX` aus einem früheren Versuch, bitte löschen. Beim ersten Laden erstellt das Spiel die TEX-Datei neu, das kann einen Moment ruckeln.

Empfehlungen für das Upscaling: Die Kantenlänge muss eine Zweierpotenz sein (1024, 2048, 4096). 8192 × 8192 bringt das Spiel höchstwahrscheinlich zum Absturz. Transparente Ränder der Original-Karte sollten erhalten bleiben (TGA mit Alphakanal). Sollte es Probleme geben: Einfach die Dateien aus dem "_compiled" Verzeichnis löschen, sowohl die TGA als auch die TEX Dateien.

## Map Marker und Navigation

<p align="center">
  <img src="docs/img/IMG03a_Map.png" width="700" alt="Die Karte mit Markern"><br>
  <em>Die Karte mit Markern</em>
</p>

Das Plugin unterstützt pro Karte im Spiel einen (1) Navigationsmarker und bis zu sieben (7) Positionsmarker. Zusätzlich gibt es Marker für einen (1) NPC wie auch einen (1) Schloss/Schlüsselfundort.

<p align="center">
  <img src="docs/img/IMG03b_Map.png" width="700" alt="Marker-Menü auf der Karte"><br>
  <em>Marker-Menü auf der Karte</em>
</p>

Positionsmarker dienen dazu, eine bestimmte Position für später zu merken. Der Navigationsmarker wiederum dient dazu, von der aktuellen Position einen Pfad zum Ziel zu bestimmen.

Positionsmarker können überall auf der Map gesetzt werden. Grundsätzlich gilt, dass der Marker immer den Punkt an der Oberfläche markiert; ist an gleicher Position eine Höhle, wird diese nicht als Ziel akzeptiert. Für das Setzen eines unterirdischen Markers gibt es im Markermenü eine eigene Option.

Navigationsmarker können standardmäßig nur in Gebieten gesetzt werden, die der Spieler bereits besucht hat. Um die Navigation von Anfang an für alle Bereiche freizuschalten kann der "Erkundungsnebel" in den Optionen deaktiviert werden. Positionsmarker können in einen Navigationsmarker umgewandelt werden; das ist hilfreich, um die Navigation auch zu Zielen in Höhlen zu ermöglichen.

Die Navigation zum Ziel kann außerdem durch das Aktivieren des Licht-Navigators unterstützt werden. Dieser leitet den Spieler zum gewählten Navigationsziel und löst sich auf, sobald es erreicht ist.

<p align="center">
  <img src="docs/img/IMG04_Navigation.png" width="700" alt="Navigation mit Pfad"><br>
  <em>Navigation mit Pfad</em>
</p>

## NPC Suche

Das Plugin protokolliert sämtliche NPCs, mit denen der Spieler in unmittelbarer Nähe zu tun hat. Dabei ist es NICHT notwendig, mit diesen zu interagieren. Es wird daraufhin der Name und die Position (Ort) des NPC gespeichert. Über die Suche ist es jederzeit möglich, diesen auf der Karte anzuzeigen und zu markieren.

<p align="center">
  <img src="docs/img/IMG05_NPCSearch.png" width="700" alt="NPC Suche"><br>
  <em>NPC Suche</em>
</p>

Wichtig: Hierbei handelt es sich nicht um einen Live-Standort der NPCs! Sollte der NPC einem Tagesablauf nachgehen oder zwischenzeitlich von Monstern um die Ecke gebracht worden sein, "weiß" die NPC Suche das nicht. Ist der Spieler später an dem Ort, wo er den NPC vermutet, und trifft ihn nicht an, dann wird dies in der NPC Suche markiert; erst ein erneutes Aufeinandertreffen (tot oder lebendig) führt zu einem Update der gespeicherten Position des NPCs.

## Abgestuftes Hinweissystem / Schlüsselsystem

Das Plugin unterstützt den Spieler bei der Verfolgung von Quests, indem es zunächst ein eigenes QuestLog einfügt. In diesem werden sämtliche Quests im Spiel protokolliert und zusätzliche Informationen, wie beispielsweise der Questgeber, festgehalten.

<p align="center">
  <img src="docs/img/IMG07_Quests.png" width="700" alt="Das Quest-Fenster"><br>
  <em>Das Quest-Fenster</em>
</p>

Kern des Systems ist das Aktivieren verschiedener Hinweisstufen pro Quest. Jede Quest beginnt in der in den Optionen eingestellten Standardstufe (Default: 0, also keine Unterstützung). Der Spieler kann die Stufe erhöhen und schrittweise mehr Informationen zur laufenden Quest hinzuschalten. Das System kennt 3 Stufen:

- 1 ("Erinnerung"): Gibt Informationen, die der Spieler wissen "könnte". Dies bedeutet, dass manchmal, wenn der Spieler noch nicht genügend Informationen gesammelt oder die erforderlichen Orte nicht besucht hat, keine Hinweise angezeigt werden. Diese Stufe ist am wenigsten intrusiv und sehr nahe am Vanillaerlebnis.

- 2 ("Hinweis"): Die Informationen gehen über das gewöhnliche Erinnern hinaus und geben konkrete Hinweise, wo nach der Lösung zu suchen ist. Die Hinweise orientieren sich an den konkreten Orten, haben jedoch immer noch eine gewisse Unschärfe.

- 3 ("Lösung"): Das System gibt dem Spieler die genauen questrelevanten Orte.

Beispiel: Constantino möchte, dass der Spieler verschiedene Pflanzen für ihn sucht.

In Stufe 1 würde sich der Spieler erinnern, dass er auf dem Weg von Xardas' Turm bis zur Stadt an mehreren Wiesen vorbeigekommen ist, auf denen ein Teil der Pflanzen gewachsen ist. Diese Orte würde das System (mit einer kleinen Unschärfe) markieren.

In Stufe 2 würde der Spieler die Eingebung haben, dass sich die Pflanzen in seiner Umgebung befinden müssen und eine Idee haben, wo das sein könnte. Das System würde nahe Bereiche (und auch Händler) markieren, auch wenn der Spieler diese Orte noch nicht besucht hat. Der Suchbereich ist ebenfalls mit einer Unschärfe angegeben.

In Stufe 3 reden wir nicht mehr von erinnern oder von Intuition: Hier werden die konkreten Orte markiert. Keine Unschärfe, sondern nur der Zielmarker.

Auf der Minimap wird immer nur ein aktives Ziel angezeigt, auch wenn mehrere Ziele vorhanden sind. Um dies zu ändern kann über die Karte (!) das Questlog aufgerufen, die (verfolgte) Quest markiert und mit den entsprechenden Tasten das Ziel umgeschaltet werden. Für manche Questziele gibt es auch alternative Fundorte (z.B. Pflanzen); sollte ein Questziel beispielsweise blockiert oder in einem verschlossenen Bereich sein, kann so ein alternativer Fundort ausgewählt werden.

Zum Schlüsselsystem nur kurz: Schlösser, die der Spieler anklickt und für die es in der Welt einen Schlüssel gibt, werden in das Schlüssellog aufgenommen (über das Questlog erreichbar). Schlösser, die nur per Dietrich oder nach erfüllten Questbedingungen geöffnet werden, werden ignoriert. Außerdem werden Schlüssel, die sich nicht in der aktuellen "Welt" befinden (bzw. noch nicht erzeugt wurden) ebenfalls ignoriert.

## Grenzen des Hinweissystems

Da Gothic selbst keine Quest-Hinweise unterstützt, ist der Grad der Hilfe, die das Hinweissystem geben kann, immer auch abhängig davon, wie Quests im Spiel entworfen und implementiert wurden. Wird das Questziel beispielsweise (!) dynamisch anhand von Ereignissen im Spiel erst später erzeugt, kann es passieren, dass Marker erst später (oder auch gar nicht) erscheinen. Dies ist questabhängig und kein generelles Problem.

Beispiel: NPC A schickt den Spieler zu NPC B, um ein Paket zu holen. Das Hinweissystem zeigt selbst auf Stufe 3 kein Ziel an; das ist verwunderlich, da eine ganz ähnliche Quest zuvor einwandfrei Marker anzeigen konnte. Der Spieler zieht nun auf eigene Faust los, wie er dies immer getan hat, und läuft auf dem Weg in einen Hinterhalt. Erst wenn dieser ausgestanden ist erscheint plötzlich der Questmarker; das Ziel war demnach nicht mit dem Questgeber sondern dem Ereignis verbunden.

## Gamepads

Das Plugin hat eine vollständige Gamepad-Unterstützung, die auf dem Plugin zGamepad von Gratt aufbaut. Die Installation von zGamepad ist daher erforderlich, um das Plugin mit Gamepads zu spielen.

## Eingabe

| Funktion | Tastatur | Gamepad |
|---|---|---|
| Große Karte öffnen | `M` | Rechter Stick (Klick) + Steuerkreuz links |
| Quest Log öffnen | `J` | Rechter Stick (Klick) + Steuerkreuz rechts |
| Minimap umschalten | `STRG` + `K` | Rechter Stick (Klick) + Steuerkreuz oben |
| Navigationsmarker (Flagge) setzen | `STRG` + `1` | – |
| Positionsmarker setzen | `STRG` + `2` … `8` | – |
| Marker-Menü | `P` | `LT` |
| NPC-Suche | `N` | `LB` |
| Navigationslicht (bei gesetztem Navigationsmarker) | `L` | Rechter Stick (Klick) + Steuerkreuz unten |
| Questfenster (auf Karte) | `Q` | `BACK` |
| Hinweisstufe anheben | `E` halten | `LT` + Steuerkreuz rechts halten |

Weitere Hinweise zur Belegung sind in der Ingame-Hilfe enthalten. Außerdem enthält die Legende in jedem Menü alle zur Verfügung stehenden Eingabemöglichkeiten.

## Empfehlungen zur Nutzung

Gothic ist bekannt für sein klassisches ("Hardcore") Gameplay-Erlebnis. Das Plugin widerspricht SCHEINBAR diesem Grundsatz, indem es Features bietet, die den klassischen Ansatz erweitern.

Ziel während des Designs und der Entwicklung war, sowohl Gothic-Veteranen als auch -Neulingen ein Plugin zur Verfügung zu stellen, das beiden von Nutzen ist. Dort, wo es um die zentralen Erweiterungen "Minimap, Map Marker, Navigation und NPC Suche" geht, herrscht immer der Grundsatz, dass der Spieler nie mehr nutzen kann, als er ohnehin schon weiß: die NPC Suche nur für NPCs, die man gefunden hat; die Navigation nur für Gebiete, die man bereits besucht hat; die Minimap standardmäßig als einfache Kompass-Navigationshilfe; die Questhinweise im Standard auf "AUS". Der Spieler entscheidet selbst, ob und wo die Hilfe darüber hinausgeht, beispielsweise die "freie" Navigation durch das Deaktivieren des Erkundungsnebels oder das Erhöhen der Standardstufe für Hinweise bzw. das ausdrückliche Erhöhen aus Questebene.

Meine Empfehlung lautet daher: Hinweisstufen im Standard ausschalten und nur bei Bedarf schrittweise erhöhen. Minimap so einstellen, dass genau das Maß an Informationen angezeigt wird, das man benötigt. Erkundungsnebel aktivieren. Und bei Bedarf da etwas ändern, wo es notwendig ist.

## Community Beta / Zustand

Es handelt sich hierbei um eine Version, die noch nicht vollständig getestet ist.

Was jetzt schon in einem guten Zustand ist:

- Minimap/Kompass
- NPC Suche
- Map Marker und Navigation
- Stabilität

In Tests bisher erfolgreich, aber weitere Tests ausstehend:

- Hinweissystem (Gothic 2)
- Performance

Wenig getestet:

- Schlüssel/Schlosshinweissystem
- Story-Mods

Die Spieler sind herzlich eingeladen, die vorliegende Version zu verwenden. Aufgrund des Umfangs, den ausführliche Tests erfordern, ist es für eine einzelne Person kaum möglich, alle Eventualitäten, die auftreten können, abzudecken.

Ziel ist es daher, Feedback zu sammeln, wie sich das Plugin in konkreten Spielsituationen verhält. Insbesondere interessiert mich

- Wie verhält sich das Plugin in Erweiterungen/Mods?
- Werden sinnvolle Hinweise angezeigt?
- Funktioniert das Schlüsselsystem?

Hierfür hilfreiche Informationen:

- BetaLog (dieses muss zuvor in den Optionen aktiviert werden). Nach Möglichkeit nicht das gesamte Betalog aus mehreren Stunden Spielzeit, sondern nur den konkreten Fehler. Es handelt sich um eine Textdatei, die im Installationsverzeichnis abgelegt wird, du kannst sie vor dem Versenden prüfen.
- Den Ordner des Spielstands, mit dem sich der Fehler reproduzieren lässt
- Eine Beschreibung: Was tritt auf, was ist erwartet?
- Screenshots

Zu den Meldungen: Bitte nur Fehler, die als solche klar sind. Wie oben beschrieben hat beispielsweise das Hinweissystem seine Grenzen, wenn "mal" ein Hinweis fehlt, dann ist das (vermutlich) unvermeidbar.

## Danksagungen, verwendete Assets

Die russischen Texte wurden zunächst maschinell erstellt und schließlich von einer Muttersprachlerin gegengelesen. Es ist erwähnenswert, dass die Muttersprachlerin mit Gothic wenig anzufangen weiß und daher vermutlich einige Texte hölzerner klingen, als sie sollten.

Das Plugin baut auf zGamepad auf, wenn Gamepads verwendet werden. Danke an Gratt für das hervorragende Plugin!

Die Tastatur- und Gamepad-Symbole stammen von Xelu (Free Controller & Keyboard Prompts, CC0). Vielen Dank!

Einige Symbole, Rahmen und Klangeffekte sind selbst erstellt, teils mit KI-Unterstützung.

## Lizenz und Haftung

Inoffiziell: Wogus_QuestNavigationMap ist ein inoffizielles Fan-Plugin. Gothic und alle zugehörigen Namen, Welten und Inhalte gehören ihren jeweiligen Rechteinhabern. Das Plugin enthält keine Spieldateien.

**Lizenz:** © 2026 Wogus. Das Plugin ist und bleibt kostenlos.

Du darfst es

- kostenlos nutzen und weitergeben,
- in Mod-Sammlungen und Mod-Pakete aufnehmen,
- zusammen mit dem Spiel oder einer Erweiterung bündeln, auch in offiziellen Stores (GOG & Co.).

Bitte nicht:

- das Plugin **einzeln verkaufen** oder hinter eine Bezahlschranke stellen,
- es verändert weitergeben oder als eigenes Werk ausgeben.

Ein Link zurück auf GitHub und eine kurze Nachricht, wo es auftaucht, würden mich freuen – eine freundliche Bitte, keine Bedingung. Für alles andere: einfach fragen.

**Haftung:** Die Nutzung erfolgt auf eigenes Risiko. Das Plugin wird „wie besehen“ ohne jegliche Gewähr bereitgestellt, und ich hafte nicht für Schäden, die durch die Nutzung entstehen, auch nicht für verlorene Spielstände. Sichere deine Savegames, bevor du Plugins ausprobierst. Das gilt für jedes Plugin, nicht nur für dieses.

> THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
