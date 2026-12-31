Euer Projekt verfügt bereits über eine CI/CD-Pipeline. Der Auftraggeber möchte verhindern, dass bekannte Sicherheitslücken veröffentlicht werden.




Erweitere deine bestehende GitHub-Actions-Pipeline um einen Vulnerability Scan mit Trivy.

Folgende Anforderungen müssen erfüllt sein:

Der Security Scan läuft bei Pull Requests und Pushes auf den Default-Branch.
Der Scan prüft die npm-Abhängigkeiten inklusive Entwicklungsabhängigkeiten.
Der Scan läuft parallel zu den bestehenden Tests und dem Linting.
Bei Schwachstellen der Kategorie HIGH oder CRITICAL schlägt der Security-Job fehl.
Ein fehlgeschlagener Security-Job verhindert Build und Tagging.
Die Scan-Ergebnisse sind in GitHub Actions nachvollziehbar.
Funktionsnachweis
Demonstriere anhand eines separaten Test-Lockfiles folgende Situationen:

Eine Pipeline, die aufgrund einer bekannten Schwachstelle fehlschlägt.
Eine erfolgreiche Pipeline nach der Aktualisierung der betroffenen Abhängigkeit.
Bei der Abgabe verlinke mir diese beiden Pipelines explizit!

Halte beide Pipeline-Läufe für die persönliche Abnahme bereit.