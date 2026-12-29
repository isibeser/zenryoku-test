# ZENRYOKU – Test-Fassungen

Frühe Test-Fassungen von **ZENRYOKU: Sigilborn**, dem Anime-Kampfspiel. Es kann ruckeln, abstürzen oder sich jederzeit ändern.
Diese Seite wird bei jeder neuen Fassung automatisch aktualisiert.

## Android

1. Am Handy öffnen: **[ZENRYOKU.apk herunterladen](https://github.com/isibeser/zenryoku-test/releases/download/zenryoku/ZENRYOKU.apk)**
2. Datei öffnen → **Installieren** (beim ersten Mal „Aus dieser Quelle zulassen“ erlauben).

Neue Fassung: denselben Link wieder öffnen und **drüber installieren** – dein Spielstand bleibt. Die App zeigt im Hauptmenü selbst an,
wenn es eine neue Fassung gibt („LADEN“).

**Einmalig:** Seit dem Wechsel auf den festen App-Schlüssel (Ende November 2026) musst du die alte App **ein letztes Mal löschen** und
neu installieren (Spielstand mitnehmen: vorher unter Optionen → Konto & Daten den Code notieren, danach „Code eingeben“). Danach nie wieder.

**Updates automatisch melden lassen (optional):** die kostenlose App **Obtainium** installieren (z. B. über F-Droid) → **App hinzufügen** →
Adresse `https://github.com/isibeser/zenryoku-test` → Hinzufügen. Neue Fassungen kommen dann als Benachrichtigung.

## iPhone (über SideStore)

Voraussetzung: SideStore ist auf deinem iPhone eingerichtet (einmalig mit PC/Mac und Kabel – Anleitung auf https://sidestore.io).

### WireGuard einrichten (einmalig)

SideStore braucht zum Installieren und Verlängern ein kleines VPN auf dem iPhone. Die frühere App dafür (LocalDevVPN) gibt es seit
Dezember 2026 nicht mehr im App Store, deshalb jetzt **WireGuard**. Wer LocalDevVPN noch auf dem iPhone hat, kann es weiter benutzen.

1. **[WireGuard](https://apps.apple.com/app/wireguard/id1441195209)** aus dem App Store laden (kostenlos).
2. In Safari diese Datei laden: **[SideStore.conf](https://github.com/SideStore/SideStore/releases/download/0.3.1/SideStore.conf)**
3. WireGuard → **+** → **Aus Datei oder Archiv erstellen** → `SideStore.conf` wählen → VPN erlauben.
4. In WireGuard den Schalter bei **SideStore** einschalten.
5. SideStore → **Settings** → **User Customizations** → **EMProxy (WireGuard) Server** an → **Restart Now** → SideStore wieder öffnen.
   (Fehlt der Punkt, ist SideStore zu alt: am PC mit iloader neu installieren, nötig ist 0.7.0 oder neuer.)

### ZENRYOKU installieren

1. In WireGuard **SideStore** einschalten, dann die App SideStore öffnen.
2. Tab **Quellen** (Sources) → **+** → diese Adresse einfügen:

   `https://raw.githubusercontent.com/isibeser/zenryoku-test/main/quelle.json`

3. In der Quelle **ZENRYOKU** antippen → **Holen / Installieren**.
4. Neue Fassungen erscheinen in SideStore unter **Updates** → antippen.

### Nie wieder ablaufen lassen (einmal einrichten)

Apps über SideStore laufen 7 Tage, dann müssen sie verlängert werden. Das macht dein iPhone so jeden Abend selbst:

**Kurzbefehl anlegen** (App „Kurzbefehle“ → **+**, Name „Apps verlängern“):
1. Aktion **VPN festlegen** → VPN: **SideStore** (der Eintrag aus WireGuard) → **Verbinden**
2. Aktion **Warten** → 3 Sekunden
3. Aktion von SideStore: **Refresh All Apps** – dort „Beim Ausführen anzeigen“ **aus**

**Automation 1** (Tab „Automation“ → **+** → **Tageszeit**): 21:00, **Täglich**, **Sofort ausführen** → Kurzbefehl „Apps verlängern“.

**Automation 2**: 21:10, **Täglich**, **Sofort ausführen** → neue leere Automation → **VPN festlegen** → SideStore → **Trennen**.
(Eigene Automation, weil der Kurzbefehl nach dem Verlängern manchmal stehen bleibt.)

Dazu: Einstellungen → Allgemein → **Hintergrundaktualisierung** → SideStore **an**.

**Testen:** den Kurzbefehl einmal von Hand starten und alle Nachfragen erlauben. Danach steht in SideStore bei den Apps wieder „7 DAYS“.
In den ersten Wochen ab und zu nachsehen, ob dort weiterhin 7 Tage stehen – auch bei SideStore selbst. Mit WireGuard ist das automatische
Verlängern noch nicht erprobt. Klappt es nicht: einmal pro Woche WireGuard an → SideStore → **My Apps** → **Refresh All**.
Hilft auch das nicht: SideStore → **Settings** → **Developer Options** → **Start EMProxy**.

**Wichtig:** Nie ganz ablaufen lassen. Ist auch SideStore abgelaufen, musst du es wieder am PC einrichten.
