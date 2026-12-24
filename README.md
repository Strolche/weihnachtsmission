# Weihnachtsmission für Leo & Toni

Statische, mobiloptimierte Quiz-Webseite für **https://strolche.github.io/weihnachtsmission/**.

## Veröffentlichung

1. Auf GitHub im Benutzerkonto **strolche** ein **öffentliches** Repository namens **weihnachtsmission** erstellen.
2. Den **Inhalt** dieses Pakets (nicht den übergeordneten Ordner) in die Wurzel des Repositorys hochladen.
3. Unter **Settings → Pages → Build and deployment**: **Deploy from a branch**, Branch **main**, Folder **/(root)**, **Save**.
4. Nach dem Deployment die Zieladresse auf iPhone/Android testen.
5. `qr-code.png` ausdrucken. Der QR-Code zeigt bereits auf die Zieladresse, funktioniert aber erst nach der Veröffentlichung.

## Inhalt
- `index.html`: gesamte Webseite mit Quiz, Stil und Animationen
- `winterwelt.webp`: weihnachtliche Illustration
- `gutschein.pdf`: nur Seite 1 des Gutscheins, **ohne Lösungen**
- `qr-code.png`: QR-Code für die Karte
- `.nojekyll`: deaktiviert Jekyll-Verarbeitung

## Hinweise
- Quizfragen und Antworten stehen im JavaScript von `index.html`. Die Freischaltung ist spielerisch, **keine Zugangssicherung**.
- GitHub Pages ist öffentlich. Wer die PDF-URL kennt, kann sie direkt öffnen.
- Keine Datenbank, keine Cookies, keine externe Bibliothek, keine Erfassung persönlicher Daten.
- Das Quiz startet bei jedem Neuladen neu. Es wird auf einem gemeinsamen Smartphone gespielt.
- Die Frage zur Endportal-Festung ist gegenüber dem Papierbogen präzisiert: Die Festung befindet sich in der Oberwelt.
- Visual in this file was generated with Microsoft Copilot.
