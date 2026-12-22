# Agile Heroes Feedback App – Projektanweisungen

## Einstieg

- Codex und Antigravity lesen diese `AGENTS.md` direkt. Claude Code importiert sie über `CLAUDE.md`. Projektregeln nur hier pflegen. Bei Cloud-Apps die verfügbaren Dateien und Regeln gesondert prüfen. Keine automatische Synchronisierung voraussetzen.
- Dieses Repository ist öffentlich. Keine personenbezogenen Daten, Kundendaten oder Zugangsdaten in Anweisungen und Diffs aufnehmen.
- Projektwurzel auch ohne Git feststellen. [Arbeitsstand](docs/arbeitsstand.md), auftragsrelevante Unterordnerregeln und die Projektkarte (`docs/projektkarte.md`, falls vorhanden) lesen. Aktuelle direkte Aufträge haben Vorrang. Fehlende Zugriffe benennen.
- Vor Änderungen Git-Status und parallele Arbeiten prüfen. Vorhandene lokale Änderungen erhalten und Zuständigkeiten absprechen.

## Zusammenarbeit mehrerer KIs

- Ein starkes, verfügbares Modell übernimmt als Orchestrator Planung, Aufteilung, Integration und Abschluss. Es prüft Ergebnisse und Tests selbst. Das tatsächlich verwendete Modell prüfen und fehlende Agentenfunktionen oder Modellwechsel offenlegen.
- In der Feedback-App standardmäßig Sub-Agents für trennbare Aufgaben oder zusätzliche Prüfungen einsetzen. Kleine, eng gekoppelte Arbeiten zusammenlassen. Unabhängige Aufgaben parallel bearbeiten, konkurrierende Schreibzugriffe vermeiden.
- Vor jeder Delegation Verfügbarkeit prüfen und Modell sowie Denkaufwand ausdrücklich wählen. Einfache Aufgaben leicht, Umsetzung leistungsfähig, Architektur, schwierige Fehler und kritische Prüfungen stark besetzen. Codex nutzt dafür den Skill `codex-modellwahl`, sofern verfügbar. Die Codex-Denkstufe `ultra` erfordert eine ausdrückliche Freigabe für diesen Lauf.
- Je Teilauftrag Ziel, Kontext, Zuständigkeit, Dateien, Grenzen und Prüfkriterien nennen. Bei größeren Arbeiten Auftrag, Übergabe und konkreten Stand im Arbeitsstand pflegen.
- **Jede größere Umsetzung erfordert vor Abschluss eine unabhängige Prüfung durch eine zweite KI eines anderen Modellanbieters.** Die prüfende KI darf am geprüften Ergebnis nicht mitgearbeitet haben. Ihr Anbieter muss sich von allen Modellanbietern unterscheiden, die an der Umsetzung des geprüften Stands beteiligt waren. Rollen nach Aufgabe, Fachkenntnis und Verfügbarkeit verteilen. Kein Anbieter hat eine feste Rolle.
- Die prüfende KI beurteilt den konkreten Stand selbst anhand von Auftrag, Prüfkriterien und Nachweisen. Wesentliche Mängel beheben und die Korrekturen unter denselben Bedingungen unabhängig nachprüfen lassen. Wer korrigiert, kann diese Änderung nicht abnehmen. Strengere Prüfregeln bleiben gültig.
- Geprüften Stand, beteiligte Anbieter, Befunde und offene Punkte im Arbeitsstand knapp festhalten. Fehlt eine erforderliche Prüfung oder Nachprüfung, Grund nennen und die Umsetzung als **„Prüfung ausstehend“** kennzeichnen. Die Abnahme bleibt bis dahin offen.

## Was ist dieses Projekt?

Eine Feedback-App für Trainings und Ausbildungen. Teilnehmer wählen zuerst ihre **Ausbildung** und geben dann Feedback zu Inhalten, Didaktik, Gestaltung und Trainer. Die Ergebnisse sind über einen passwortgeschützten Trainer-Bereich einsehbar.

Aktuell vier Ausbildungen, je mit einer **Markenzugehörigkeit** (`brand` in `PROGRAMS`):

- **Agile Heroes Intelligence (`brand: "ahi"`)** – *KI-Manager / KIMA* (mit Modulen), *AI Automation Engineer / AIAE* (ohne Module).
- **Agile Heroes GmbH (`brand: "ahg"`)** – *Systemische Business Coach / SyCo* und *Agile Coach / ACA* (beide mit Modulen).

Der Teilnehmer-Wizard erscheint je nach `brand` im AHI- oder im GmbH-Corporate-Design (siehe „Marken-Theming"). Dashboard & Login behalten die AHI-**Farben**, zeigen aber – wie der Startbildschirm ohne Auswahl – **beide** Marken-Logos (`DualLogo`).

**GitHub:** <https://github.com/BastiiSP/agile-heroes-feedback-app>
**Trainerpasswort:** liegt als Umgebungsvariable `TRAINER_PASSWORD` (nicht im Code).

> Hinweis: Die App wurde von einer Single-File-HTML (React via CDN + Babel) auf **Next.js (App Router, TypeScript)** migriert und wird auf **Vercel** deployt. Die alte Datei `agile-heroes-feedback-app.html` liegt noch zur Referenz im Repo.

## Technischer Aufbau

- **Next.js 15 (App Router)** + **React 19** + **TypeScript**, Build über `next build`
- **Inline-Styles** (kein Tailwind, kein UI-Kit) – das Design ist bewusst 1:1 aus dem MVP übernommen
- **Google Apps Script** als Backend-API – verarbeitet Einreichungen und liefert Trainerdaten
- **Google Sheets** als Datenbank (hinter dem Apps Script)
- **Vercel** für Hosting (Push zu GitHub → automatisches Deploy)

### Wichtig: Backend-Aufrufe laufen über Route Handlers

Der Browser spricht **nie direkt** mit Google Apps Script, sondern nur mit den eigenen API-Routen unter `app/api/`. Diese rufen das Apps Script serverseitig auf (`lib/appsScript.ts`). Dadurch bleiben `GOOGLE_APPS_SCRIPT_URL` und `TRAINER_PASSWORD` echte Server-Secrets und tauchen nie im Client-Bundle auf.

- `GET  /api/trainers` → **vollständige** Trainerliste (modul-unabhängig) als `Trainer[]` (`{ name, rufname? }`). Das Apps Script liefert bei `getTrainers` die gesamte, deduplizierte Liste aus dem Tab „Trainer" (Spalte A = Vollname, optionale Spalte B „Rufname"; der `modul`-Parameter wird ignoriert). `getTrainers()` in `lib/appsScript.ts` macht dafür **einen** Aufruf und normalisiert defensiv: alte reine Namenslisten (`string[]`) werden weiterhin akzeptiert. Der Rufname dient nur Suche + Anzeige im `TrainerPicker`; gespeichert/gesendet wird stets der Vollname.
- `POST /api/feedback` → Feedback einreichen (server-to-server, awaited); Payload enthält `ausbildung`

- `POST /api/trainer` → Passwort serverseitig prüfen, bei Erfolg alle Feedbacks geparst zurückgeben (401 bei falschem Passwort)

## Umgebungsvariablen

In `.env.local` (lokal, gitignored) bzw. in den Vercel-Project-Settings:

```text
GOOGLE_APPS_SCRIPT_URL   – Google Apps Script Endpoint (nie ändern!)
TRAINER_PASSWORD         – Passwort für den Trainer-Bereich
```

`.env.example` (committed) dokumentiert die nötigen Keys. **Niemals** mit `NEXT_PUBLIC_` prefixen – sonst landen sie im Browser.

## App-Struktur

**Views** (`view`-State in `app/page.tsx`): `form` | `confirm` | `thanks` | `trainer-login` | `trainer`.

**Formular-Schritte (Wizard):** Die Schrittfolge ist **nicht mehr fest indexiert**, sondern wird per `buildSteps(program)` aus dem State abgeleitet (Step-Deskriptoren mit `kind`: `program | module | trainer | rating | open | name`). `step` ist der Index in dieses Array; `canProceed()` und das Rendering in `FeedbackWizard` schalten auf `steps[step].kind`.

- `program`: Ausbildung auswählen (aus `PROGRAMS`)
- `module`: Modul auswählen (aus `program.modules`) – **entfällt automatisch, wenn die Ausbildung keine Module hat** (z.B. AIAE)
- `trainer`: Trainer auswählen über die suchbare Liste (`TrainerPicker`, lädt alle Trainer einmalig beim Mount)
- `rating` (×4): Bewertungen (Sterne + Follow-up) aus `program.ratings`
- `open` (×3): Offene Fragen aus `program.openQuestions`
- `name`: Name eingeben (optional) → confirm → thanks

Die `TopicNav` (Themen-Leiste) und `ProgressBar` leiten sich beide aus dem `steps`-Array + `phaseOf()` ab. Bewertungs-/Fragetexte sind pro Ausbildung in `lib/constants.ts` definiert (`KIMA_RATINGS`/`KIMA_OPEN` etc.); die `RatingId`s/`OpenQuestionId`s bleiben über **alle** Ausbildungen identisch, nur die Anzeigetexte unterscheiden sich. SyCo/ACA wiederverwenden `KIMA_RATINGS` und haben eigene `SYCO_MODULES`/`ACA_MODULES` + `SYCO_OPEN`/`ACA_OPEN`.

**Neue Ausbildung hinzufügen:** Eintrag in `PROGRAMS` (`id`, `label`, `brand`, `modules`, `ratings`, `openQuestions`). Solange dieselben `RatingId`s/`OpenQuestionId`s genutzt werden, **kein GAS-/Sheet-Change nötig** (Spalten-Vertrag bleibt intakt). Der Modul-Schritt entsteht automatisch, wenn `modules.length > 0`.

> ⚠️ **Gotcha:** Der Modul-Schritt im `FeedbackWizard` rendert die Module der **gewählten** Ausbildung (`currentProgram.modules`), **nicht** die globale `MODULES`-Konstante. `MODULES` ist nur die KIMA-Liste – sie hier zu verwenden zeigt allen anderen Ausbildungen die falschen Module.

## Design-System

**Farben (`C`-Objekt in `lib/constants.ts`):**

- `C.pink` (#db73a6) – AHI rating-Phase, Sterne, Akzente
- `C.teal` (#87cdcb) – AHI setup-Phase, Labels, Kurs-Buttons
- `C.gold` (#e8c07a) – AHI reflexion-Phase, offene Fragen
- `C.green`/`C.yellow`/`C.orange` (#cde86a / #fcd600 / #feaf48) – GmbH-Kernfarben (setup/reflexion/rating)
- `C.dark` (#212121) – Hintergrund · `C.text` (#f0f0f0) – Text

**Font:** Nunito (Google Fonts via `<link>` in `app/layout.tsx`) – für beide Marken gleich.
**Stil:** Dark Mode, abgerundete Buttons, animierter Mesh-Hintergrund (dekorativ, nicht anfassen)

### Marken-Theming (AHI vs. AHG)

Der Wizard wird per **React-Context** gethemt – **nicht** über harte `C`-Farben in den Komponenten:

- `lib/theme.ts`: `Theme` (3 Phasenfarben setup/rating/reflexion + Logo + Mesh-Gradient), `AHI_THEME`/`AHG_THEME`, `phaseColorT(theme, phase)`, `themeForProgramId(id)`.
- `components/ThemeContext.tsx`: `ThemeProvider` + `useTheme()`. **Default-Wert = `AHI_THEME`** → Komponenten ohne Provider (Dashboard, Login) bleiben automatisch AHI.
- `app/page.tsx` umschließt **nur** die Teilnehmer-Views (`form`/`confirm`/`thanks`) mit `<ThemeProvider value={themeForProgramId(selectedProgram)}>`. Die Trainer-Views (`trainer-login`/`trainer`) bleiben bewusst **ohne** Provider.
- Wizard-Komponenten (`FeedbackWizard`, `MeshBg`, `AHILogo`, `StarRating`, `ProgressBar`, `TopicNav`, `ConfirmView`, `ThanksView`) lesen Farben/Logo via `useTheme()`.
- `lib/styles.ts`: `modBtn(sel, color?)`, `taStyle(highlight, color?)`, `btnPrimary(color)` sind farbparametrisiert; **Default-Argumente reproduzieren exakt das alte AHI-Aussehen**. `textOn(color)` wählt dunklen Text auf hellen Markenfarben (Gold/Grün/Gelb/Orange), sonst weiß.
- GmbH-Logo: `public/agile-heroes-logo.png` (rundes Piktogramm, ohne „INTELLIGENCE"-Unterzeile). AHI-Logo: `public/ahi-logo.svg`.
- `components/DualLogo.tsx`: beide Embleme + ein „AGILE HEROES"-Wortzug (themeless). Verwendet im Startbildschirm (Programm-Schritt ohne Auswahl) und auf den Trainer-Seiten (`TrainerLogin`, `TrainerDashboard`).
- UX: Erneuter Klick auf eine bereits gewählte Ausbildung/Modul **wählt sie ab** (`handleSelectProgram`/`handleSelectModule` in `app/page.tsx` togglen).

**Beim Anfassen des Wizards:** neue Farben aus `useTheme()` beziehen, keine `C.pink`/`C.teal`/`C.gold` hartcodieren – sonst bricht das GmbH-Theme.

## Was nicht angefasst werden darf

- `GOOGLE_APPS_SCRIPT_URL` (Env) – nie ändern, sonst bricht die gesamte Datenanbindung
- Die deutschen Spaltennamen im Mapping in `lib/appsScript.ts` (`"Inhalte ★"` etc.) – müssen zum Sheet passen und identisch in `FEEDBACK_HEADERS` in `gas/Code.js` stehen (beide Seiten desselben Vertrags)
- Das Design-System (Farben, Fonts, Abstände, Inline-Styles) – ist bewusst so
- Der Mesh-Hintergrund (`MeshBg`, `NetworkLines`) – rein dekorativ, stabil lassen
- Die Passwortlogik im Route Handler `app/api/trainer/route.ts` (serverseitiger Check)

## Lokale Entwicklung & Deployment

```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # Production-Build prüfen
```

Ein autorisierter Push löst das automatische Vercel-Deployment aus. Env-Variablen müssen in den Vercel-Project-Settings gesetzt sein.

## GAS-Entwicklung mit clasp

Der Google-Apps-Script-Code liegt versioniert unter `gas/Code.js` und wird mit [clasp](https://github.com/google/clasp) (devDependency) synchronisiert. `.clasp.json` enthält die Script-ID des bestehenden GAS-Projekts.

**Workflow für GAS-Änderungen:**

```bash
npm run gas:pull     # Cloud-Stand nach gas/ holen (vor dem Editieren, falls jemand im Web-Editor geändert hat)
# … gas/Code.js lokal bearbeiten …
npm run gas:push     # Code zu Google hochladen (überschreibt den Cloud-Stand!)
npm run gas:deploy   # bestehendes Web-App-Deployment auf die neue Version heben
```

**Wichtig:**

- `gas:deploy` nutzt fest `clasp deploy -i <Deployment-ID>` und aktualisiert damit das **bestehende** Deployment – die `/exec`-URL (= `GOOGLE_APPS_SCRIPT_URL`) bleibt stabil. **Niemals** `clasp deploy` ohne `-i` bzw. `clasp create-deployment` nutzen, das erzeugt eine neue URL
- `clasp push` allein reicht **nicht** – die Web-App serviert eine feste Version, erst `gas:deploy` macht Änderungen live
- Auth: einmalig `npx clasp login` (Browser-OAuth mit dem berechtigten Script-Eigentümerkonto); Credentials liegen in `~/.clasprc.json`, nie im Repo
- `gas/Code.js` schreibt header-basiert in den Tab „Feedback": Werte werden über die Spaltennamen der Kopfzeile zugeordnet, fehlende Spalten automatisch rechts ergänzt. Die `FEEDBACK_HEADERS`-Liste muss zum Spalten-Mapping in `lib/appsScript.ts` passen
- GAS-Antworten dürfen im Erfolgsfall **nie** `error`/`exception`/HTML enthalten – `submitFeedback()` wertet das als Fehlschlag

## Verknüpfung mit dem Agile Heroes OS

Die Feedback App ist im internen Tool-Katalog des Agile Heroes OS gelistet:

- **OS-Repo:** separater berechtigter Checkout des internen OS.
- **Katalogeintrag:** `src/data/tools.ts` (Tool mit slug `feedback-app`)

**Wann den OS-Katalog nachziehen?**
Nicht bei jedem Commit – nur wenn Änderungen die sichtbaren Features der App betreffen:

- Neue Ausbildung oder neues Modul hinzugefügt
- Neues Feature (neuer Exporttyp, neuer Filter, neue Funktion im Wizard)
- Version oder relevante Beschreibung hat sich geändert

**Was dann zu tun ist:**

1. Den berechtigten lokalen OS-Checkout aktualisieren
2. Neuen Branch erstellen
3. Im Katalogeintrag der Feedback App `version`, `updatedAt`, `description`, `inputs`, `outputs` anpassen
4. Branch pushen, PR gegen `master` öffnen

Der Katalog-Workflow gilt bei beauftragten fachlichen Featureänderungen. Reine Bug-Fixes, Styling-Tweaks, interne Refactors oder Anweisungspflege erfordern **kein** OS-Update.

## Abschluss

- Ergebnis, ausgeführte Prüfungen und offene Punkte knapp berichten. Im Chat das tatsächliche Team einschließlich Orchestrator als Tabelle mit Rolle, Anbieter, genauer Modellkennung, Denkaufwand und Aufgabe zeigen. Auswahl kurz begründen, angeforderte und durch Laufdaten bestätigte Werte unterscheiden, Abweichungen und Lücken kennzeichnen.
- Nur für Weiterentwicklung, Fehlersuche, Prüfung oder sicheren Betrieb relevante Ergebnisse, Entscheidungen, Blocker und nächste Schritte in der zuständigen Dokumentation aktualisieren. Je Information eine Quelle, kurze Einstiege und Details bei Bedarf verlinken. Keine parallelen Aufgabenlisten, Sitzungsberichte, Code-Nacherzählungen oder vorsorglichen Dateien.
- Überholtes und Dopplungen nach Übernahme einzigartiger Inhalte bereinigen. Originale und nötige Nachweise erhalten. Betroffene Links und Imports prüfen. Bei Regeländerungen zusätzlich frische Projekteinstiege in Codex, Claude Code und Antigravity testen. Dateiprüfung, tatsächliches Laden und unabhängige Abnahme getrennt ausweisen.
