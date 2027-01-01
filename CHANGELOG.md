# Versions-Historie

- 2.0.3 @ 01.01.2027 13:35
  - update submodule CommonStubs
    - Übersetzung: Schaltfläche „Update abschließen“
    - nur noch IPSModuleStrict
    - Fix: Maskierung in Debug-Ausgaben

- 2.0.2 @ 29.12.2026 14:56
  - Änderung: Debug – die geladenen Zertifikate werden nur noch mit Anzahl und Größe ausgegeben (die ausgewerteten Daten folgen ohnehin)
  - interne Änderungen
    - `curl_close()` entfernt (ohne Wirkung seit PHP 8.0)
    - Übersetzungsdateien: eindeutige Gliederungs-Marker (gültiges JSON)
  - update submodule CommonStubs
    - Zuordnung des WebHooks prüfbar, Listen im Formular (Referenzen, Ressourcenverbrauch) 5 bis 20 Zeilen hoch
    - `MigrateGetVersion()`/`MigrateSetVersion()`, Konstanten `OBJECTID_INVALID`, `OBJECTID_MIN`, `OBJECTID_MAX`
  - Änderung: Vorgabe „kein Objekt“ für die Webserver-Instanz neuer Instanzen (`OBJECTID_INVALID`)

- 2.0.1 @ 21.12.2026 13:17
  - Änderung: Konfigurationsformular
    - API-Keys verdeckt, mit Schaltfläche _einblenden_/_ausblenden_ lesbar (bisher im Klartext)
    - „Modul-Informationen“ und „Ressourcenverbrauch“ jetzt im Panel „Protokollierung und Debug“
  - update submodule CommonStubs
    - Formular: verdecktes Feld mit _einblenden_/_ausblenden_
    - Formular: Modul-Informationen und Ressourcenverbrauch im Panel „Protokollierung und Debug“
    - Formular: Beschriftung „Geheimnisse wieder ausblenden“
    - Hilfsfunktionen für den Datenfluss (von diesem Modul nicht genutzt)

- 2.0 @ 19.12.2026 14:17
  - Änderung: Umstellung auf die Basisklasse `IPSModuleStrict`
    - die Statusvariablen sind schreibgeschützt, `SetValue()` aus eigenen Skripten ist nicht mehr möglich
  - Änderung: Mindestversion Symcon 8.2
  - interne Änderungen
  - update submodule CommonStubs
    - Unterstützung von `IPSModuleStrict`

- 1.5 @ 18.12.2026 15:00
  - Neu: optional Darstellungen statt Variablenprofilen (ab Symcon 9.0; Voreinstellung bei neuen Instanzen); bei Darstellungen werden keine Variablenprofile mehr angelegt, nicht mehr benutzte lassen sich im Experten-Bereich löschen
  - Änderung: Konfigurationsformular: Panel „Protokollierung und Debug“ (Geheimnisse unmaskiert im Debug), Modul-Informationen und Ressourcenverbrauch im Experten-Bereich, Version in der Kopfzeile
  - Änderung: Variablenprofile werden erst beim Übernehmen der Konfiguration angelegt
  - Änderung: Mindestversion Symcon 8.0
  - Änderung: Voreinstellung „Darstellungen statt Variablenprofilen“ jetzt über `Migrate()`: bestehende Instanzen behalten beim Update verlässlich die Variablenprofile, neue Instanzen erhalten Darstellungen
  - update submodule CommonStubs
    - Darstellungen statt Variablenprofilen
    - Formular: Panel „Protokollierung und Debug“, Modul-Informationen als Dialog und auch im Debug
    - Darstellungen: negative Werte in roter Schrift (nicht bei dBm), Wertanzeige mit Abstufung der Einheit, als Dauer bzw. als Datenrate
    - Prüfung von Werten gegen die Profil-Definition auch ohne angelegtes Variablenprofil
    - bestehende Instanzen behalten beim Update die Variablenprofile (über `Migrate()`)

- 1.4 @ 07.12.2026 10:54
  - Änderung: API-Keys werden im Debug maskiert, der private Schlüssel nur noch mit seiner Länge ausgegeben; im Panel „Information“ lassen sie sich für eine begrenzte Zeit einblenden
  - Fix: Schreibfehler in der Dokumentation
  - update submodule CommonStubs
    - MaskSecrets(), optional unmaskierte Ausgabe im Panel „Information“
    - GetOAuthState(), CheckOAuthState(), ClearOAuthState(), UnregisterOAuth()
    - Fix UnregisterHook()

- 1.3.1 @ 29.11.2026 17:43
  - interne Änderungen
    - GitHub-Action (Style-Check) entfernt
  - update submodule CommonStubs
    - Fix: _GetArrayElem()_ liefert den Default, wenn die Daten kein Array sind
    - GitHub-Action und Submodul .style entfernt

- 1.3 @ 29.11.2026 09:50
  - Neu: der Webserver erhält zusätzlich die Intermediate-Zertifikate (CertificateAuthority); das Zertifikat selbst bleibt unverändert die Fullchain
  - Neu: Prüfung des heruntergeladenen Zertifikats (PEM-Format, Zertifikatskette)
  - interne Änderungen

- 1.2 @ 09.05.2026 11:36
  - Fix: Änderung von deprecated php code
  - update submodule CommonStubs

- 1.1 @ 27.03.2026 09:12
  - Fix: Berechnung der nächsten Status-Aktualisierung war unter Umständen fehlerhaft
  - Änderung: Anpassung an IPS 9
  - interne Änderungen
  - update submodule CommonStubs

- 1.0 @ 06.11.2025 07:45
  - Initiale Version
