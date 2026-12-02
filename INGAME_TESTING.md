# Ingame Testing – PaTiSuite

World of Warcraft: Forever
Interface: 16001

Diese Datei dokumentiert ausschließlich Tests im echten WoW-Client.

Automatisierte Tests, CI und Code Review zählen NICHT als Ingame-Verifikation.
Regeln und Eintragen von Ergebnissen: [PaTiAdmin/docs/TESTING.md](https://github.com/patpaskoch/PaTiAdmin/blob/main/docs/TESTING.md#in-game-test-files).

## Legende

- [ ] offen / noch nicht bestätigt
- [x] vom Owner im echten Client bestätigt
- ❌ FAIL = im echten Client fehlgeschlagen
- 🔧 FIX IMPLEMENTED = Codefix vorhanden, Retest noch offen
- ✅ VERIFIED = erfolgreich im echten Client bestätigt
- MANUAL RETEST REQUIRED = erneuter Test notwendig

## Installation / Laden

- [x] PT-SUITE-001 Fresh Install aus dem Release-ZIP: genau ein Ordner `PaTiSuite/`, Addon lädt allein
  - ✅ VERIFIED 2026-11-08
  - Owner: installiert, lädt und funktioniert, kein Fehler.
- [x] PT-SUITE-002 PaTiSuite erscheint in der AddOn-Liste mit Beschreibung
  - ✅ VERIFIED 2026-11-08
  - Owner: steht mit Beschreibung in der AddOn-Liste.
- [x] PT-SUITE-003 Icon (Zahnrad-Emblem) in der AddOn-Liste korrekt, keine weiße oder fehlende Textur
  - ✅ VERIFIED 2026-10-02
  - Owner: die Icons erscheinen im Spiel in der AddOn-Liste korrekt.
- [x] PT-SUITE-004 Login ohne Lua-Fehler
  - ✅ VERIFIED 2026-11-08
  - Owner: Login ohne Lua-Fehler.
- [x] PT-SUITE-005 `/reload` ohne Lua-Fehler
  - ✅ VERIFIED 2026-11-08
  - Owner: `/reload` ohne Lua-Fehler.

## Grundfunktion / Fenster

- [x] PT-SUITE-010 `/psuite` blendet das Steuerfenster ein und aus
  - ✅ VERIFIED 2026-11-08
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-SUITE-011 `/patisuite` funktioniert genauso
  - ✅ VERIFIED 2026-11-08
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-SUITE-012 `/psuite show` und `/psuite hide`
  - ✅ VERIFIED 2026-11-08
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-SUITE-013 Fenster am Header verschieben (entsperrt)
  - ✅ VERIFIED 2026-11-08
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-SUITE-014 Position bleibt nach `/reload`
  - ✅ VERIFIED 2026-11-08
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-SUITE-015 Lock/Unlock (••• und `/psuite lock` / `unlock`): gesperrt nicht verschiebbar
  - ✅ VERIFIED 2026-11-08
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-SUITE-016 ••• → Position zurücksetzen bzw. `/psuite reset`
  - ✅ VERIFIED 2026-11-08
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-SUITE-017 Einstellungen öffnen (`/psuite settings` und •••): Sprache, Größe, Sperren, Deckkraft
  - ✅ VERIFIED 2026-11-08
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-SUITE-018 Größe (Scale) wirkt sofort
  - ✅ VERIFIED 2026-11-08
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-SUITE-019 Panel-Deckkraft 30–100 %: nur der Hintergrund ändert sich, Header und Texte bleiben lesbar
  - ✅ VERIFIED 2026-11-08
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-SUITE-020 Keine Einrast-Einstellung mehr, Fenster frei verschiebbar
  - ✅ VERIFIED 2026-11-08
  - Owner: auf der Testseite mit „Geht“ bestätigt.

## Fensterliste

- [x] PT-SUITE-030 Nur installierte und geladene PaTi-Addons erscheinen (getestet mit einem, zwei und allen zehn)
  - ✅ VERIFIED 2026-11-08
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- ~~PT-SUITE-031 Sichtbare Fenster werden als „Angezeigt“ erkannt~~
  - RETIRED 2026-10-02 – ausgeschriebener Status entfernt; Status nur noch per Farbpunkt (PT-SUITE-033).
- ~~PT-SUITE-032 Ausgeblendete Fenster werden als „Ausgeblendet“ erkannt (auch nach `/pt hide`)~~
  - RETIRED 2026-10-02 – ausgeschriebener Status entfernt; Status nur noch per Farbpunkt (PT-SUITE-034).
- [x] PT-SUITE-033 Sichtbares Fenster: grüner Punkt, Name hell, kein „Angezeigt“-Text
  - ✅ VERIFIED 2026-11-08
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-SUITE-034 Ausgeblendetes Fenster: grauer Punkt, Name grau, kein „Ausgeblendet“-Text — auch wenn es im Addon
  selbst (z. B. `/pt hide`) ausgeblendet wurde
  - ✅ VERIFIED 2026-11-08
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-SUITE-035 Reihenfolge: Heal, Auras, Aggro (früher Tank), Rota, Group, Lead, Quest, Dungeon, Social, Alerts (nur die installierten)
  - ✅ VERIFIED 2026-11-08
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-SUITE-036 „Group“ (neue Gruppenübersicht) und „Lead“ (Marker, Ready Check) sind zwei getrennte Einträge;
  jeder blendet nur sein eigenes Fenster ein/aus
  - ✅ VERIFIED 2026-11-08
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-SUITE-037 Update von der alten Installation: war „Group“ (altes Marker-Addon) in PaTiSuite ausgeblendet, ist
  danach „Lead“ ausgeblendet und das neue „Group“ startet normal sichtbar
  - ✅ VERIFIED 2026-11-08
  - Owner: auf der Testseite mit „Geht“ bestätigt.

## Show / Hide

- [x] PT-SUITE-040 Klick auf eine Zeile blendet ein einzelnes ausgeblendetes Fenster ein
  - ✅ VERIFIED 2026-09-30
- [x] PT-SUITE-041 Klick auf eine Zeile blendet ein einzelnes sichtbares Fenster aus
  - ✅ VERIFIED 2026-09-30
- ~~PT-SUITE-042 „Alle anzeigen“ blendet alle PaTi-Fenster ein~~
  - ✅ VERIFIED 2026-09-30
  - RETIRED 2026-09-30 – die zwei Buttons wurden durch einen dynamischen Button ersetzt (PT-SUITE-048).
- ~~PT-SUITE-043 „Alle ausblenden“ blendet alle PaTi-Fenster aus, das Steuerfenster selbst bleibt sichtbar~~
  - ✅ VERIFIED 2026-09-30
  - RETIRED 2026-09-30 – ersetzt durch PT-SUITE-048.
- [x] PT-SUITE-044 `/psuite showall` und `/psuite hideall` wie die Buttons
  - ✅ VERIFIED 2026-11-08
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-SUITE-045 Im Kampf „Alle ausblenden“ (Button oder `/psuite hideall`): Heal, Auras, Rota, Lead bleiben und werden genannt
  („Heal: im Kampf nicht möglich“), Aggro/Quest/Dungeon/Alerts werden ausgeblendet
  - ✅ VERIFIED 2026-11-08
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-SUITE-046 Im Kampf Klick auf die Heal-, Auras-, Rota- oder Lead-Zeile ändert nichts und nennt den Grund (Group geht auch im Kampf)
  - ✅ VERIFIED 2026-11-08
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-SUITE-047 Ohne PaTiSuite verhalten sich alle anderen Addons unverändert
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-048 Ein Button für alle: sind alle Fenster sichtbar, heißt er „Alle ausblenden“ und blendet alle aus
  (das Steuerfenster bleibt); ist mindestens eines ausgeblendet, heißt er „Alle einblenden“ und blendet alle ein;
  die Beschriftung wechselt nach jedem Klick und nach einzelnem Ein-/Ausblenden
  - Owner 2026-10-02 (Teilbefund): „Alle ausblenden“ blendet alle Fenster korrekt aus; Rest offen.
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-049 Einzelnes Ein-/Ausblenden (PT-SUITE-040/041) funktioniert nach dem Umbau weiter
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“

## UI

- [x] PT-SUITE-050 Hover über einer Zeile: Hintergrund dunkler, Text hell und lesbar
  - ❌ FAIL 2026-09-30
  - Hover-Fläche verdeckte den Text (unlesbar).
  - 🔧 FIX IMPLEMENTED 2026-09-30
  - Hover-Fläche liegt jetzt hinter dem Text.
  - ✅ VERIFIED 2026-09-30
  - Retest: Lesbarkeit und Farben passen.
- ~~PT-SUITE-051 Angezeigtes Fenster: grüner Punkt und „Angezeigt“~~
  - ✅ VERIFIED 2026-09-30
  - RETIRED 2026-10-02 – ausgeschriebener Status entfernt; Status nur noch per Farbpunkt (PT-SUITE-033).
- ~~PT-SUITE-052 Ausgeblendetes Fenster: grauer Punkt und „Ausgeblendet“, Name grau~~
  - ✅ VERIFIED 2026-09-30
  - RETIRED 2026-10-02 – ausgeschriebener Status entfernt; Status nur noch per Farbpunkt (PT-SUITE-034).
- [x] PT-SUITE-053 Tooltip der Zeile lesbar: Addon-Name und „Klicken, um dieses Fenster auszublenden/anzuzeigen.“
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-054 Hover nach dem Umbau (kompakte Einträge) weiterhin lesbar, vertikal und horizontal
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“

## Vertikal (Standard)

- [x] PT-SUITE-100 Kompakte vertikale Darstellung, deutlich schmaler als vorher, kein leerer Platz rechts
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-101 Alle installierten Addons sichtbar, je Punkt + kurzer Name, keine abgeschnittenen Namen
  - ✅ VERIFIED 2026-11-15
  - Owner: auf der Ingame-Testseite als „Geht“ abgehakt.
- [x] PT-SUITE-102 Klick auf einen Eintrag (ganze Zeile) blendet genau dieses Fenster ein bzw. aus
  - ✅ VERIFIED 2026-11-15
  - Owner: auf der Ingame-Testseite als „Geht“ abgehakt.
- [x] PT-SUITE-103 Der „Alle“-Button passt ins Fenster und funktioniert (PT-SUITE-048)
  - ✅ VERIFIED 2026-11-15
  - Owner: auf der Ingame-Testseite als „Geht“ abgehakt.

## Horizontal

- [x] PT-SUITE-110 Einstellungen → Darstellung → Layout „Horizontal“: wirkt sofort, ohne `/reload`
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-111 Einträge stehen nebeneinander, jeder nur so breit wie Punkt + Name, keine Überlappung
  - Owner 2026-10-02 (Teilbefund): die Addons stehen horizontal schön inline; Rest offen.
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-112 Jeder Eintrag einzeln anklickbar, blendet genau sein Fenster ein/aus
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-113 Statusfarben (grün/grau), Hover und Tooltip wie vertikal
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-114 Keine abgeschnittenen Namen; Fenster breiter und niedriger als vertikal
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-115 „Alle“-Button funktioniert horizontal
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-116 Zurück auf „Vertikal“: wirkt sofort, Position springt nicht unnötig
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-117 Horizontal: alle Addons und der Button „Alle ausblenden/einblenden“ in einer Reihe, Button am
  Ende, vollständig lesbar, Klick funktioniert; nach dem Klick (andere Beschriftung) bleibt die Reihe sauber
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-118 deDE und enUS: keine Überlappung; Größe 0,8 / 1,0 / 1,25 sinnvoll
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-119 Kleine Bildschirmbreite oder große Skalierung: die Reihe bricht sauber um (Button wandert mit),
  nichts ragt aus dem Bildschirm
  - ✅ VERIFIED 2026-11-21
  - Owner: auf der Testseite mit „Geht“ bestätigt.

## Layout-Persistenz

- [x] PT-SUITE-120 Horizontal einstellen → `/reload` → bleibt horizontal
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-121 Vertikal einstellen → `/reload` → bleibt vertikal
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-122 Update von einer alten Version: Sprache, Größe, Sperre, Deckkraft und Position bleiben, Layout ist
  vertikal und ausgeklappt
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“

## Collapse

- ~~PT-SUITE-125 ••• → „Einklappen“: nur der Header bleibt, keine Einträge, kein Button, kein Hinweis~~
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
  - RETIRED 2026-11-29 – Owner: Einklappen/Ausklappen nicht mehr im •••-Menü, nur über den Pfeil oben rechts (seit 2026-11-25); geprüft durch PT-SUITE-170
- ~~PT-SUITE-126 ••• → „Ausklappen“: Inhalt wieder sichtbar~~
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
  - RETIRED 2026-11-29 – Owner: Einklappen/Ausklappen nicht mehr im •••-Menü, nur über den Pfeil oben rechts (seit 2026-11-25); geprüft durch PT-SUITE-170
- [x] PT-SUITE-127 Eingeklappter Zustand bleibt nach `/reload`
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-128 Collapse funktioniert vertikal und horizontal, auch im Kampf ohne Fehler
  - ✅ VERIFIED 2026-11-15
  - Owner: auf der Ingame-Testseite als „Geht“ abgehakt.

## Sichtbarkeit über /reload

- [x] PT-SUITE-130 „Alle ausblenden“ → `/reload` → alle bleiben ausgeblendet, PaTiSuite selbst bleibt sichtbar
  und bedienbar
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-131 „Alle einblenden“ → `/reload` → alle bleiben sichtbar
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-132 Ein einzelnes Addon über PaTiSuite ausblenden → `/reload` → bleibt ausgeblendet
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-133 Mischzustand (z. B. Heal aus, Aggro an, Quest aus) → `/reload` → derselbe Mischzustand
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-134 Im Kampf „Alle ausblenden“: Heal/Auras/Rota/Lead bleiben (Hinweis) → nach dem Kampf `/reload` →
  Heal/Auras/Rota/Lead sind nicht als ausgeblendet gespeichert, die anderen schon
  - ✅ VERIFIED 2026-11-15
  - Owner: auf der Ingame-Testseite als „Geht“ abgehakt.
- [x] PT-SUITE-135 Ein Fenster, das nur im Addon selbst ausgeblendet wurde (z. B. `/pt hide`), wird nicht
  gespeichert: nach `/reload` startet es wie das Addon es startet
  - ✅ VERIFIED 2026-11-15
  - Owner: auf der Ingame-Testseite als „Geht“ abgehakt.
- [x] PT-SUITE-136 „Standard wiederherstellen“ vergisst die gespeicherte Sichtbarkeit: nach `/reload` starten alle
  Fenster wieder wie ihr Addon sie startet
  - ✅ VERIFIED 2026-11-15
  - Owner: auf der Ingame-Testseite als „Geht“ abgehakt.

## Tooltips (PaTiShared)

- [x] PT-SUITE-140 Steuerfenster in der linken Bildschirmhälfte: Tooltip einer Zeile steht rechts daneben, der
  Punkt und der Name bleiben sichtbar
  - ✅ VERIFIED 2026-11-15
  - Owner: auf der Ingame-Testseite als „Geht“ abgehakt.
- [x] PT-SUITE-141 Steuerfenster in der rechten Hälfte: Tooltip steht links daneben
  - ✅ VERIFIED 2026-11-15
  - Owner: auf der Ingame-Testseite als „Geht“ abgehakt.
- [x] PT-SUITE-142 ••• -Button: Tooltip neben dem Button, Menü öffnet weiter; Klick und Hover auf Zeilen unverändert
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-143 Tooltip am oberen/unteren Bildschirmrand bleibt vollständig sichtbar; kein Lua-Fehler
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“

## Fenster-Header (PaTiShared)

- [x] PT-SUITE-150 Titel in mehreren Fenstern (z. B. Heal, Auras, Aggro, Suite): sichtbar und lesbar, aber deutlich
  ruhiger als vorher (kleiner, grau, leicht transparent)
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-151 Gameplay-Inhalte unverändert kräftig: Lebensbalken, Warnungen, Aura-Texte, Aggro-Zeilen
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-152 Einstellungsfenster (Modals): Titel normal hell, nicht ausgegraut
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-153 ••• ist ruhig, beim Hover voll sichtbar und bedienbar; TEST-Badge im Test Mode gut sichtbar
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-154 Im Kampf am Header verschieben: Aggro, Group, Quest, Dungeon, Social, Alerts und Suite lassen sich ziehen,
  Heal, Auras, Rota und Lead nicht (Secure-Buttons); kein Lua-Fehler, kein `ADDON_ACTION_BLOCKED`; gesperrte Fenster nie
  - ✅ VERIFIED 2026-11-15
  - Owner: auf der Ingame-Testseite als „Geht“ abgehakt.
- [x] PT-SUITE-906 Sperren/Entsperren (••• Menü, `/… lock` / `unlock`, Einstellungen): im Chat „<Addon>: Fenster
  gesperrt.“ bzw. „Fenster entsperrt: am Kopf verschieben.“ — genau eine Zeile pro Wechsel, nichts beim Login oder
  `/reload` (gilt für alle PaTi-Addons)
  - Owner 2026-11-07: beim Sperren/Entsperren soll eine Nachricht im Chat kommen
  - 🔧 FIX IMPLEMENTED 2026-11-07
  - MANUAL RETEST REQUIRED
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“

## Themes (alle Fenster)

- [x] PT-SUITE-160 Default: alle PaTi-Fenster sehen aus wie vor den Themes (Farben, Rahmen, Hover, Akzent-Blau)
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-161 Einstellungen → Fenster → Theme „WoForever“ in einem Addon: warmes Braun, Gold-/Bronzerahmen, gut lesbar;
  gleiche Größen und Positionen wie Default
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-162 Theme „Dracula“: dunkel, Lila-Akzent, rosa Hover-Rahmen, Mana cyan; Warnung/Gefahr/Erfolg klar
  unterscheidbar; gleiche Geometrie
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-163 Theme bleibt pro Addon nach `/reload` und Relog; „Standard wiederherstellen“ setzt es auf Default
  - ✅ VERIFIED 2026-10-04
  - Owner: das gewählte Theme bleibt nach `/reload` erhalten.
- [x] PT-SUITE-164 PaTiSuite → Einstellungen → Theme: alle geladenen PaTi-Fenster wechseln gemeinsam; jedes behält das Theme
  nach `/reload` (jedes Addon speichert es selbst)
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-165 Theme-Wechsel betrifft auch Menüs, Einstellungsfenster, Tooltips-Farben, Buttons (Hover, gesperrt),
  Checkboxen und das TEST-Badge; keine Fläche bleibt in der alten Farbe
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-166 Theme-Wechsel im Kampf: kein Lua-Fehler, kein `ADDON_ACTION_BLOCKED`; Secure-Fenster (Heal, Auras, Rota,
  Lead) funktionieren danach unverändert
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-167 Live-Themewechsel: das Theme lässt sich im echten Client wechseln, die sichtbare PaTi-UI übernimmt
  die neue Darstellung sofort
  - ✅ VERIFIED 2026-10-03
  - Owner: „Theme funktioniert sehr gut, der Wechsel funktioniert.“ (Nicht daraus abgeleitet: Persistenz nach
    `/reload`/Relog, Wechsel im Kampf, jede Farbe jedes Controls, alle Themes im Detail — PT-SUITE-160–166 bleiben offen.)
- [x] PT-SUITE-168 PaTiSuite → „Standard wiederherstellen“: alle geladenen PaTi-Fenster wechseln auf Default (nicht nur
  PaTiSuite); jedes Addon behält Default nach `/reload`
  - ✅ VERIFIED 2026-10-04
  - Owner: „Standard wiederherstellen“ in PaTiSuite setzt alle PaTi-Fenster auf Default.
- [x] PT-SUITE-169 Theme „Soft Fantasy“ (2026-10-19): in PaTiSuite und in den Einstellungen jedes Addons wählbar; alle
  Fenster werden ruhig schiefer-blau mit lavendelfarbenem Akzent, alles lesbar; bleibt nach `/reload` erhalten
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“

## SavedVariables

- [x] PT-SUITE-060 Einstellungen (Sprache, Größe, Sperre, Deckkraft) bleiben nach `/reload`
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-061 Einstellungen bleiben nach Relog
  - ✅ VERIFIED 2026-11-10
  - Owner: 5 Spielsitzungen mit wiederholtem Einloggen, keine Auffälligkeiten
- [x] PT-SUITE-062 „Standard wiederherstellen“ setzt die Einstellungen zurück
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“

## Sprachen

- [x] PT-SUITE-070 deDE: alle Texte deutsch
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-071 Sprache enUS in den Einstellungen: nach `/reload` englisch
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-072 zhCN/zhTW/koKR: Englisch als Rückfall, keine Schlüsselnamen oder Kästchen
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-073 Keine abgeschnittenen wichtigen Texte (deDE)
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“

## Combat / Sicherheit

- [x] PT-SUITE-080 Kein Lua-Fehler bei Benutzung im Kampf
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-081 Keine `ADDON_ACTION_BLOCKED` / `ADDON_ACTION_FORBIDDEN`
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-082 `taint.log` (`/console taintLog 1`) ohne PaTiSuite-Eintrag
  - ✅ VERIFIED 2026-11-21
  - Owner: auf der Testseite mit „Geht“ bestätigt.

## Combined

- [x] PT-SUITE-090 Zusammen mit allen PaTi-Addons geladen: kein Lua-Fehler
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-091 Keine Slash-Command-Kollision: `/psuite` antwortet nur PaTiSuite
  - ✅ VERIFIED 2026-11-08
  - Owner: /patitest 2× grün in-game (vor und nach /reload, 42 ok, 0 Fehler; 7 PaTi-Addons installiert)
- [x] PT-SUITE-092 Eigene Einstellungen speichern nur PaTiSuite-Werte
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“

## Entfernt

- ~~PT-SUITE-900 Fenster rasten beim Verschieben an anderen PaTi-Fenstern ein~~
  - ❌ FAIL 2026-09-30 – Einrasten funktionierte nicht.
  - RETIRED 2026-09-30 – Feature entfernt (PaTiShared).
- [x] PT-SUITE-901 Runde Ecken (PaTiShared): alle PaTi-Fenster, Knöpfe, Listen, Einstellungen und Badges haben leicht
  abgerundete Ecken; keine eckigen Reste (z. B. am Fensterkopf), Ränder sauber in allen drei Themes und bei
  niedriger Panel-Deckkraft; Klick und Hover unverändert
  - 🔧 FIX IMPLEMENTED 2026-10-07 (Owner-Wunsch: Ecken 2–4 px runden)
  - MANUAL RETEST REQUIRED
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-902 Einstellungen aller Addons: Abschnitte (z. B. Allgemein, Beobachten, Darstellung, Fenster) klar getrennt —
  Abstand, dünne Trennlinie, Überschrift in Akzentfarbe; nichts überlappt, Fenster passt auf den Bildschirm (sonst
  verschiebbar)
  - 🔧 FIX IMPLEMENTED 2026-10-07 (Owner-Wunsch: Abschnitte klarer trennen, in allen Addons)
  - MANUAL RETEST REQUIRED
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-SUITE-903 Einstellungen aller Addons: oben rechts neben dem X ein Schalter „Testmodus“ (nur bei Addons mit Testmodus;
  schaltet wie `/… test`, im Kampf wie dort gesperrt); unten Abschnitt „Befehle“ mit allen /-Befehlen und kurzer
  Erklärung; Fenster weiter an der Titelleiste verschiebbar
  - 🔧 FIX IMPLEMENTED 2026-10-07 (Owner-Wunsch: Testmodus und Befehle in den Einstellungen)
  - MANUAL RETEST REQUIRED
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“

## Kopfzeile durchsichtig (2026-11-20)

- [x] PT-SUITE-904 In jedem PaTi-Addon unter Einstellungen → Fenster die neue Zeile „Deckkraft der Kopfzeile“
  (30–100 %): kleiner Wert → die Kopfzeile wird durchsichtiger, Titel und ••• bleiben gut lesbar; bleibt nach `/reload`;
  ohne Änderung sieht alles aus wie bisher (100 %); Theme wechseln behält die Einstellung; kein Lua-Fehler
  - ✅ VERIFIED 2026-11-10
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-SUITE-905 Kopfzeilen-Symbole (Owner 2026-11-20): mit der Maus über einem PaTi-Fenster erscheinen rechts in
  der Kopfzeile drei kleine, nicht bunte Symbole: Zahnrad (Menü), Pfeil/Chevron (einklappen; eingeklappt zeigt er nach
  oben) und X (ausblenden); Maus weg → wieder weg; Symbole sauber gezeichnet (Zahnrad, schräges X), in jedem Addon;
  PaTiHeal: der Mana-Knopf steht links daneben und wird nicht verdeckt; kein Lua-Fehler
  - Owner 2026-11-20: bunte Kreise gefielen nicht, der Mana-Knopf in PaTiHeal verschwand darunter → Symbole statt Kreise
  - ✅ VERIFIED 2026-11-21
  - Owner: auf der Testseite mit „Geht“ bestätigt.

## Menü ohne Einklappen (2026-11-25)
- [x] PT-SUITE-170 In jedem PaTi-Fenster auf ••• (Zahnrad) klicken: im Menü steht kein „Einklappen“/„Ausklappen“ mehr,
  alle anderen Einträge sind noch da. Der Pfeil oben in der Kopfzeile klappt das Fenster weiterhin ein und aus
  - ✅ VERIFIED 2026-11-29
  - Owner: auf der Testseite mit „Geht“ bestätigt.

## Neu-laden-Knopf (2026-11-29)
- [ ] PT-SUITE-171 Nach `/reload`: an der Minimap oben rechts ein kleiner runder Knopf mit Kreispfeil (unterhalb des PaTiFish-Knopfs, nichts überdeckt); Maus darüber: „Oberfläche neu laden (/reload)“ und der Hinweis zum Verschieben; ist das Symbol leer oder falsch, bitte Screenshot
- [ ] PT-SUITE-172 Linksklick auf den Neu-laden-Knopf: die Oberfläche lädt neu wie mit `/reload`; im Kampf: nichts passiert, im Chat „Neu laden ist im Kampf gesperrt.“
- [ ] PT-SUITE-173 Rechte Maustaste auf dem Knopf gedrückt halten und ziehen: er folgt der Maus und bleibt dort, auch nach `/reload`; Einstellungen → „Neu-laden-Knopf an der Minimap“ aus: weg, an: wieder da

## Dropdown-Layout (2026-12-02)
- [ ] PT-SUITE-180 Einstellungen → Darstellung → Layout „Dropdown“: wirkt sofort ohne `/reload`; das Panel zeigt nur noch einen kompakten Knopf „Fenster (x/y) ▾“, keine Zeilenliste und keinen separaten Alle-Knopf
- [ ] PT-SUITE-181 Klick auf den Dropdown-Knopf öffnet die Liste mit Checkboxen pro Addon und „Alle ausblenden“ / „Alle einblenden“ ganz oben; Klick auf eine Checkbox blendet das Addon ein/aus, das Dropdown bleibt offen und der Zähler „Fenster (x/y)“ aktualisiert sich sofort
- [ ] PT-SUITE-182 „Alle ausblenden“ / „Alle einblenden“ im Dropdown schaltet alle Fenster (im Kampf mit gewohntem Hinweis für Secure-Fenster), Checkboxen und Knopfzähler aktualisieren sich, Status bleibt nach `/reload`
- [ ] PT-SUITE-183 Layout „Dropdown“ bleibt nach `/reload` erhalten; Wechsel zurück auf Vertikal/Horizontal, Einklappen (Pfeil) und Ausblenden schließen ein offenes Dropdown und funktionieren auch im Kampf ohne Lua-Fehler
- [ ] PT-SUITE-184 deDE („Fenster (x/y)“) und enUS („Windows (x/y)“), alle Themes und Skalierungen: Dropdown-Knopf, Pfeil, Checkboxen und Tooltips sauber lesbar und nicht abgeschnitten
- [ ] PT-SUITE-185 Schmale Ansicht (z. B. Dropdown-Layout): beim Hover erscheinen die Kopfzeilen-Symbole (Zahnrad, Pfeil, X) vertikal rechts neben dem Fenster wie bei PaTiSocial, ohne den Titel zu überdecken; im breiten Horizontal-Layout stehen sie wieder in der Kopfzeile
