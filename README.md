# ZKManager

<img src="bilder/symbol.png" width="96" alt="App-Symbol">

Aktualisiert die installierten Root-Module (Magisk, KernelSU, KernelSU Next, APatch). Woher die neuen Stände kommen – GitHub Actions, Releases, Vorabversionen oder `updateJson` –, ist je Modul auswählbar.

Auch der Kernel wird geprüft: Die App sucht auf GitHub die passende AnyKernel3-Datei (gleiche KMI, gleicher Sublevel, gleiche Root-Variante, z. B. bei Wild Kernels) und übergibt sie nach einer Rückfrage an Kernel Flasher – geflasht wird dort.

Optional sammelt ein eigenes privates Sammel-Repo per GitHub Actions Ihre installierten und hinzugefügten Module als Sicherung und Katalog für schnellen Zugriff – es ist keine Update-Quelle (Updates kommen über updateJson, Releases und Actions). Der Sammler übernimmt auch Webseite (z. B. den XDA-Thread) und Telegram-Kanal oder -Gruppe eines Moduls. Die automatische Suche läuft im Hintergrund, benachrichtigt nur und auf Wunsch nur über WLAN oder nur über mobile Daten; beim Öffnen sucht die App nichts.

Module lassen sich filtern (auch nach deaktivierten) und deinstallieren. Enthält ein Release eine APK, bietet die App sie an – die zugehörige App eines Moduls oder den passenden Manager zur Kernel-Aktualisierung. Die Einstellungen lassen sich sichern, auf ein anderes Handy übertragen und auf den Standard zurücksetzen – auf Wunsch mit der Liste der installierten Module und den Modulen selbst.

<p>
<img src="bilder/2b-module-mit-updates.png" width="250" alt="Module">
<img src="bilder/1-startseite.png" width="250" alt="Startseite">
<img src="bilder/3-details.png" width="250" alt="Moduldetails">
</p>

## Download
Die APK finden Sie unter [Releases](../../releases).

## Voraussetzungen
- Android 12 oder neuer
- Root mit Magisk, KernelSU, KernelSU Next oder APatch
- Für GitHub Actions: ein GitHub-Token
- Sprachen: Deutsch, Englisch, Spanisch, Portugiesisch, Französisch, Russisch, Ukrainisch, Polnisch, Rumänisch, Chinesisch, Japanisch, Arabisch (Einstellungen → Darstellung)

## Hilfe
Fragen und Fehlermeldungen über den Knopf „Support“ auf der Startseite der App – ein Formular mit Name, Anliegen und Anhängen; das Protokoll hängt auf Wunsch gleich an. Oder über Telegram: [t.me/ZClone_Imperium/4](https://t.me/ZClone_Imperium/4) (Protokoll unter Einstellungen → Hilfe & Info → Protokoll → „Protokoll exportieren“).

## Unterstützen
Wenn Ihnen die App hilft: [Spenden über Ko-fi](https://ko-fi.com/Temkina) – auch in der App unter Einstellungen → Hilfe & Info → Über.

## Lizenz
Eigene Lizenzvereinbarung – © 2026 Temkina, alle Rechte vorbehalten. Den vollständigen Text finden Sie in der App unter Einstellungen → Hilfe & Info → Über → Lizenzen.
