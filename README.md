# Ctrl Alt Meet

Konferenzplattform für die FrontendNow, Projektarbeit in der LV NextGen Web Frontends 1A. Die App ist als PWA installierbar und funktioniert nach dem ersten Besuch auch ohne Verbindung.

## Voraussetzungen

- Node.js 22.22.3 oder neuer, empfohlen 24 LTS
- npm 11.19.0 (wie in der CI)

## Setup

```bash
npm install -g npm@11.19.0
npm ci
```

## Entwicklung starten

```bash
npm run dev
```

Die App läuft danach unter http://localhost:3000.

## Weitere Befehle

```bash
npm run build     # Produktionsbuild erstellen
npm run preview   # Produktionsbuild lokal testen
npm run lint      # ESLint, bricht schon bei einer Warnung ab
npm run lint:fix  # automatisch behebbare Lint-Fehler korrigieren
npm run typecheck # Typprüfung inklusive Vue-Templates (vue-tsc)
```

## Rendering-Strategie

Jeder Seitentyp wird passend zu seinen Daten gerendert. Die Begründung steht in der [Rendering-Strategie-ADR](docs/schritt2/01-rendering-strategie-adr.md), die Umsetzung in den `routeRules` der `nuxt.config.ts`.

| Route | Strategie | Warum |
|---|---|---|
| `/`, `/speakers`, `/speakers/:id` | SSG, beim Build vorgerendert | Inhalte ändern sich zur Laufzeit nicht |
| `/sessions`, `/sessions/:id` | ISR-Prinzip mit `swr: 60` | für alle gleich, Zeit und Raum können sich ändern |
| `/my-program` | CSR, nur im Browser | gemerkte Sessions liegen nur im `localStorage` |
| `/offline` | SSG, beim Build vorgerendert | Offline-Seite, wird vom Service Worker vorab gespeichert |

Die Session-Übersicht liefert alle 20 Sessions im HTML, gefiltert wird im Browser. Die Daten kommen zur Laufzeit über `/api/conference`, damit Zeitänderungen ohne neuen Build sichtbar werden.

## PWA und Offline

Manifest und Service Worker erzeugt `@vite-pwa/nuxt` aus dem Block `pwa` in der `nuxt.config.ts`. Die Begründung steht im [Offline-Konzept](docs/schritt3/02-offline-strategie-konzept.md) und im [Entscheidungsprotokoll](docs/schritt3/03-entscheidungsprotokoll.md).

| Datentyp | Strategie |
|---|---|
| App-Shell, Startseite, Icons, Token-CSS | Cache-First, vorab gespeichert |
| Speaker-Seiten | Cache-First, alle 18 vorab gespeichert |
| Session-Daten (`/api/conference`) und Session-Seiten | Stale-While-Revalidate |
| „Mein Programm“ | Seite vorab gespeichert, IDs im `localStorage` |
| Google Fonts | Cache-First, beim ersten Laden gespeichert |

Service Worker und Caches greifen nur im Production-Build. Zum Testen:

```bash
npm run build
npm run preview
```

Dann http://localhost:3000 öffnen, in den Chrome-DevTools unter Application prüfen, ob der Service Worker aktiv ist, und unter Network auf „Offline“ schalten. Die Nachweise stehen im [Verifikations-Nachweis](docs/schritt3/04-verifikations-nachweis.md).

## Qualitäts-Gate

Lint und Typecheck laufen an zwei Stellen und blockieren bei Fehlern. Die Begründung und die Nachweise stehen im [AI-LOG Franziska Reichhold](docs/schritt4/AI-LOG-Reichhold.md).

| Sperre | Datei | Wann |
|---|---|---|
| Pre-Commit-Hook (Husky) | `.husky/pre-commit` | vor jedem lokalen Commit, wird mit `npm ci` automatisch eingerichtet (npm 11.19.0 wie in der CI) |
| GitHub Action | `.github/workflows/lint.yml` | bei jedem Push und Pull Request, fängt auch `git commit --no-verify` ab |

Unter Windows läuft der Hook über VS Code oder das Terminal. In GitHub Desktop scheitert er mit `execvpe(/bin/bash) failed`, weil dort die WSL-Bash statt der Git-Bash gefunden wird. Mit npm 10 schlägt `npm ci` fehl (`Missing: crossws@0.4.17 from lock file`), vorher `npm install -g npm@11.19.0` ausführen und nicht auf `npm install` ausweichen, weil das die `package-lock.json` umschreibt.

Die Regeln stehen in der `eslint.config.mjs`. Zusätzlich zur Nuxt-Konfiguration sind `no-explicit-any`, `no-unused-vars`, `no-magic-numbers`, `no-console` und `eqeqeq` auf `error` gesetzt.

## Projektstruktur

```
app/
  pages/           Seiten, eine Datei pro Route, inklusive Offline-Seite
  components/
    base/          generische UI Bausteine ohne Konferenzdaten
    layout/        Header, Footer, Seitenrahmen
    features/      fachliche Komponenten (sessions, speakers, program)
  composables/     geteilte Logik (useConferenceData, useSessionFilter, useMyProgram, formatDay)
  plugins/         client only Plugins (Persistenz von Mein Programm, Konferenzdaten für den Offline-Cache)
  data/            conference-data.json
server/
  api/             Server-Route /api/conference, liest den Datensatz zur Laufzeit
public/            Logo, App-Icons und Favicon
tokens/
  tokens.css       Design Tokens, global eingebunden über nuxt.config.ts
pwa-assets.config.ts  erzeugt die App-Icons aus public/logo.svg
docs/
  schritt1/        Branding, ADRs und State Management Konzept
  schritt2/        Rendering-Strategie-ADR und AI-LOGs
  schritt3/        PWA-Setup, Offline-Konzept, Entscheidungsprotokoll, Nachweis und AI-LOGs
  schritt4/        AI-LOGs und Nachweise zum Qualitäts-Gate
eslint.config.mjs  ESLint-Regeln für das Qualitäts-Gate
```

## Dokumentation
### Schritt 1

- [01 Branding und Design Tokens](docs/schritt1/01-branding-design-tokens.md)
- [02 Architektur-ADR](docs/schritt1/02-architektur-adr.md)
- [03 State Management Konzept](docs/schritt1/03-state-management-konzept.md)
- [04 Technologie-ADR](docs/schritt1/04-technologie-adr.md)
- [AI-LOG Schritt 1](docs/schritt1/AI-LOG.md)

### Schritt 2

- [01 Rendering-Strategie-ADR](docs/schritt2/01-rendering-strategie-adr.md)
- [AI-LOG Verena Schwendinger](docs/schritt2/AI-LOG-Schwendinger.md)
- [AI-LOG Franziska Reichhold](docs/schritt2/AI-LOG-Reichhold.md)

### Schritt 3

- [01 PWA-Setup](docs/schritt3/01-pwa-setup.md)
- [02 Offline-Strategie-Konzept](docs/schritt3/02-offline-strategie-konzept.md)
- [03 Entscheidungsprotokoll](docs/schritt3/03-entscheidungsprotokoll.md)
- [04 Verifikations-Nachweis](docs/schritt3/04-verifikations-nachweis.md)
- [AI-LOG Verena Schwendinger](docs/schritt3/AI-LOG-Schwendinger.md)
- [AI-LOG Franziska Reichhold](docs/schritt3/AI-LOG-Reichhold.md)

### Schritt 4

- [AI-LOG Verena Schwendinger](docs/schritt4/AI-LOG-Schwendinger.md)
- [AI-LOG Franziska Reichhold](docs/schritt4/AI-LOG-Reichhold.md)

## AI-Reflexion

Antworten zu Schritt 4, zuerst einzeln, danach eine gemeinsame Schlussbemerkung.

### Franziska Reichhold (Teil B, Qualitäts-Gate)

**i. Was hat mich beim AI-Einsatz am meisten überrascht?**

Überrascht hat mich, wie unterschiedlich verlässlich Claude ist. Die schwierige Diagnose stimmte. Als die GitHub Action rot war, obwohl lokal alles lief, fand Claude heraus, dass npm 10 unsere mit npm 11 geschriebene `package-lock.json` anders auflöst. Selbst hätte ich dort lange gesucht. Bei einfachen Dingen lag Claude daneben. `const unused = 5` wird nicht als Magic Number gemeldet, und die Zeilennummern in der `nuxt.config.ts` stammten aus einem alten Lint-Lauf. Seitdem prüfe ich jede Vorhersage über ein Tool mit einem echten Lauf, deshalb habe ich jede Regel einzeln mit `app/lint-test.ts` ausgelöst.

**ii. Wo habe ich einen AI-Vorschlag bewusst abgelehnt oder stark verändert?**

Beim ersten Lint-Lauf kamen alle zwölf Fehler aus den Workbox-Regeln der `nuxt.config.ts`. Die einfache Lösung wäre gewesen, `no-magic-numbers` für diese Datei abzuschalten. Das habe ich abgelehnt. Ein Gate, das beim ersten Treffer eine Ausnahme bekommt, gibt beim nächsten AI-Code genauso nach. Jetzt gibt es benannte Konstanten wie `HTTP_OK` und `ONE_YEAR_IN_SECONDS`. In der CI hat Claude `npm@12` vorgeschlagen. Nach `npm -v` habe ich genau 11.19.0 gepinnt, damit CI und lokal gleich laufen. Beide Vorschläge hätten funktioniert, das Gate aber weniger streng oder weniger reproduzierbar gemacht.

**iii. Wo würde ich AI künftig bewusst nicht einsetzen?**

Bei Sicherheit und Berechtigungen entscheide ich selbst. `allowScripts` pauschal mit `--all` freizugeben oder `npm audit fix --force` hätte die Installation schnell gelöst, aber alle Install-Scripts erlaubt oder Major-Upgrades erzwungen. Freigegeben habe ich nur `esbuild@0.28.2`. Auch den Nachweis, dass das Gate blockt, überlasse ich nicht der AI. Claude hatte vorhergesagt, welche Zeilen `no-magic-numbers` meldet, und lag falsch. Ob eine Regel oder Sperre greift, zeigt nur der echte Lauf, also der blockierte Commit, der rote CI-Log und der gesperrte PR. Erst mit dem Ruleset auf `main` war der Merge wirklich gesperrt.

### Verena Schwendinger (Teil A, Barrierefreiheit)

**i. Was hat mich beim AI-Einsatz am meisten überrascht?**

Überrascht hat mich, wie sicher Claude auch dann klang, wenn es danebenlag. In der ersten Analyse nannte es fehlende `:focus-visible`-Styles als Mangel, obwohl in `app.vue` längst eine globale Regel steht. Es hatte nur die Komponenten gelesen. Beim zweiten Blick in `tokens.css` kam dann ein echter, versteckter Fehler heraus: Fokusring und Header-Hintergrund sind beide `green-700`, der Kontrast lag bei 1,0:1, der Fokus war im Header also unsichtbar. Dieselbe Analyse lieferte damit einen falschen und einen echten Befund, beide gleich überzeugend formuliert. Unterscheiden konnte ich sie nur durch den Abgleich mit dem Code.

**ii. Wo habe ich einen AI-Vorschlag bewusst abgelehnt oder stark verändert?**

Claude schlug vor, dem Button „Zum Programm hinzufügen“ `aria-pressed` zu geben. Das habe ich verworfen. Der Button wechselt seine Beschriftung bereits zu „Aus Programm entfernen“. Mit `aria-pressed` zusätzlich würde der Screenreader den Zustand doppelt ansagen, etwa „Aus Programm entfernen, gedrückt“, und das klingt, als wäre die Aktion schon ausgeführt. Der Vorschlag war nicht falsch, für unseren Button aber die schlechtere Lösung. Stark verändert habe ich außerdem die Testanleitung. Claude wollte den Fokusring auch im Dark Mode prüfen und hatte dafür schon einen Kontrastwert ins Log geschrieben. Beim Test ließ sich kein Dark Mode aktivieren, weil unser Dark Theme in `tokens.css` nur auskommentiert vorbereitet ist. Den Wert habe ich gestrichen.

**iii. Wo würde ich AI künftig bewusst nicht einsetzen?**

Bei Tastatur- und Screenreader-Tests. Claude konnte belegen, dass `aria-labelledby`, `role="search"` und die unsichtbaren Präfixe im HTML stehen. Ob das etwas bringt, zeigte erst mein eigener Durchlauf: Die Windows-Sprachausgabe sagt jetzt „Sessions, Liste“, vorher hatte die Liste keinen Namen, der Filter ist als „Suchen-Landmark“ anspringbar, und die Tags werden als „Level: Einsteiger“ vorgelesen. Dass der Fokusring im Header vorher unsichtbar war, sieht man ebenfalls erst beim Tabben. Auch Lighthouse half hier nicht. Der Lauf scheiterte lokal an einer Chrome-Zwischenseite, und die Präfixe der Tags hätte es ohnehin nicht erkannt. Barrierefreiheit muss man ausprobieren, nicht nur im Code nachlesen.

### Gemeinsame Schlussbemerkung

Einig sind wir uns, dass Claude bei den schwierigen Diagnosen richtig lag (npm-Versionen in der CI, unsichtbarer Fokusring im Header) und bei scheinbar einfachen Aussagen danebenlag (Magic Numbers, `:focus-visible`, ein nicht existierender Dark Mode), und zwar immer gleich selbstsicher. Bei uns beiden kam der eigentliche Nachweis erst durch den echten Lauf: der gesperrte PR mit Ruleset bei B, die Sprachausgabe bei A. Unterschiedlich gewichten wir, wo AI fehl am Platz ist: Franziska zieht die Grenze bei Sicherheit und Berechtigungen, Verena bei Tests, die nur ein Mensch wahrnehmen kann.

## Team

- Verena Schwendinger
- Franziska Reichhold
