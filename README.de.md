# Flutter – Von den Grundlagen zur Projektpraxis - Codelistings

[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | Deutsch | [Español](README.es.md)

## Über dieses Buch

„Flutter – Von den Grundlagen zur Projektpraxis“ ist ein Lehrbuch zur plattformübergreifenden Flutter-Entwicklung, das sich an der aktuellen stabilen Versionsbasis orientiert und Ingenieurpraxis in den Mittelpunkt stellt: Auf Basis von Flutter 3.4x stable + Dart 3 behandelt es generationstypische Merkmale wie das Material-3-Standardthema, die Impeller-Standard-Rendering-Engine und records/patterns und schließt die rund 3-4 Jahre lange Versionslücke in der chinesischsprachigen Flutter-Literatur. Das Buch nutzt „alles ist ein Widget + Constraints laufen nach unten + UI=f(state)“ als zentrales Denkmodell, beginnt mit einer Dart-Vorbereitungseinheit und folgt dann der ingenieurmäßigen Hauptlinie aus Zustandsverwaltung, Navigation, Netzwerk und Tests, bevor es auf zwei realen Case-Repositories mit eingefrorenen Tags die Projektpraxis für Android und Web abschließt. Der Haupttext legt keine konkreten Patch-Nummern fest; als Versionsbasis gilt die tatsächliche Messung der eingefrorenen pubspec in den Case-Repositories, und Versionsdrift ist im Anhang dokumentiert.

Das Buch umfasst 32 Kapitel in vier Bänden: Band 1, Grundlagen, baut das Denkmodell von Flutter auf (Umgebungseinrichtung, Widget-Modell, Material 3, Listen-Rendering); Band 2, Fortgeschrittene, behandelt Lebenszyklus, Layoutprinzipien und Komponentendesign (Constraints laufen nach unten, asynchrone Nebenläufigkeit, Animation und Leistungssteuerung); Band 3, Umfassende Fähigkeiten, behandelt Routing, Daten, Zustand und Qualitätssicherung (go_router, dio, Riverpod und die Auswahlentscheidung zwischen vier Lösungen, dreistufige Tests und CI-Gates); und Band 4, Projektpraxis, führt von der plattformübergreifenden Technik zu zwei real lauffähigen Projekten (Plattformkanäle, Build und Release, Backend-Integration, Migration von Altversionen, mit der Lieferung zweier Flutter-Clients: Laborverwaltungssystem und SaaS-Plattform für Mandantenfähigkeit und mehrere Anwendungen). Grundlegende Syntax einer beliebigen Programmiersprache sowie Kenntnisse der Kommandozeile genügen, um mit dem Lesen zu beginnen; native Android/iOS-Entwickler können mit dem Vergleich der plattformübergreifenden Ansätze in Kapitel 20 einsteigen, Frontend-/Backend-Entwickler mit den Kapiteln 13 und 15.

## Merkmale dieses Buchs

**Erstens, eine festgeschriebene Versionsbasis und lauffähiger Code.** Alle Beispiele sind auf Basis von Flutter 3.4x stable + Dart 3 geschrieben und getestet, die Versionsbasis orientiert sich an den Lock-Dateien der begleitenden Repositories; generationstypische Merkmale wie Material 3, Impeller und records/patterns sind vollständig im Haupttext enthalten – der gelernte Code läuft auf dem aktuellen SDK, es ist kein historisches Lehrbuch.

**Zweitens, zwei reale Case-Repositories ziehen sich durch das Buch – das Ziel ist kein Demo-Spielzeug.** Die 8 Fallkapitel in Band 4 münden in zwei unternehmensgerechte Repositories mit eingefrorenen Tags und durchgehend grünen Tests: den Client des Laborverwaltungssystems (nativer Login, 401-Sitzungsschutz, CRUD für Probenannahmeaufträge, siebenstufige Prozess-Engine) und den Client der SaaS-Plattform für Mandantenfähigkeit und mehrere Anwendungen (Mandantenfähigkeit, RBAC-Autorisierungskette, OAuth-App-Integration, CI-Regression und Produktionsrelease). Nach der Anleitung im README startet er auf Android und Web, ganz ohne API-Schlüssel von Drittanbietern.

**Drittens, entscheidungsorientiert: jede Technologiewahl hat eine Begründung.** Die vier Zustandsverwaltungslösungen setState/InheritedWidget/Riverpod/Bloc beantworten dieselbe Aufgabe Seite an Seite und liefern eine Auswahlentscheidungstabelle mit der neuen Dimension „KI-Freundlichkeit“; der Vergleich Flutter/React Native/KMP entsteht ebenfalls aus Messungen – „welche Lösung in welchem Szenario“ ist die Urteilskraft, die das Buch immer wieder trainiert.

**Viertens, ein Code für mehrere Plattformen, durchgängig.** Unterschiede zwischen Android/iOS/Web, Plattformkanäle, flavors für mehrere Umgebungen, l10n-Internationalisierung, signierte Releases und CI-Deployment werden aus einer Hand abgedeckt; die Produktionskette der Case-Repositories – „CI-Regression → Web-Release → statischer Docker-Container → VPS-Deployment“ – wird im Buch vollständig gezeigt.

**Fünftens, jedes Kapitel ist auf ein Ergebnis ausgerichtet, mit absichtlichem Scheitern in der Lehre.** Der Prüfstein für ein abgeschlossenes Kapitel ist, ob Sie das lauffähige Ergebnis dieses Kapitels selbstständig gebaut haben; für häufige Unfälle (Zustandsverschiebung ohne key, Speicherlecks durch vergessenes dispose, asynchrone Wettläufe nach der Zerstörung von Komponenten) gibt es eigene Abschnitte zum „absichtlichen Scheitern“: erst mit eigenen Händen reproduzieren, dann mit eigenen Händen beheben – Stolperfallen im Buch statt in Ihrem Projekt.

**Sechstens, eine vertragsgetriebene unternehmensgerechte Frontend-Backend-Kette.** TypeSpec-Vertrag → mit dart-dio generierter Client → Token-Injection-Interceptor → 401-Sitzungsschutz – diese reale Integrationskette wird in Kapitel 22 und beiden Case-Repositories vollständig gezeigt, quellengleich mit den Backend-Repositories abgestimmt, und ist ein tiefes Ingenieursfeld, das Flutter-Tutorials auf dem Markt selten abdecken.

## Fall-Repositories

| Repository | Beschreibung |
| :--- | :--- |
| lab-management-system-flutter @ v0.2.1-20261011 | Flutter-Client für das Laborverwaltungssystem im Bauingenieurwesen (Web-Entwicklungsport 5208), durchgängiges Projekt in den Kapiteln 24-27: nativer Login und 401-Sitzungsschutz, CRUD für Probenannahmeaufträge, siebenstufige Prozess-Engine, Tests und Lieferung |
| saas-identity-platform-flutter @ v0.2.2-20261010 | Flutter-Client für die SaaS-Plattform für Mandantenfähigkeit und mehrere Anwendungen (Web-Entwicklungsport 5108), durchgängiges Projekt in den Kapiteln 28-31: SaaS-Architektur und Mandantenfähigkeit, Rollen- und Menüautorisierung, Mitgliederverwaltung und App-Integration, Integrationsabnahme und Produktionsrelease |

> Die mitgelieferten Fall-Repositories sind reale, eigenständig ausführbare Projekte, alle unter eingefrorenen Tags veröffentlicht und an die Kapitel des Manuskripts geknüpft; nach dem Klonen auf den entsprechenden Tag wechseln und Kapitel für Kapitel mitarbeiten; die Repository-URLs werden mit den Begleitressourcen des Buchs bekannt gegeben.

## Zu den Codelistings

Alle Codelistings des Buchs sind in diesem Verzeichnis gesammelt und entsprechen den Überschriftenblöcken "代码清单 N-M" (Listing N-M) im Manuskript.

### Laufzeitumgebung

```bash
# Flutter-SDK installieren und selbst prüfen (alle Messungen im Buch beziehen sich auf Flutter 3.47.6 stable + Dart 3.13.5; Kapitel 2 enthält einen eigenen Abschnitt zur Umgebungseinrichtung)
flutter doctor    # Ziel: alles grün
flutter --version
git --version
# Zielplattformen: Android + Web (Editor: Android Studio oder VS Code; für Web wird Chrome benötigt)
# In Festlandchina können Mirrors über PUB_HOSTED_URL / FLUTTER_STORAGE_BASE_URL gesetzt werden (Einrichtung siehe README des Case-Repositories)
# Fallstudienbände (Kapitel 24-31): beide Case-Repositories klonen und dann auf die eingefrorenen Tags wechseln (Repository-URLs werden mit den Begleitressourcen des Buchs bekannt gegeben)
git checkout v0.2.1-20261011   # lab-management-system-flutter (Kapitel 24-27)
git checkout v0.2.2-20261010   # saas-identity-platform-flutter (Kapitel 28-31)
flutter create --platforms=android,web .   # Plattformverzeichnisse erzeugen (einmal pro Repository)
flutter pub get
flutter run -d chrome --web-port 5208      # für saas-identity-platform-flutter: --web-port 5108
# Die API-Adresse für die Backend-Integration wird über --dart-define=API_BASE_URL=... übergeben; Kapitel für Kapitel siehe Band 4
```

### Verzeichnisstruktur

```
src/
├── 代码清单1-* … 代码清单31-*   # Kapitel 1-31, insgesamt 161 Listing-Dateien (Namensschema: 代码清单N-M_ 描述.扩展名)
└── extracted_code_manifest.json   # Index aller Listings (title/lang/chapter_file/line/extracted_file/source)
```
