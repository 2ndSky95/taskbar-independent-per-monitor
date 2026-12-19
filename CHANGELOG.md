# Änderungen – Taskbar Monitor Pins

## 1.7.3 – 16./17.12.2026 (im Katalog seit 18.12.2026, PR ramensoftware/windhawk-mods#8858)
- **Pin kommt nach dem Schließen des Fensters zurück** (Issue 2ndSky95/taskbar-independent-per-monitor#3,
  softraider, Build 26300): Mit „Animation · Gleiten“ übersprang `ExitAnim_hook` die Ausblend-Animation des alten
  Buttons immer, wenn Fenster↔Pin wechselten. Beim Schließen des letzten Fensters zeigt die Taskleiste den Pin aber
  erst nach dem Ende dieser Animation → Pin blieb weg bis zum Neuladen. Jetzt wird nur noch übersprungen, wenn der
  neue Button schon erschienen ist (`g_swapShownTick`, gesetzt in `Entrance_hook`), also beim Wechsel Pin→Fenster.
  Beim Schließen läuft die normale Animation, danach erscheint der Pin.
- **Übergangslösung für ramensoftware/windhawk-mods#7900 entfernt** (Merkliste Punkt 1, Zusage aus PR #7901):
  m417z hat den Fehler in „Disable grouping on the taskbar“ 1.3.13 (12.12.2026, PR #8603) behoben. Weg sind
  Startmenü-Suche (`FindStartMenuLink`, `StartMenuLinkForWindowId`, `StartMenuPidlForWindow`, `FileAppId`,
  `KnownFolder`), der Austausch in `PinModify_hook`/`PinTrusted_hook`, `g_jumpWinId` und der Readme-Absatz in 5 Sprachen.
- **UWP-Apps in „Apps auf allen Taskleisten“** (Merkliste Punkt 5, Zusage aus PR #5773): War eine UWP-App beim
  Start-Abgleich oder bei einer Einstellungsänderung minimiert, fehlte ihr CoreWindow, und `IsExemptWindow` konnte
  sie nicht erkennen (Ergebnis absichtlich nicht gemerkt). Der Button blieb dann bis zum nächsten Monitorwechsel nur
  auf dem eigenen Monitor. Jetzt prüft `FrameTimerProc` (läuft ohnehin alle 500 ms, solange UWP-Fenster da sind)
  solche Fenster nach: Ist das CoreWindow zurück und steht die App in der Liste, wird das Fenster neu verteilt
  (`ExemptCheckDue` → `QueueReeval`). Getestet 16.12.2026 auf Tiny11 mit der Einstellungen-App.
- **ARM64** (Merkliste Punkt 4, Zusage aus #6301): Praxistest in VM 242
  (Tiny11 ARM64, Build 26300, 4 Bildschirme, 16.12.2026): Anheften/Lösen nur auf einer Leiste per Sprungliste,
  Pin bleibt nach Schließen des Fensters (Issue-3-Fall), Stresstest 20 Züge – 0 Fehler, kein Explorer-Absturz.
  Korrektur beim Einreichen (17.12.2026): `@architecture x86-64` heißt bei Windhawk schon „x64 und ARM64“
  (`extract_mod_symbols.py`), die Mod lief also schon vorher auf ARM64. Die zusätzliche Zeile `arm64` ließ den Check
  „Manual review“ fehlschlagen und ist wieder raus.
- **KI-Review 1 (17.12.2026): keine Pflichtpunkte.** Freiwilliger Hinweis umgesetzt (Sky: „ja“): Readme in 5 Sprachen
  „Mit *Disable grouping on the taskbar* Version 1.3.13 oder neuer verwenden“ (ältere bringen den #7900-Fehler zurück).
- **„Zusätzlich anheften“ bei langsamem Klick** (Nachtest 17.12.2026 gefunden, Fehler schon in 1.7.2): Lagen zwischen
  Öffnen der Sprungliste und Klick auf „An Taskleiste anheften“ mehr als 10 s, wurde die App zwar auf dieser Leiste
  angeheftet, das anschließende Lösen des alten Eintrags (Teil von Windows’ eigenem Anheften) aber als „nur hier
  lösen“ behandelt → Pin sofort wieder weg. Ursache: Anheften prüfte 10 s, Lösen 20 s. Jetzt gilt für beide dieselbe
  Grenze `kJumpListMs` (60 s). Getestet mit 30 s Wartezeit auf Tiny10, Tiny11 und ARM64 (Anheften, Schließen, Lösen).
- **Strenge Prüfung Runde 1 (17.12.2026):**
  - „Nur hier lösen“ prüft jetzt, ob die gelöste App die der Sprungliste ist (`HandleUnpinOne`). Vorher konnte
    das Lösen einer anderen App (z. B. Startmenü, oder Windows räumt beim Anheften doppelte Einträge auf) kurz nach
    dem Öffnen einer Sprungliste stattdessen deren App von einer Leiste nehmen. Ohne App-Kennung (so fragt die
    Sprungliste selbst oft an) bleibt es wie bisher.
  - Auch „Anheften am Fenster-Button“ mit „Disable grouping“ und der Ersatzweg in `EnumPinned_hook` nutzen
    `kJumpListMs`. `ActionMonitor` bleibt absichtlich bei 20 s (Kommentar erklärt warum).
  - `NoteSwap()` statt Komma-Ausdruck an vier Stellen, veralteter Kommentar zum #7900-Abschnitt ersetzt,
    Readme: „Windows 10 oder 11 (x64 oder ARM64)“ in allen 5 Sprachen.
  - Getestet: Tiny11 und Tiny10 fremde App (Antwort „normal lösen“, Pins bleiben), Lösen ohne/mit App-Kennung,
    zusätzlich Anheften langsam, Notepad (UWP) und Zeichentabelle.
- **Strenge Prüfung Runde 2 (17.12.2026):**
  - Die Mod merkt jetzt, wann die Sprungliste geschlossen wird (Vordergrundfenster von ShellExperienceHost;
    unter Windows 10 bleibt sie nach einem Klick versteckt im Vordergrund → zusätzlich DWM „cloaked“ prüfen,
    `-ldwmapi`). Anfragen zählen nur, solange sie offen ist oder bis 5 s danach (`JumpRecent`). Vorher: Lösen
    im Startmenü bis 60 s nach Schließen der Sprungliste derselben App hat sie stattdessen auf einer weiteren
    Leiste angeheftet (in der VM nachgestellt). Deckt auch Squirrel-Apps (Discord) und unnötiges Speichern ab.
    Wird das Fenster nie erkannt, gilt wie bisher nur `kJumpListMs`.
  - Windows 10: zweite Hälfte des zusätzlichen Anheftens wird auch ohne App-Kennung geschluckt.
  - UWP-Merkliste (`g_exemptCache`) vergisst geschlossene Fenster (`ExemptForget`).
  - Readme: „Windows 10 (x64) oder Windows 11 (x64 oder ARM64)“ (Win10 ARM64 nicht getestet).
  - Getestet: Tiny11, Tiny10 (Fehlerfall nach ESC und nach Klick, langsam anheften/lösen 30–45 s), ARM64
    (Liste 28 s offen, dann Fehlerfall).
- **Strenge Prüfung Runde 3 (17.12.2026):**
  - Sprunglisten-Fenster wird erst übernommen, wenn es sichtbar und nicht versteckt ist (`IsShownWindow`):
    Windows 10 benutzt das versteckte Fenster der vorigen Liste wieder → eine langsam öffnende Liste galt
    sonst sofort als geschlossen (dann nur 5 s statt 60 s).
  - `ActionMonitor` nutzt `JumpRecent()`: ein neuer Pin aus dem Startmenü kurz nach dem Schließen einer
    Sprungliste landet auf der Leiste unter dem Mauszeiger, nicht auf der der Sprungliste (Fehler seit 1.7.2).
  - Überflüssiges `Lower()` entfernt, Datum der Überschrift.

## 1.7.2 – 24.11.2026 (im Katalog seit 25.11.2026, PR #7901)
- **Kein kaputter Pin mehr beim Anheften am Fenster** (Testbericht von mrsprinkles, ramensoftware/windhawk-mods#7783):
  Mit „Disable grouping on the taskbar“ bekam ein Pin, der über die Sprungliste eines Fenster-Buttons angeheftet
  wurde, die App-Kennung genau dieses Fensters (`com.squirrel.Discord.Discord~Wh~w001D0CB8`) und die EXE im
  Versionsordner. Nach einem Neustart passte er nicht mehr, und die App ließ sich nicht neu anheften.
  Ursache liegt in „Disable grouping“ allein (nachgestellt 24.11.2026, unsere Mod aus): App angeheftet, Fenster
  öffnet sich (bekommt Endung), über die Fenster-Sprungliste lösen und wieder anheften.
  - Beim Anheften (`PinManager::PinItemFromTrustedCaller`, läuft im Explorer) heftet die Mod in diesem Fall die
    Startmenü-Verknüpfung der App an, wie beim Anheften aus dem Startmenü. Die Kennung kommt aus der gerade
    geöffneten Sprungliste; der EXE-Name muss zur Verknüpfung passen, sonst bleibt alles wie von Windows gewollt.
  - **Nach KI-Review (24.11.2026, PR #7901) entfernt:** die Reparatur vorhandener Pins beim Start
    (`RepairWindowIdPins`, `RepairPinsThread`, `LauncherOf`). Sie schrieb Dateien im Pin-Ordner um, ungefragt
    und dauerhaft (gegen die Windhawk-Regel „keine Änderungen, die die Mod überdauern“). Vorhandene Pin-Dateien
    bleiben jetzt unverändert; ein kaputter Pin wird durch Lösen und neu Anheften sauber.
  - Die Umgehung ist als **vorübergehend** gekennzeichnet (Code-Kommentar + Readme in 5 Sprachen mit Link auf
    ramensoftware/windhawk-mods#7900), bis „Disable grouping“ den Fehler selbst behebt.
  - Startmenü-Suche: Treffer pro App gemerkt, Fehlschläge 5 Minuten (vorher bei jedem Anheften neu gesucht).
  - Windows 10: Dort heftet die Sprungliste in RuntimeBroker an (Pin-Liste `CPinnedList::InternalModify`). Die
    Kennung des Fensters mit Endung steht dort an, also tauscht die Mod auch hier gegen die Startmenü-Verknüpfung
    (gemeinsamer Helfer `StartMenuPidlForWindow` für Windows 10 und 11). Getestet 24.11.2026 in der Tiny10-VM mit
    Discord und „Disable grouping“: Verknüpfung sofort sauber, Pin direkt neben dem Fenster.
- „Zusätzlich anheften“ eines Pins mit Fenster-Kennung: `SKA1` vergleicht beidseitig ohne Endung
  (`g_swallowAddKey = BaseKeyOf(g)`, `BaseKeyOf(g_fakeGroup)`), sonst rutschte der Pin ans Ende der Liste.
- `GroupIcon` und der Button-Leser (`ReadButtons`/`ReadButtonsThread`) nutzen `winrt::com_ptr` statt Release.
- Pin-Regeln werden überall ohne Fenster-Endung gespeichert (`BaseKeyOf`) und nur bei einer Änderung geschrieben.
- **Sprungliste eines Fensters zeigt wieder „An Taskleiste anheften“**, wenn die App nur auf einer anderen
  Leiste angeheftet ist, auch wenn „Disable grouping“ in der Hook-Reihenfolge außen liegt (die Endung ist dann
  während der Sprungliste unsichtbar). Erkennung jetzt: nicht angeheftete Gruppe + Pin derselben App, ohne Endung.
- **Anheften am Fenster landet auf der richtigen Leiste:** Der neue Pin hatte die Fenster-Kennung, die Mod fand
  ihn nicht, hielt das für „nichts angeheftet“ und löschte die gerade gesetzte Regel (Pin landete auf der
  Hauptleiste). Pins werden jetzt ohne Endung verglichen; „zusätzlich anheften“ vergleicht ebenfalls ohne Endung.
- Code: Verknüpfungen und App-Kennungen über gemeinsame Helfer (`LoadLink`, `StoreAppId`, `PidlAppId`) mit
  `winrt::com_ptr` statt Release von Hand. Kennung der Sprungliste und ihr Zeitpunkt gehen gemeinsam unter einer
  Sperre an den Anheft-Thread und werden in einem Schritt entnommen (`std::exchange`).
- Getestet mit und ohne „Disable grouping“ (Pinned items remain in place, Place ungrouped items together):
  Anheften am Fenster (Discord, Windhawk), zusätzlich anheften/nur hier lösen,
  Neuladen der Mod, Discord-Neustart, Explorer-Neustarts, 0 Abstürze.

## 1.7.1 – 22.11.2026
- **Verträglich mit „Disable grouping on the taskbar“** (auch „Pinned items remain in place“, Wunsch aus
  ramensoftware/windhawk-mods#7783). Diese Mod gibt jedem Fenster eine eigene App-Gruppe mit Endung
  `~Wh~…` an der AppID. Die Mod erkennt das jetzt:
  - Sprungliste eines Fensters auf einer Leiste ohne Pin zeigt wieder „An Taskleiste anheften“ (vorher
    „Von Taskleiste lösen“, das den Pin auf einer anderen Leiste löste).
  - Anheften am Fenster legt den Pin auf die Leiste der Sprungliste (vorher auf der Hauptleiste).
  - Pin-Regeln gelten für die AppID ohne Endung.
- Details-Text in Englisch, Deutsch, Russisch, Französisch und Spanisch untereinander; Hinweis zu anderen
  Mods als Empfehlung („selbst prüfen, keine Garantie“) statt „nicht kompatibel“; Link zum Fehler-Melden.
- Neue Bilder: zwei GIFs „ohne Mod“ / „mit Mod“ (`tools\draw-gifs.py`, flache Farben), mit Anheften und
  Fenster-Verschieben. Bild-Links auf feste Commit-Kennung 68d3b6f (eigenes Repo).

## 1.7.0 – 15.11.2026
- **Einstellungen auf Englisch, Deutsch, Russisch, Französisch und Spanisch**, kürzere Texte, neue Reihenfolge
  (Fenster, Angeheftete Apps, Klick-Verhalten, Animation). Namen und Standardwerte unverändert, bestehende
  Einstellungen bleiben erhalten.
- **Kein Einfrieren der Taskleiste mehr beim Klick auf einen Pin,** dessen App mit minimiertem Fenster gerade
  nicht antwortet: Wiederherstellen per `ShowWindowAsync`.
- Fenster-Monitor (1.6.1) überarbeitet: Fenster, die einen Monitor berühren oder minimiert sind, zählen wie vor
  1.6.1; ein bei −32000 geparktes Fenster behält den zuletzt bekannten Monitor (sonst Hauptmonitor) und
  landet nie auf dem linken. Der Merk-Speicher gilt nur für Fenster mit Taskleisten-Button, wird beim Schließen
  und Entladen geleert und ist begrenzt (2000): zuerst entfallen Einträge toter Fenster, dann die am längsten
  nicht benutzten (bis 1800), nie alles auf einmal.

## 1.6.1 – 31.10.2026
- **Fenster-Buttons landen nicht mehr fälschlich auf dem linken Monitor:** Windows parkt minimierte Fenster (und
  manche Apps ihre versteckten Fenster) bei −32000/−32000. Die Mod nahm dafür den „nächstgelegenen“ Monitor, also
  den ganz linken. Wer schnell minimierte oder ein Fenster schloss und neu öffnete, sah z. B. Firefox (M2) und
  Discord (M3) auf der Leiste von M1. Jetzt zählt bei Fenstern außerhalb aller Monitore deren
  Wiederherstellungs-Position (`WinMonitor`), notfalls der Hauptmonitor.

## 1.6.0 – 14.10.2026
- **Läuft jetzt auch unter Windows 10** (getestet: Tiny10 23H2 = Build 19044, 4 Monitore mit 1920×1080).
  Fenster pro Monitor, eigene Pins pro Leiste, zusätzlich anheften, nur auf einer Leiste lösen,
  laufende App nach vorn holen und Verschieben funktionieren wie unter Windows 11.
- Gleit-Animation und Label-Korrektur bleiben Windows 11 vorbehalten (Windows 10 hat keine XAML-Taskleiste).
- **Eigene Reihenfolge pro Taskleiste:** Umsortieren auf einer Leiste ändert die anderen nicht mehr und bleibt
  nach einem Neustart erhalten (Speicher `pinOrder<Monitor>`, je Leiste höchstens 100 Einträge). Gilt für Pins
  und Fenster-Buttons: verschobene Fenster behalten ihren Platz, neu geöffnete Programme kommen sofort hinten
  an (vorher konnte z. B. der Explorer vorn auftauchen). Neue Buttons werden gleich an ihrem Platz angelegt (`_CreateTBGroup`) – kein Umsortieren hinterher.
  Anheften/Lösen bei offenem Fenster lässt den Button stehen. Unter Windows 10 und 11 getestet.
- **Pins landen, wo man sie loslässt:** Eine Verknüpfung vom Desktop landet in der Lücke, die die Leiste beim
  Ziehen zeigt (vorher hinten); ein Pin, der auf eine andere Leiste gezogen wird, an der Stelle unter der Maus
  (Windows 10: Trefferprüfung der Leiste, Windows 11: Button-Positionen, während des Ziehens gelesen).
- **Neue Einstellung „Apps auf dem Monitor der angeklickten Taskleiste öffnen“** (Standard: an): Öffnet eine
  angeheftete App ihr Fenster auf einem anderen Monitor, schiebt die Mod es auf den Monitor des angeklickten Pins
  (Größe bleibt, maximiert bleibt maximiert; 3 s lang, falls die App sich selbst zurücksetzt, endet beim Ziehen).
- **Pin auf eine andere Taskleiste ziehen:** Ein Pin, der auf einer anderen Leiste losgelassen wird,
  wandert dorthin (verschieben, nicht kopieren). Windows 10 und 11, auch mit gekürzter (gestylter) Taskleiste.
- Einstellung „Laufende Apps nach vorn holen“ erklärt jetzt Mittelklick/Umschalt+Klick für ein zweites Fenster.
- Unter Windows 10 lädt die Mod zusätzlich in `RuntimeBroker.exe` (dort ändert die Sprungliste die Pin-Liste),
  unter Windows 11 weiter in `sihost.exe`; im jeweils anderen Prozess beendet sie sich sofort.

## 1.5.0 – 28.09.2026
- **Windows-Einstellungen bleiben unangetastet:** Statt „Apps anzeigen auf: Alle Taskleisten“ in der Registry
  umzustellen, spielt die Mod der Taskleiste diesen Wert nur vor, solange sie läuft (Einstellung „Show taskbar
  apps on all taskbars“, standardmäßig an). Nichts wird geschrieben, nichts muss wiederhergestellt werden.
- **Strg+Klick-Menü entfernt** – Anheften/Lösen pro Leiste geht per Rechtsklick.
- Einstellung „Diagnose-Log“ entfernt (Windhawk hat ein eigenes Log).
- **Sicherer bei Windows-Updates:** Jede Taskleiste wird vor der Nutzung anhand der Funktionstabellen geprüft; bei
  unbekanntem Aufbau lässt die Mod sie in Ruhe, statt den Explorer abstürzen zu lassen. Die Gruppenliste wird auf
  Plausibilität geprüft.
- Speicherlecks behoben (Gruppenliste, Verknüpfungs-Pidls der Jump List), Race-Condition beim Lesen der
  Pin-Zuordnungen behoben, Testcode entfernt, Nachrichtenfenster nimmt keine Befehle von Prozessen mit niedrigen
  Rechten mehr an.
- Beschreibung und Einstellungen im Stil der offiziellen Mods, mit Bildern.
- Taskleisten werden am Monitor selbst erkannt statt an der Position: Pins bleiben beim Umstecken/Umordnen erhalten,
  bis zu 32 Monitore.
- Fensterwechsel zwischen Monitoren über die Meldung der Taskleiste statt eines sitzungsweiten WinEvent-Hooks.
- „Zusätzlich anheften“ prüft App-ID und Pfad; eine andere App wird nie mehr fälschlich mit angeheftet.
- Läuft auch auf ARM64 (`x86-64`).
- UWP-Apps (Einstellungen, Rechner …) werden jetzt auch pro Monitor gefiltert, auch beim Verschieben.

## 1.4.0 – 27.09.2026
- **Neuer Name:** „Independent taskbar per monitor“ (deutsch: „Eigenständige Taskleiste pro Monitor“),
  Mod-ID `taskbar-independent-per-monitor`, Autor 2ndSky95. Vorbereitet für den offiziellen Windhawk-Katalog.
- **Neue Einstellungen:**
  - *Fenster auf der Taskleiste:* nur eigener Monitor / Hauptleiste zeigt alle / alle Leisten zeigen alles.
  - *Programme auf allen Taskleisten:* Liste von Programmen (z.B. `discord.exe`), deren Fenster überall erscheinen.
  - *Pins:* eigene Pins pro Leiste oder überall dieselben Pins.
  - *Welche Fenster nach vorn geholt werden:* von jedem Monitor oder nur vom Monitor der angeklickten Leiste.
- Einstellungen, Beschreibung und Strg+Klick-Menü auf Englisch und Deutsch (Windhawk zeigt automatisch die
  passende Sprache). Code-Kommentare und Log auf Englisch.
- Verknüpfungs-Kopien pro Leiste liegen jetzt im Speicherordner der Mod (Windhawk räumt ihn beim Entfernen
  selbst auf) statt in `%APPDATA%\SkyTaskbarPins`.
- Verträglichkeit geprüft (645 Mods): keine gleichartige Mod vorhanden; Hinweis zu „Disable grouping on the
  taskbar“ und zur Windows-10-Taskleiste in der Beschreibung.

## 1.3.0 – 27.09.2026
- **Einstellungen in Windhawk wieder sichtbar:** Statt „Mod-Einstellungen nicht verfügbar“ zeigt der Reiter
  „Einstellungen“ jetzt alle Optionen (der Einstellungsblock war für Windhawk falsch abgeschlossen).
- **Beschreibung mit Anleitung** auf der Windhawk-Detailseite (Installieren, Deinstallieren, Hinweise).
- **Sauberes Entfernen:** Beim „Entfernen“ in Windhawk stellt die Mod die vorherigen Taskleisten-Einstellungen
  sicher wieder her (Werte werden jetzt im Speicher gehalten, weil Windhawk den Mod-Speicher vorher löscht) und
  löscht ihre Verknüpfungs-Kopien (`%APPDATA%\SkyTaskbarPins`).
- Option „Taskleisten-Einstellungen automatisch setzen“ ausschalten stellt die vorherigen Werte sofort wieder her.
- Ordner „Zum Weitergeben“ mit der Mod-Datei und einer kurzen Anleitung.

## 1.2.2 – 27.09.2026
- **Abgeschnittenes Label behoben:** Wurde Steam (oder eine andere App, die ihr Fenster beim Schließen nur
  versteckt) wieder geöffnet, blieb der Button auf der Leiste in Pin-Breite stehen – nur Symbol und ein
  abgeschnittener Buchstabe. Ursache ist ein Windows-Fehler (tritt auch ohne Mod auf): Die Leiste verwendet den
  alten Pin-Button wieder und berechnet seine Breite nicht neu. Die Mod lässt die Breite jetzt neu berechnen.

## 1.2.1 – 27.09.2026
- **Fokus-Fehler behoben:** War die Steam-Freundesliste über M1 offen, holte ein Klick auf Steam auf M2 nur die
  Freundesliste nach vorn, statt Steam zu öffnen. Hat eine App auf einer Leiste eigene Einstellungen, holt der Pin
  jetzt nur Fenster auf seinem eigenen Monitor nach vorn – sonst startet er die App ganz normal.

## 1.2.0 – 27.09.2026
- **Eigenschaften pro Leiste:** Rechtsklick auf einen Pin → in der Jump List Rechtsklick auf den App-Namen →
  „Eigenschaften“ ändert jetzt nur den Pin dieser Leiste (z.B. Steam auf M1 mit `steam://open/friends`, Steam auf
  M2 normal). Die Mod legt dafür je Leiste eine eigene Kopie der Verknüpfung an
  (`%APPDATA%\SkyTaskbarPins\M<Nummer>\`) und startet beim Klick auf den Pin diese Kopie, sobald sie geändert wurde.
- Pins mit eigenem Start-Befehl (Argumente) starten immer normal, statt nur ein laufendes Fenster nach vorn zu holen.
- Hinweis: Ein geändertes Symbol in den Eigenschaften wird auf der Leiste nicht angezeigt (Windows nimmt das
  Symbol der App).

## 1.1.2 – 27.09.2026
- **Kein Umsortieren mehr beim Anheften:** Wurde eine App, die schon auf einer anderen Leiste angeheftet ist,
  per Rechtsklick zusätzlich angeheftet, nahm Windows' Pin-Verwaltung sie aus der Liste und hängte sie hinten
  wieder an – sie rutschte auf allen Leisten ans Ende. Die Mod erledigt das jetzt selbst
  (`PinManager::PinItemFromTrustedCaller` abgefangen), die Pin-Reihenfolge bleibt unverändert.
- Hinweis: Bereits verschobene Pins bleiben, wo sie sind – einfach einmal per Ziehen zurechtrücken.

## 1.1.0 – 27.09.2026
- **Fehler behoben:** Hat eine App Fenster auf mehreren Monitoren (Steam + Freundesliste, WhatsApp + Anruf,
  mehrere Editor-Fenster), erschienen alle ihre Fenster auf jeder dieser Leisten. Jetzt filtert die Mod dort,
  wo auch Windows selbst filtert (`IsTaskAllowed`) – jede Leiste zeigt nur die Fenster ihres Monitors.
- **Animation rein seitlich:** Beim Verschieben gleitet der Button jetzt waagerecht herein, ohne Anteil von
  unten – auch beim Verschieben auf die Hauptleiste.
- **Kein Doppel-Symbol mehr** beim Wechsel Fenster ↔ Pin auf derselben Leiste (Fenster schließen oder auf einen
  anderen Monitor ziehen): das Symbol bleibt ruhig stehen, nur die Beschriftung verschwindet.
- Hinweis: Beim Öffnen einer angehefteten App taucht die Beschriftung kurz ohne Symbol von unten auf – das macht
  Windows im Modus „nie zusammenfassen“ auch ohne Mod so.
- Schutz gegen Absturzschleifen: startet der Explorer mehrmals kurz nacheinander neu, schaltet die Mod ihre
  riskanten Teile bis zum nächsten Update selbst ab.

## 1.0.0 – 27.09.2026
- **Anheften/Lösen per Rechtsklick pro Leiste:** „An Taskleiste anheften“ heftet nur auf dieser Leiste an,
  auch wenn die App schon auf einer anderen angeheftet ist. „Von Taskleiste lösen“ löst nur auf dieser Leiste;
  erst auf der letzten Leiste wird die App wirklich gelöst.
- Fehler behoben: Anheften auf M1/M3 wurde von Windows sofort wieder rückgängig gemacht.
- **Kein Explorer-Neustart** mehr bei Pin-Änderungen (Registry-Überwachung entfernt).
- **Kein Flackern** beim Verschieben: nur die alte Leiste wird aufgeräumt.
- **Seitliches Hereingleiten** statt „von unten auftauchen“, wenn ein Fenster den Monitor wechselt.
- **Start-Abgleich:** nach Explorer-Start und Mod-Update werden Pins und Fenster aller Leisten geprüft und
  korrigiert (behebt Geister-Pins und „alle Pins überall“ bei spät geladener Mod).
- Fokus-Funktion findet jetzt auch Fenster gepackter Apps (z.B. Windows-Editor).
- Neue Einstellungen: Seitlich hereingleiten, Pins ohne Zuordnung (Hauptleiste/alle), Strg+Klick-Menü an/aus,
  Taskleisten-Einstellungen automatisch setzen (mit Wiederherstellung beim Entfernen der Mod).
- Einstellungsliste „Pins pro Monitor“ entfernt (ersetzt durch Rechtsklick).

## 0.8.7 – 27.09.2026
- Absturz beim Neuladen der Mod behoben (WinEvent-Hook wurde im falschen Thread entfernt).
