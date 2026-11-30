# Versions-Historie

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
