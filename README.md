[![IPS-Version](https://img.shields.io/badge/Symcon_Version-8.2+-red.svg)](https://www.symcon.de/service/dokumentation/entwicklerbereich/sdk-tools/sdk-php/)
![Code](https://img.shields.io/badge/Code-PHP-blue.svg)
[![License](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-green.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

## Dokumentation

**Inhaltsverzeichnis**

1. [Funktionsumfang](#1-funktionsumfang)
2. [Voraussetzungen](#2-voraussetzungen)
3. [Installation](#3-installation)
4. [Funktionsreferenz](#4-funktionsreferenz)
5. [Konfiguration](#5-konfiguration)
6. [Anhang](#6-anhang)
7. [Versions-Historie](#7-versions-historie)

## 1. Funktionsumfang

[CertWarden](https://www.certwarden.com) ist Server, das ein ACME-basiertes Zertifikathandling mit einem Benutzerinterface verbindet. Der Server läuft vorzugsweise in einem Docker-Container.
Mittels ACME-DNS kann ein gültiges Zereifikat von LetsEncrypt geholt werden ohne das ein HTTP-Zugriff erforderloch ist. Die GUI von Vertwarden ist recht verständlich, eine gewisse Vorstellung von Zertifikaten sollte vorhanden sein, aber nicht von LetsEncrypt, ACME o.ä.. Wildcard-Zertifikate (_*.\<meine Domain>_)
Zertifikate werden automatisch frühzeitig erneuert (wohl 1/3 der Laufzeit vor Ablauf der Gültigkeit)

Die von Certwaren erstellten Zertifikate können von anderen Server auch mittels einer einfachen HTTP-API geholt und integriert werden; Beispiel-Scripte sind für einige Systeme vorhanden.

Das Modul holt ein Zertifikat von dem lokalen CertWarden-Server und für das in einem ausgewählten Symcon-Webserver ein. Der Neustart des Symcon muss manuell erfolgen.
Da aber die Erneuerung der Zertifikate im Certwarden frühzeitig erfolgt passiert das sowieso oder kann gut eingeplant werden.

Nachdem ein Zertifikat erneuert wurde, eird ein ScriptAaufgerufen, in der eine Benachrichtigung erfolgen kann.


## 2. Voraussetzungen

- Symcon ab Version 8.2
- ein CertWarden-Server mit eine einstrechenden Zertifikat

Hinweis: Die Statusvariablen werden ausschließlich vom Modul beschrieben; ein `SetValue()` aus eigenen Skripten auf diese Variablen ist nicht möglich (ab Version 2.0).

## 3. Installation

### a. Installation des Moduls

Im [Module Store](https://www.symcon.de/service/dokumentation/komponenten/verwaltungskonsole/module-store/) ist das Modul unter dem Suchbegriff *Certwarden* zu finden.<br>
Alternativ kann das Modul über [Module Control](https://www.symcon.de/service/dokumentation/modulreferenz/module-control/) unter Angabe der URL `https://github.com/demel42/IPSymconCertwarden.git` installiert werden.

### b. Einrichtung in IPS

## 4. Funktionsreferenz

es gibt keine Funktionen

## 5. Konfiguration

### Certwarden

#### Properties

| Eigenschaft               | Typ      | Standardwert | Beschreibung |
| :------------------------ | :------  | :----------- | :----------- |
| Instanz deaktivieren      | boolean  | false        | Instanz temporär deaktivieren |
|                           |          |              | |
| Server                    | string   |              | Hostname/IP des Certwarden-Servers |
| Port                      | integer  | 4055         | Portnummer von Certwarden |
|                           |          |              | |
| Zertifikat                |          |              | |
| - Name                    | string   |              | Name des Zertifikats im Certwarden |
| - API-Key                 | string   |              | API-Key des Zertifikats; verdeckt, mit _einblenden_ lesbar |
| Privater Schlüssel        |          |              | |
| - Name                    | string   |              | Name des privaten Schlüssels des Zertifikats im Certwarden |
| - API-Key                 | string   |              | API-Key des privaten Schlüssels des Zertifikat; verdeckt, mit _einblenden_ lesbar |
|                           |          |              | |
| Webserver-Instanz         | integer  |              | ID des betroffenen Webservers |
| Skript                    | string   |              | Skript, das nach jedem Durchlauf ausgeführt wird \[_1_\]|
| Uhrzeit                   |          | 00:00:00     | Uhrzeit der Aktualisierung |
|                           |          |              | |
| Darstellungen statt Variablenprofilen verwenden | boolean | \[_2_\] | ab Symcon 9.0 \[_2_\] |
|                           |          |              | |
| Protokollierung und Debug |          |              | Panel: _Geheimnisse im Debug anzeigen_: API-Keys erscheinen im Debug normalerweise maskiert (`***`), der private Schlüssel nur mit seiner Länge; hiermit für eine wählbare Dauer im Klartext; außerdem die Schaltflächen _Modul-Informationen_ und _Ressourcenverbrauch_ |

\[_1_\]:<br>


Dem Script werden zusätzliche Variablen in der üblichen Struktur *_IPS* übergeben.


| Variable                  | Typ      | Beschreibung |
| :------------------------ | :------  | :----------- |
| webServer_instID          | integer  | Instanz-ID des betroffenen Webservers |
| webServer_status          | integer  | Status des betroffenen Webservers |
| webServer_statusText      | string   | Status des betroffenen Webservers als Text |
| instanceID                | integer  | Instanz-ID der Certwarden-Instanz |
| validFrom                 | integer  | Zertifikat-Gültigkeit ab |
| validTo                   | integer  | Zertifikat-Gültigkeit bis |
| certificateChanged        | boolean  | Zertifikat wurde geändert, sonst ist das nur ein Durchlauf ohne Änderung |

\[_2_\]: Darstellungen statt Variablenprofilen<br>
Variablen erhalten statt der Variablenprofile eine Darstellung (_Webserver-Status_ als _Wertanzeige_ mit den Status-Texten), ebenso die Variablen mit Standardprofilen (`~UnixTimestamp` als _Datum/Uhrzeit_).
Bei Darstellungen legt das Modul keine Variablenprofile an; vorhandene bleiben erhalten und lassen sich im Experten-Bereich mit „Nicht mehr benutzte Variablenprofile löschen“ entfernen (nur Profile, die keine Variable mehr verwendet; Verwendung z. B. in Skripten wird nicht geprüft).
Voreinstellung: bei einer neu angelegten Instanz Darstellungen, bei bestehenden Instanzen weiterhin Variablenprofile. Eine eigene Darstellung bzw. ein eigenes Profil an einer Variable hat Vorrang.

#### Aktionen



| Bezeichnung               | Beschreibung |
| :------------------------ | :----------- |
| Aktualisieren             | Zertifikat holen und ggfs. aktualisieren |
| Experten-Bereich          | Variablenprofile erneut einrichten bzw. nicht mehr benutzte löschen |

#### Variablen

| Bezeichnung               | Beschreibung |
| :------------------------ | :----------- |
| Zertifikat gültig bis     | Ende der Gültigkeit des Zertifikats |
| Webserver-Status          | Instanz-Status des Webservers. Hieran kann man gut erkennen, ob der Webserver einen Neustart erfordert (Wert *201*) |


### Variablenprofile

Es werden folgende Variablenprofile angelegt (nur ohne Darstellungen, s. \[_2_\]):
* Integer<br>
Certwarden.WebserverStatus


## 6. Anhang

### GUIDs
- Modul: `{6A72438D-330C-4996-CCE2-E75BC9FFE8DA}`
- Instanzen:
  - Certwarden: `{B54A8E65-922F-86DF-62F1-396B63B44F43}`
- Nachrichten:

### Quellen

## 7. Versions-Historie

Die Versions-Historie ist im [Changelog](CHANGELOG.md) dokumentiert.
