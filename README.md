# ZKManager

<img src="bilder/symbol.png" width="96" alt="App-Symbol">

Früher „Modul-Updater“. Aktualisiert die installierten Root-Module (Magisk, KernelSU, KernelSU Next, APatch). Woher die neuen Stände kommen – GitHub Actions, Releases, Vorabversionen oder `updateJson` –, ist je Modul auswählbar.

Auch der Kernel wird geprüft: Die App sucht auf GitHub die passende AnyKernel3-Datei (gleiche KMI, gleicher Sublevel, gleiche Root-Variante, z. B. bei Wild Kernels) und übergibt sie nach einer Rückfrage an Kernel Flasher – geflasht wird dort.

Optional fragt ein eigenes privates Sammel-Repo alle Quellen per GitHub Actions ab und legt neue Stände ab; die App liest dann nur noch eine Datei. Der Sammler übernimmt auch Webseite (z. B. den XDA-Thread) und Telegram-Kanal oder -Gruppe eines Moduls. Die automatische Suche benachrichtigt nur und läuft auf Wunsch nur über WLAN oder nur über mobile Daten.

Module lassen sich als Favoriten markieren, filtern (auch nach deaktivierten) und deinstallieren. Enthält ein Release eine APK, bietet die App sie an – die zugehörige App eines Moduls oder den passenden Manager zur Kernel-Aktualisierung. Die Einstellungen lassen sich sichern, auf ein anderes Handy übertragen und auf den Standard zurücksetzen – auf Wunsch mit der Liste der installierten Module und den Modulen selbst.

<p>
<img src="bilder/2b-module-mit-updates.png" width="250" alt="Module">
<img src="bilder/1-startseite.png" width="250" alt="Startseite">
<img src="bilder/3-details.png" width="250" alt="Moduldetails">
</p>

## Download
Die APK finden Sie unter [Releases](../../releases).

Umstieg vom Modul-Updater: ZKManager ist für Android eine neue App (neuer Paketname). Im Modul-Updater unter Einstellungen → Sicherung exportieren, in ZKManager importieren und den GitHub-Token neu eintragen; danach kann der Modul-Updater deinstalliert werden.

## Voraussetzungen
- Android 12 oder neuer
- Root mit Magisk, KernelSU, KernelSU Next oder APatch
- Für GitHub Actions: ein GitHub-Token
- Sprachen: Deutsch, Englisch, Spanisch, Portugiesisch, Französisch, Russisch, Ukrainisch, Polnisch, Rumänisch, Chinesisch, Japanisch, Arabisch (Einstellungen → Darstellung)

## Hilfe
Fragen und Fehlermeldungen über den Telegram-Knopf auf der Startseite der App. Das Protokoll (Einstellungen → Hilfe & Info → Protokoll → Exportieren) hilft bei der Fehlersuche.

## Unterstützen
Wenn Ihnen die App hilft: [Spenden über Ko-fi](https://ko-fi.com/Temkina) – auch in der App unter Einstellungen → Hilfe & Info → Über.

## Lizenz
Eigene Lizenzvereinbarung – © 2026 Temkina, alle Rechte vorbehalten. Den vollständigen Text finden Sie in der App unter Einstellungen → Hilfe & Info → Über → Lizenzen.
