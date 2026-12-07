=== Mobile First by Motion Media ===
Contributors:      wpmfs
Tags:              mobile, mobile-first, blocks, editor, gutenberg
Requires at least: 6.5
Tested up to:      7.0
Requires PHP:      7.4
Stable tag:        0.3.7
License:           GPLv2 or later
License URI:       https://www.gnu.org/licenses/gpl-2.0.html

Der Block-Editor öffnet in der Mobil-Vorschau, dazu ein paar mobil-native Blöcke. Übernimmt Theme-Styles, statt sie zu ersetzen.

== Description ==

Kein Page Builder und keine Block-Sammlung, sondern zwei gezielte Dinge, die Astra und Gutenberg nicht mitbringen:

1. **Mobile-First-Editing** — der Block-Editor öffnet in der Mobil-Vorschau und ist pro Nutzer auf „Desktop First" (WordPress-Standard) umschaltbar. Mobil ist die Voreinstellung, bis man sie ändert.
2. **Mobil-native Blöcke**, die es so nicht gibt — **Floating CTA** (klebrige Aktionsleiste im Daumenbereich), **Mobile Cards** (Swipe-Karten mobil, Grid am Desktop) und **Timeline** (seitwärts laufende Zeitleiste zum Durchwischen).

= Grundsatz =

Das Theme bestimmt das Aussehen, das Toolkit bringt das Mobile-First-Verhalten. Farben, Schriften und Größen kommen aus dem Theme beziehungsweise `theme.json` und werden in `--mmwpmfs-*`-Tokens übernommen, nicht ersetzt. Ein Wechsel des Themes ändert das Aussehen der Blöcke mit.

= Blöcke =

* `mm-wpmfs/floating-cta` — Aktionsleiste, die mobil im Daumenbereich klebt. Varianten Bar und Pill, Einblendung sofort oder nach Scroll-Schwelle, ausblendbar pro Gerät.
* `mm-wpmfs/cards` und `mm-wpmfs/card` — Karten, die mobil gewischt und am Desktop als Grid dargestellt werden. Spaltenzahl responsiv, Kartenstil und Schatten an Design-Tokens gebunden.
* `mm-wpmfs/timeline` und `mm-wpmfs/timeline-item` — Zeitleiste, die auf jeder Bildschirmbreite seitwärts läuft; nur die Zahl der sichtbaren Einträge wächst mit. Markierung als Punkt, Nummer oder gar nicht, rund oder eckig, Linie innerhalb oder oberhalb der Karten, drei Eintragsstile, wahlweise auf dem Handy untereinander.

= Editor-Bedienung =

Die Inspector-Tabs folgen dem vertrauten General/Style/Advanced-Modell. Style-Controls schreiben ausschließlich Token-Werte oder begrenzte Auswahlen — freie Hex-Farben und freie Pixelabstände sind bewusst ausgeschlossen, damit die Theme-Konsistenz erhalten bleibt.

= Barrierefreiheit und Performance =

Landmarks, sichtbare Fokus-Ringe und Touch-Ziele ab 48 Pixel sind eingebaut. Assets werden nur geladen, wenn ein Block auf der Seite vorkommt. Keine externen CDNs oder Fonts.

== Installation ==

1. ZIP über Plugins → Installieren → Plugin hochladen einspielen.
2. Aktivieren. Der Editor öffnet danach in der Mobil-Vorschau.
3. Unter „Mobile First" im Admin-Menü lässt sich das pro Nutzer umstellen.

Updates kommen automatisch über den Plugins-Bildschirm.

== Frequently Asked Questions ==

= Brauche ich Astra? =

Nein. Das Plugin liest Farben und Abstände aus `theme.json`; mit Astra sind zusätzlich dessen Presets abgedeckt. Ohne beides greifen dokumentierte Fallback-Werte.

= Überschreibt das Plugin mein Theme-Design? =

Nein. Es liest Theme-Werte und leitet daraus Komponenten-Tokens ab. Wo das Theme nichts vorgibt, greift ein Fallback.

= Kann ich die Blöcke ohne die anderen WPMFS-Plugins nutzen? =

Ja. Jedes Plugin der Familie läuft eigenständig. Ist dieses Toolkit aktiv, ordnen sich die Blöcke der anderen Produkte in dieselbe Kategorie ein.

== Changelog ==

= 0.3.7 =
* Timeline (vertikal): Anordnung „Abwechselnd“ – die Linie steht in der Mitte, die Einträge wechseln links und rechts. Auf Tablet und Desktop wählbar, auf dem Smartphone bleibt es einseitig.
* Timeline: Position des Datums „Neben der Linie“ – vertikal steht das Datum links der Linie auf Höhe der Überschrift, seitwärts über Markierung und Linie.
* Timeline (vertikal): Position des Bildes „Neben dem Text“ – das Bild steht links neben Überschrift und Text, sofern die Karte breit genug ist.
* Editor: Die Geräte-Umschalter sind schlichte Icons direkt neben der Beschriftung, wie bei Spectra und Astra.
* Bestehende Timelines sehen unverändert aus.

= 0.3.6 =
* Timeline: Neue Darstellung „Vertikal“ (von oben nach unten), pro Gerät wählbar neben „Seitwärts“. Die bisherige Einstellung „Auf dem Handy untereinander“ wird übernommen.
* Timeline: Seitenverhältnis der Bilder einstellbar (Original, 16:9, 16:10, 3:2, 4:3, 1:1) und Skalierung „Formatfüllend“ oder „Einpassen“, damit Bilder nicht mehr abgeschnitten werden. Standard bleibt 16:10.

= 0.3.5 =
* Timeline: Die Eintragshöhe ist pro Gerät einstellbar — etwa auf dem Handy „Nach Inhalt“, auf dem Desktop „Gleich hoch“. Bestehende Timelines behalten ihren Wert.

= 0.3.4 =
* Timeline: Der Stil-Tab ist aufgeräumt — sechs aufklappbare Bereiche (Karten, Linie und Markierungen, Typografie, Bild, Navigation, Abstände), die Farben stehen beim jeweiligen Element.
* Timeline: Schriftgröße für Datum, Überschrift und Text pro Gerät, mit den Größen des Themes oder einem eigenen Wert. Ohne Einstellung bleibt die Theme-Größe.
* Behoben: Auf Seiten mit Smooth-Scroll-Skripten (etwa vom Hoster) ließ sich die Timeline mit Trackpad bzw. Shift + Mausrad nicht seitlich scrollen.
* Behoben: Unter dem Zeiger zur Markierung blieb je nach Fensterbreite eine Haarlinie.
* Editor: Reiter mit durchgehender Trennlinie wie in Astra/Spectra; Klapp-Pfeile wie bei den Core-Panels.

= 0.3.3 =
* Behoben: Der Zeiger zur Markierung hing bei der Linie über den Karten zur Hälfte über die Kartenecke. Mit Zeiger rücken Markierungen und Linie jetzt bündig mit dem Datum an die Inhaltskante der Karte; der Zeiger liegt vollständig auf der Karte.

= 0.3.2 =
* Timeline: Optionaler Zeiger zur Markierung — eine kleine Spitze an der Karte zeigt auf ihren Punkt, nach oben bei Linie über den Karten, nach links bei gestapelten Einträgen. Farbe frei wählbar.
* Timeline: Außenabstand des ganzen Moduls pro Gerät (oben/unten, links/rechts). Ohne Einstellung bleibt der Abstand des Themes.
* Behoben: Auf Seiten, deren Theme Listen und Absätze im Inhalt mit eigenen Abständen versieht (Astra), saßen die Pfeile zu hoch und der Text bekam zusätzlichen Abstand.
* Behoben: Rahmenfarben aus der Astra-Palette kamen auf der Website nicht an.

= 0.3.1 =
* Nach einem Update laden Browser und Caches jetzt die neuen Stylesheets der Blöcke. Bisher blieb deren Adresse gleich, und alte CSS-Dateien konnten bis zu 30 Tage weiter angezeigt werden — neue Einstellungen wie Ecken, Abstände oder Schatten schienen dann wirkungslos.
* Timeline: Die Leiste lässt sich mit gedrückter Maustaste ziehen, wie auf dem Handy wischen. Beim Loslassen rastet sie am nächsten Eintrag ein; ein Ziehen löst keinen Link aus.

= 0.3.0 =
* Timeline: Der Stil-Tab bekommt Regler wie in Gutenberg und Spectra, je Gerät einstellbar und vom Handy aufwärts vererbt — Bildecken, Innenabstand, Rahmen, Radius und Schatten der Box sowie der Abstand zwischen den Einträgen. Ohne Einstellung gelten die globalen Werte aus Astra.
* Navigation: Position pro Gerät (unten links, mittig oder rechts, seitlich mittig oder auf Höhe der Markierungen), Größe S/M/L pro Gerät, Stil Gefüllt/Umriss/Nur Pfeil, Form Rund/Abgerundet/Eckig und eigene Farben. Die Standardfarben kommen aus Astra; die Tippfläche bleibt auch bei kleinen Pfeilen 48px groß.
* Endlos-Lauf zurück zum Anfang und automatisches Weiterlaufen mit Pause-Knopf, das bei Maus oder Fokus auf der Zeitleiste anhält.
* Linie und Markierungen sind einfärbbar, optional mit Fortschritt beim Scrollen: Was ins Bild kommt, nimmt die aktive Farbe an.
* Farben für Box-Hintergrund, Datum, Überschrift und Text.
* Editor: eigener Knopf „+ Eintrag hinzufügen“ unter der Leiste, Vorschau folgt dem gewählten Gerät, Gerätesymbole stellen die Vorschau um, Blocktitel und -beschreibungen auf Deutsch.
* Einträge sind immer gleich breit, auch mit breitem Bild oder viel Innenabstand.
* Hinweis: Die Pfeile bestehender Timelines erscheinen jetzt in der Astra-Primärfarbe statt grau-weiß.

= 0.2.0 =
* Neuer Block „Timeline": eine seitwärts laufende Zeitleiste. Auf dem Handy wischt man von Eintrag zu Eintrag, auf größeren Bildschirmen stehen mehrere nebeneinander — die Leserichtung bleibt dabei immer waagerecht, weil sie die Chronologie trägt.
* Jeder Eintrag bringt Datum, Überschrift, Text sowie wahlweise Bild und Link mit. Das angezeigte Datum und das maschinenlesbare sind getrennt, damit „Frühjahr 2019" möglich bleibt, ohne das Datum für Suchmaschinen zu verlieren.
* Zur Wahl stehen Punkte, fortlaufende Nummern oder gar keine Markierung, rund oder eckig, dazu drei Eintragsstile und eine Variante, die auf dem Handy untereinander statt nebeneinander läuft.
* Die Linie kann innerhalb der Karte verlaufen oder oberhalb davon — bei der zweiten Variante stehen Markierung und Linie frei über den Karten. Sie liegt dabei immer hinter den Markierungen. Untereinander gestapelt läuft sie stets neben den Karten, weil sie sonst deren Ränder kreuzen müsste, um zur nächsten Markierung zu kommen.
* Die Eintragshöhe richtet sich wahlweise nach dem eigenen Inhalt oder nach dem längsten Eintrag. Voreingestellt ist der eigene Inhalt: sonst erbt jeder Eintrag die Höhe des längsten der ganzen Leiste, und auf dem Handy, wo nur ein Eintrag im Bild steht, bleibt darunter viel leere Fläche.

= 0.1.3 =
* Die Update-Prüfung schreibt keine Fehlermeldung mehr ins Debug-Log, wenn sie eine Datei abfragt, die es im Auslieferungs-Repository absichtlich nicht gibt. Diese Zeilen sahen wie ein Fehler aus, waren aber erwartet.
* Der geteilte Update-Code trägt wieder eine neue Versionsnummer, weil sich sein Verhalten geändert hat. Ohne das würde in einer Installation mit mehreren Plugins der Familie die älteste Kopie gewinnen und die Korrektur wäre wirkungslos.

= 0.1.2 =
* Plugin-Symbol und -Banner werden jetzt an WordPress gemeldet und erscheinen in der Plugin-Liste und im „Details ansehen"-Dialog. Vorläufige Grafiken, bis endgültiges Material vorliegt.
* Der geteilte Update-Code trägt eine neue Versionsnummer. Ohne sie hätte die älteste installierte Kopie das Verhalten aller Plugins der Familie bestimmt.

= 0.1.1 =
* Der Hinweis auf ein unvollständiges Paket wird nicht mehr über die Textdomain des Core übersetzt. Die Datei liegt in allen Plugins der Familie, eine feste Domain wäre dort die falsche gewesen.

= 0.1.0 =
* Erste Fassung: Mobile-First-Editor-Umschalter, Theme-Token-Bridge, Blöcke Floating CTA und Mobile Cards.
* Editor-UX auf General/Style/Advanced umgestellt, Style-Controls an Tokens gebunden.
* Block-Kategorie „Mobile First" wird nur noch einmal registriert, auch wenn weitere WPMFS-Plugins aktiv sind.
* Fehlender Build wird im Debug-Betrieb als Hinweis gemeldet, statt Blöcke stillschweigend wegzulassen.

== Upgrade Notice ==

= 0.1.3 =
Wartungsrelease. Kein Handlungsbedarf.

= 0.1.2 =
Bringt Symbole und Banner mit. Damit sie überall greifen, sollten alle Plugins der Familie aktualisiert werden.

= 0.1.1 =
Wartungsrelease. Kein Handlungsbedarf.

= 0.1.0 =
Erste Fassung.
