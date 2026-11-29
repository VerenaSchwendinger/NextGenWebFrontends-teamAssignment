# AI-Log Reichhold Schritt 4

_Einsatz von KI bei Teil B (Linter als Qualitäts-Gate) für Ctrl Alt Meet. Branch `06b_aiWorkflow`, Testbranch `test/lint-gate`._

---

### 2026-11-24 · Angabe analysieren, Scope für A und B abwägen

- **Tool** Claude (Desktop-App, Projekt NextGenWebFrontend, Lesezugriff auf das lokale Repo)
- **Prompt** „bitte erkläre assignment 06b, eine aufstellung, möglichkeiten, was könnte mit ai-unterstützung erweitert oder refactoret werden? und erstelle einen ersten draft“ [Angabe 06b als PDF angehängt]
- **Zweck** Überblick über die vier Teilaufgaben und eine Scope-Entscheidung für A, die zum bestehenden Code passt, statt zu den Beispielen der Angabe
- **Übernommen** Die Analyse, dass beide Filter-Beispiele der Angabe bereits umgesetzt sind (`level` und die UND-Verknüpfung von `track` und `day` in `useSessionFilter.ts`). Die Bewertung der Varianten (Format-Filter als einziger echter neuer Filter, Debouncing bei 20 Sessions und `<select>`-Feldern ohne messbaren Effekt). Der Hinweis, dass das Schritt-3-Log nur drei der jetzt sieben Pflichtfelder hatte.
- **Korrigiert/Abgelehnt** Den Vorschlag getrennter Branches pro Person haben wir verworfen und wie in den bisherigen Schritten einen gemeinsamen Branch (`06b_aiWorkflow`) angelegt. Die Autorschaft bleibt über die Commit-Autoren nachvollziehbar. Den Format-Filter haben wir nicht umgesetzt. Vor der Umsetzung haben Verena und ich uns per Nachricht gemeinsam für Barrierefreiheit entschieden, weil das die einzige Variante mit echten Mängeln im bestehenden Code war.
- **Prüfmethode** Manuelles Review der Aussagen gegen den Code (`useSessionFilter.ts`, `conference-data.json`, Verteilung der Formate 16 Vortrag, 3 Workshop, 1 Podium). `git log` bestätigte, dass bisher kein Linter, Hook oder Workflow existierte.

### 2026-11-24 · Konzept für das Gate

- **Tool** Claude (Desktop-App)
- **Prompt** „teil b, bitte erkläre was und wie zu tun ist“
- **Zweck** Eine Architektur für das Gate, die nicht nur lokal wirkt, plus Regelauswahl gegen typische AI-Code-Smells
- **Übernommen** Zwei Sperren statt einer. Husky als Pre-Commit-Hook (lokal, schnelles Feedback) und eine GitHub Action (fängt `git commit --no-verify` ab, läuft in frischer Umgebung). ESLint statt Biome, weil `@nuxt/eslint` `.vue`-Dateien inklusive Template vollständig parst. Flat Config über `withNuxt()`, ergänzt um `no-explicit-any`, `no-unused-vars`, `no-magic-numbers`, `no-console` und `eqeqeq`, alle auf `error`. `--max-warnings=0`, damit auch Regeln auf Warnstufe den Exit-Code auf 1 setzen. Zusätzlich `nuxi typecheck` (vue-tsc), weil `tsc --noEmit` die Vue-Templates nicht versteht.
- **Korrigiert/Abgelehnt** Am Konzept nichts verworfen.
- **Prüfmethode** Manuelles Review gegen die Mindestanforderungen aus Teil B der Angabe (Regel gegen `any`, Regel gegen AI-Code-Smells, blockierender Hook oder CI-Check, `tsc --noEmit` empfohlen). Alle Punkte sind abgedeckt, `tsc --noEmit` ist durch `nuxi typecheck` ersetzt, weil es die Vue-Templates nicht prüft. Die Wirksamkeit habe ich danach Teil für Teil nachgewiesen (5 errors mit `app/lint-test.ts` auf Stand `ce7b26d`, Testdatei nicht committet, Hook mit `code 1`, CI Lint #3 rot).

### 2026-11-27 · Installation scheitert an npm `allowScripts`

- **Tool** Claude (Desktop-App)
- **Prompt** „erkläre error msg:“ [Terminal-Ausgabe von `npx nuxi module add eslint` mit `npm error code EALLOWSCRIPTS` eingefügt]
- **Zweck** Verstehen, warum der Standardbefehl aus der Nuxt-Doku in unserer Umgebung fehlschlägt
- **Übernommen** Die Diagnose. Ab npm 11.17 sind Install-Scripts von Abhängigkeiten nur noch über das Feld `allowScripts` in der `package.json` erlaubt. `nuxi` übergibt intern das Flag `--allow-scripts`, das npm in Projekt-Installationen ablehnt, und hat danach auch die `nuxt.config.ts` nicht angepasst. Workaround von Hand mit `npm i -D @nuxt/eslint eslint`, Modul manuell in `modules` eintragen, `npx nuxi prepare`.
- **Korrigiert/Abgelehnt** Der ursprünglich vorgeschlagene Befehl `nuxi module add eslint` funktioniert mit unserer npm-Version nicht und wurde ersetzt. Für `esbuild` (Postinstall-Script) habe ich gezielt nur dieses eine Paket mit fester Version freigegeben (`"esbuild@0.28.2": true`) und nicht pauschal mit `--all`, damit die Schutzfunktion erhalten bleibt. Die 22 gemeldeten Vulnerabilities habe ich bewusst nicht mit `npm audit fix --force` behandelt, weil das Major-Upgrades erzwingt und mit Schritt 4 nichts zu tun hat.
- **Prüfmethode** Runtime-Check. `.nuxt/eslint.config.mjs` wurde erzeugt, `npm run lint` lief ohne `ERR_MODULE_NOT_FOUND`. Commit `7911efd`.

### 2026-11-27 · Erster Lint-Lauf über den Bestandscode

- **Tool** Claude (Desktop-App)
- **Prompt** [Ausgabe von `npm run lint` eingefügt, 13 problems (12 errors, 1 warning)]
- **Zweck** Die Treffer bewerten und entscheiden, ob Code oder Regel angepasst wird
- **Übernommen** Alle 12 Fehler lagen in den Workbox-Regeln der `nuxt.config.ts` aus Schritt 3 (`statuses: [200]` und `maxAgeSeconds: 60 * 60 * 24 * 365`). Benannte Konstanten `HTTP_OK`, `OPAQUE_RESPONSE` und `ONE_YEAR_IN_SECONDS`. `OPAQUE_RESPONSE = 0` bekam einen Namen, obwohl die Regel die 0 nicht meldet, weil Cross-Origin-Antworten von Google Fonts im Service Worker Status 0 haben und `[0, HTTP_OK]` ohne Namen unverständlich wäre. Die Warnung `vue/html-self-closing` bei `<img />` in `AppHeader.vue` per `npm run lint:fix` behoben.
- **Korrigiert/Abgelehnt** Die Rechnung `60 * 60 * 24 * 365` innerhalb der Konstante wird von `no-magic-numbers` ebenfalls gemeldet, deshalb steht dort das Literal `31_536_000` mit erklärendem Kommentar. Die Alternative, die Regel für `nuxt.config.ts` abzuschalten, habe ich abgelehnt, weil eine Ausnahme beim ersten Treffer das Gate schwächt. Die von Claude genannten Zeilennummern stimmten nicht mehr, weil sie aus der Lint-Ausgabe vor dem Einfügen der Konstanten stammten (Versatz um sieben Zeilen). Ersetzt habe ich deshalb per Suchen und Ersetzen in der Reihenfolge `[0, 200]`, `[200]`, Rechnung.
- **Prüfmethode** Erneuter Lint-Lauf ohne Ausgabe, `$LASTEXITCODE` 0. `npm run dev` gestartet, Header-Logo und Caching-Konfiguration unverändert funktionsfähig. Commit `f1a5bd0`.

### 2026-11-27 · Gegenprobe der Regeln und Typecheck

- **Tool** Claude (Desktop-App)
- **Prompt** „wie kann ich das testen:“ [Ausgabe von `npm run lint` mit der Testdatei `app/lint-test.ts` eingefügt]
- **Zweck** Sicherstellen, dass jede konfigurierte Regel tatsächlich greift, statt aus einer leeren Ausgabe auf ein funktionierendes Gate zu schließen
- **Übernommen** Testdatei mit je einem Verstoß pro Regel. Alle fünf Regeln haben angeschlagen. Danach `typescript` und `vue-tsc` installiert und `nuxi typecheck` als Script ergänzt.
- **Korrigiert/Abgelehnt** Claude hatte vorhergesagt, dass auch `const unused = 5` und `export const value: any = 42` als Magic Numbers gemeldet werden. Das ist falsch. Eine Zahl, die direkt einer `const` zugewiesen wird, gilt für die Regel als benannt, gemeldet wurde nur die `3` im Vergleich.
- **Prüfmethode** Linter-Lauf mit absichtlich fehlerhafter Datei, 5 errors, Exit-Code 1. `npm run typecheck` auf dem Bestandscode mit Exit-Code 0. Stand `ce7b26d`, Testdatei nicht committet.

### 2026-11-27 · Pre-Commit-Hook mit Husky

- **Tool** Claude (Desktop-App)
- **Prompt** [Ausgabe des blockierten Commits und anschließend die Git-Warnung `LF will be replaced by CRLF` eingefügt]
- **Zweck** Lint und Typecheck verbindlich vor jeden Commit schalten und die Hook-Datei plattformunabhängig machen
- **Übernommen** `husky init`, Inhalt von `.husky/pre-commit` ersetzt durch `npm run lint` und `npm run typecheck`. Das Script `prepare` sorgt dafür, dass der Hook bei Verena mit `npm install` automatisch eingerichtet wird. Eine `.gitattributes` mit `.husky/* text eol=lf`, weil ein Shell-Script mit CRLF unter Linux und macOS an `\r` scheitert.
- **Korrigiert/Abgelehnt** Der von `husky init` erzeugte Standardinhalt `npm test` wurde entfernt, weil es kein Test-Script gibt und jeder Commit scheitern würde. Die `.gitattributes` habe ich erst nach dem Husky-Commit erstellt und deshalb als eigenen Commit nachgezogen. Die Hook-Datei selbst lag dank `core.autocrlf` ohnehin schon mit LF im Repo.
- **Prüfmethode** Commit mit `app/lint-test.ts` wurde abgebrochen (`husky - pre-commit script failed (code 1)`), es wurde kein Hash vergeben und `git log` zeigte keinen neuen Commit. Der Typecheck lief dabei gar nicht mehr, der Hook bricht beim ersten Fehler ab. Sauberer Commit `10da8d7` lief durch Lint und Typecheck (`Type check passed in 2.87s`) und wurde angelegt. Commits `c2a87f0` und `10da8d7`. Nachweis im Screenshot [Pre-Commit blockiert](assets/b_pre-commit-blockiert.png).

### 2026-11-27 · GitHub Action scheitert an unterschiedlichen npm-Versionen

- **Tool** Claude (Desktop-App)
- **Prompt** „warum ist der ci run rot:“ [Screenshot der Commit-Liste auf GitHub mit rotem Kreuz bei `add github action running lint and typecheck` eingefügt]
- **Zweck** Ursache des roten CI-Laufs finden, obwohl lokal alles grün war
- **Übernommen** Claude hat den Lauf mit einem Klon des Branches nachgestellt. `npm ci` scheiterte mit npm 10 (Standard bei Node 22 auf GitHub) an `Missing: crossws@0.4.17 from lock file`. Die `package-lock.json` wurde lokal mit npm 11 geschrieben, und npm 10 löst diese Abhängigkeit anders auf. `npm ci` bricht bei jeder Abweichung zwischen Lockfile und Auflösung ab. Lösung ist ein Schritt `npm install -g npm@11.19.0` vor `npm ci`.
- **Korrigiert/Abgelehnt** Claude hatte zuerst `npm@12` vorgeschlagen. Nach Prüfen meiner lokalen Version (`npm -v` 11.19.0) habe ich die exakte Version gepinnt und nicht nur die Hauptversion, damit CI und lokale Umgebung reproduzierbar identisch bleiben. Außerdem lag der Ordner `workflows` zuerst im Projekt-Root statt unter `.github`, `git add` meldete `pathspec did not match`, danach verschoben.
- **Prüfmethode** Reproduktion mit drei npm-Versionen (10 scheitert, 11.19.0 und 12 laufen mit Exit-Code 0 durch `ci`, `lint` und `typecheck`). Auf GitHub Lint #1 rot nach 12 s, nach dem Fix Lint #2 grün in 40 s. Commits `e90520a` und `e7559b2`. Nachweis im Screenshot [CI vor und nach dem Fix](assets/b_ci-npm-fix.png).

### 2026-11-27 · Gate-Test in der CI

- **Tool** Claude (Desktop-App)
- **Prompt** „fianl run, nohcmal alles testen ob auch alles stimmt“
- **Zweck** Nachweisen, dass die CI fehlerhaften Code auch dann blockiert, wenn der lokale Hook umgangen wird
- **Übernommen** Testbranch `test/lint-gate` mit `app/lint-test.ts`, Commit bewusst mit `--no-verify`, Push. Der Hook wurde vorher ohne `--no-verify` noch einmal ausgelöst, um den Unterschied zu zeigen.
- **Korrigiert/Abgelehnt** Nichts verworfen. Bewusst nicht auf `06b_aiWorkflow` getestet, sondern auf einem eigenen Branch, damit `app/lint-test.ts` nie in den Arbeitsstand oder nach `main` gelangt. Die Annahme, dass ein roter Check den Merge nach `main` sperrt, stimmte erst, nachdem Verena ein Ruleset mit Pflicht-Check `lint` angelegt hatte (siehe Tabelle, PR ohne und mit Ruleset).
- **Prüfmethode** Lint #3 auf `test/lint-gate` rot. Im Log sind `npm ci` grün und `npm run lint` rot mit denselben fünf Fehlern wie lokal, `Process completed with exit code 1`, `npm run typecheck` übersprungen. Die CI ist also wegen der Regelverstöße gescheitert und nicht wegen der Umgebung. Commit `8ef5396`. Nachweis in den Screenshots [Pre-Commit und --no-verify](assets/b_pre-commit-blockiert.png) und [CI Log](assets/b_ci-blockiert-log.png).

---

## Nachweis Block-Mechanismus

| Fall | Ergebnis | Nachweis |
|---|---|---|
| Lokaler Commit mit Lint-Fehlern | blockiert, `code 1`, kein Commit angelegt | ![Pre-Commit blockiert](assets/b_pre-commit-blockiert.png) |
| Lokaler Commit mit `--no-verify` | angelegt (`8ef5396`), Hook umgangen | gleicher Screenshot |
| Lokaler Commit ohne Fehler | angelegt (`10da8d7`) | Terminal-Ausgabe im Eintrag Pre-Commit-Hook |
| CI auf sauberem Stand | grün (Lint #2) | ![CI Übersicht](assets/b_ci-blockiert-uebersicht.png) |
| CI nach `--no-verify` | rot bei `npm run lint` (Lint #3) | ![CI Log](assets/b_ci-blockiert-log.png) |
| Pull Request mit rotem Check, ohne Ruleset | Check rot, Merge trotzdem möglich | ![PR ohne Ruleset](assets/b_pr-ohne-ruleset.png) |
| Pull Request mit rotem Check, mit Ruleset | Merge gesperrt („Required checks failing“) | ![PR gesperrt](assets/b_pr-gesperrt.png) |
| Hook bei Verena | eingerichtet über `npm ci`, lief bei allen ihren Commits (`92c30b5` bis `6394dde`) durch, lokal brauchte sie ebenfalls npm 11.19.0. Gegenprobe mit fehlerhafter Testdatei: blockiert mit vier Fehlern, `code 1`, kein Commit angelegt | AI-LOG Schwendinger, Eintrag „Lokale Installation“, und ![Pre-Commit blockiert bei Verena](assets/b_pre-commit-blockiert-verena.png) |

### Gate-Konfiguration im Überblick

| Sperre | Datei | Prüft | Blockt durch |
|---|---|---|---|
| Pre-Commit | `.husky/pre-commit` | `npm run lint`, `npm run typecheck` | Exit-Code ungleich 0 bricht `git commit` ab |
| CI | `.github/workflows/lint.yml` | `npm ci`, `lint`, `typecheck` | roter Status-Check, Merge nach `main` über ein Ruleset mit Pflicht-Check `lint` gesperrt |

| Regel | Stufe | Wogegen |
|---|---|---|
| `@typescript-eslint/no-explicit-any` | error | `any` als Ausweg bei komplizierten Typen |
| `@typescript-eslint/no-unused-vars` | error | Reste von generiertem Code, ungenutzte Imports |
| `@typescript-eslint/no-magic-numbers` | error | unbenannte Zahlen ohne Kontext |
| `no-console` | error | vergessene Debug-Ausgaben |
| `eqeqeq` | error | `==` mit impliziter Typumwandlung |
| `--max-warnings=0` | Script | Warnungen blocken ebenfalls |
| `nuxi typecheck` | Script | Typfehler inklusive Vue-Templates, implizites `any` |

---

## Bewusst nicht mit AI erzeugt

**Stelle** Der Eintrag `"allowScripts": { "esbuild@0.28.2": true }` in der `package.json`.

**Begründung** Claude hat erklärt, warum npm die Installation blockiert, die Entscheidung, was freigegeben wird, habe ich selbst getroffen. Mit `--all` oder ohne feste Version hätten alle Abhängigkeiten, auch künftige, Install-Scripts ausführen dürfen. Das ist eine Sicherheitsentscheidung für das ganze Projekt und betrifft auch Verena. Deshalb habe ich nur das eine Paket mit fester Version freigegeben, das die Installation wirklich braucht, und geprüft, dass `npm ci` damit lokal und in der CI durchläuft.

---

## Cross-Review durch Verena Schwendinger (2026-11-29)

**Geprüft** `eslint.config.mjs`, `.husky/pre-commit`, `.github/workflows/lint.yml` und dieses AI-LOG.

**Ergebnis** Teil B erfüllt alle Mindestanforderungen der Angabe. Sehr gut finde ich, dass Franziska `no-magic-numbers` für die `nuxt.config.ts` nicht einfach abgeschaltet hat, sondern benannte Konstanten wie `HTTP_OK` und `ONE_YEAR_IN_SECONDS` eingeführt hat. Damit gilt das Gate für Bestandscode genauso streng wie für neuen AI-Code. Die Nachweis-Tabelle macht die Prüfmethoden für mich gut nachvollziehbar: Jeder Fall vom blockierten Commit bis zum gesperrten PR hat einen eigenen Screenshot, und der Test mit `--no-verify` lief bewusst auf `test/lint-gate`, damit die Testdatei nie in den Arbeitsstand gelangt. Dass die falsche Vorhersage von Claude zu `const unused = 5` offen im Log steht, macht die Gegenprobe glaubwürdig.

**Eigene Gegenprobe** Den Hook habe ich bei mir selbst unter Windows in VS Code ausgelöst. Eine Testdatei mit `any`, `==`, `console.log` und einer Magic Number wurde mit vier Fehlern und `husky - pre-commit script failed (code 1)` abgelehnt, ein Commit entstand nicht (Zeile „Hook bei Verena“ in der Tabelle). Dass npm in der CI auf genau 11.19.0 gepinnt ist, hat mir dabei direkt geholfen: Lokal hatte ich dasselbe Problem mit npm 10, und die Lösung stand schon in Franziskas Log.

**Direkt umgesetzt (in Absprache mit Franziska)**
- README: `npm ci` mit npm 11.19.0 statt `npm install`. Bei mir schlug die npm-Fehlermeldung `npm install` vor, das hätte die `package-lock.json` umgeschrieben.
- README: Hinweis, dass der Hook in GitHub Desktop an der WSL-Bash scheitert (`execvpe(/bin/bash) failed`), in VS Code aber läuft.

**Fazit** Von meiner Seite keine Änderungen nötig, Code und Log passen zusammen.
