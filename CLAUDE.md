# Scoreteller — Projectcontext (CLAUDE.md)

## 1. Overzicht

Scoreteller is een scorekeeping-app voor kaartspellen (o.a. Toepen), gebouwd rond een gedeelde huishoud-scenario: de app wordt **live tijdens het spelen** gebruikt om na elke ronde snel punten bij te houden. UI-teksten zijn in het **Nederlands**.

## 2. Tech stack

- **Geen framework, geen build-stap, geen `package.json`/npm-dependencies.** Platte ES modules, direct geladen door `index.html` via `<script type="module" src="js/app.js">`.
- **Styling**: één handgeschreven globale `style.css` met CSS custom properties in `:root` (`--bg`, `--accent`, `--radius`, `--tap-min: 52px`, …). Geen CSS-modules, geen preprocessor.
- **PWA**: `manifest.json` + `sw.js` (network-first met cache-fallback service worker) voor installeerbaarheid/offline gebruik.
- **Hosting**: statische SPA op Vercel via `vercel.json` (rewrite-all naar `index.html`).
- **Geen testsuite, geen CI/CD, geen linter-config.** Neem dit niet aan als het er niet is.

## 3. Bestandsstructuur

- `index.html` — shell, loading-spinner, viewport/PWA meta tags.
- `js/app.js` — router/state-controller: navigatie, sessie-mutatielogica (`submitRound`, `undoLastRound`, `startSession`, `endSession`, `addPlayer`/`editPlayer`/`deletePlayer`, `addGame`/`editGame`/`deleteGame`, …). Enige bron van de actieve-sessie-state in het geheugen, gespiegeld naar localStorage via `data.js`.
- `js/screens/*.js` — één bestand per scherm (`home.js`, `players.js`, `newSession.js`, `scoreboard.js`, `end.js`, `stats.js`, `games.js`). Elk exporteert een `registerXScreen(registerScreen)` die een render-functie registreert bij `ui.js`.
- `js/ui.js` — DOM-renderhelpers (`registerScreen`/`renderScreen`, `el()` DOM-builder, `createButton()`, `showToast`, `showDelta`, `showPeltAnimation`, `openSheet` — herbruikbaar uitschuifpaneel/bottom-sheet-component). Raakt **nooit** localStorage direct aan.
- `js/data.js` — enige module die localStorage aanraakt. Vier keys: `scoreteller_players`, `scoreteller_games`, `scoreteller_sessions`, `scoreteller_active_session` (JSON serialize/parse). Bevat ook `PLAYER_COLORS` en `generateId()`.
- `js/gameLogic.js` — pure functies zonder DOM/localStorage: `isValidPoints`, `applyRoundEntry`, `checkGameOver`, `buildSessionResult`.
- `style.css` — globale stylesheet voor alle schermen.
- `manifest.json`, `sw.js` — PWA install + offline caching.
- `vercel.json` — deploy-config.

## 4. State/persistence

Alles leeft in `localStorage` (geen backend, geen auth, geen sync tussen apparaten). Screens gaan altijd via `data.js` — nooit direct `localStorage.getItem/setItem` in een scherm.

## 5. Conventies

- Nieuwe UI-teksten zijn Nederlands, in dezelfde toon als bestaande strings (bv. "Bevestigen ✓", "Wis invoer", "Sessie verlaten zonder op te slaan?").
- Schermen bouwen met `el(tag, attrs, ...children)`; alleen kleine statische/decoratieve blokken of lijst-cellen gebruiken `innerHTML` (met `escapeHtml()` waar gebruikersinvoer getoond wordt).
- **Elke tikbare control is een echt `<button>`-element** (nooit een klikbare `<div>`/`<a>`) — hier steunt de globale `button { touch-action: manipulation; }`-regel in `style.css` op. Gebruik dus `el('button', ...)` of `createButton()` voor nieuwe interactieve controls.
- CSS: hergebruik bestaande custom properties (`--tap-min`, `--radius`, `--radius-sm`, `--transition`, kleurtokens) in plaats van nieuwe waarden te verzinnen. Klassenamen volgen een losse BEM-achtige stijl (`.block`, `.block--modifier`, `.block-element`).
- **Uitschuifpaneel/modal**: gebruik `openSheet(title, contentEl)` uit `js/ui.js` voor nieuwe drawers/modals (bv. het rondegeschiedenis-paneel op het scorebord) in plaats van een nieuwe one-off overlay te bouwen. Patroon: van onderaf ingeschoven paneel over een backdrop, sluiten via tik op backdrop of de ✕-knop, CSS-klasse-toggle (`sheet-out`) + `animationend`-listener om na de sluit-animatie te verwijderen (zelfde conventie als `showPeltAnimation`/`.pelt-overlay`).

## 6. Mobiele/iOS-lessen

- **Geen `<input>`-velden voor scoring** — bewust vermeden om iOS Safari's auto-zoom-bij-focus te voorkomen. Komt er ooit een tekst-/getalinvoer bij: zet minimaal `font-size: 16px`.
- **`touch-action: manipulation` staat globaal op `button`** (`style.css`) om Safari's dubbeltik-zoom-gebaar te voorkomen bij snel herhaald tikken (bv. de +/− pil-knoppen op het scorebord). Zet **geen** `maximum-scale`/`user-scalable=no` in de viewport-meta — dat breekt pinch-zoom-toegankelijkheid en lost dit specifieke probleem niet op.
- Het **scorebord-scherm** (`js/screens/scoreboard.js`) wordt live, elke ronde opnieuw, gebruikt — houd het compact zonder de primaire actieknoppen ("Bevestigen"/"Wis invoer", `--tap-min: 52px`) of scoreleesbaarheid te verkleinen. Layout is een enkele `.player-row-list`: één rij per speler met naam, huidige score (de **enige** plek waar die score getoond wordt) en inline +/- invoer in dezelfde rij — géén aparte "kaartjes"-grid en pil-invoerlijst meer (dat duplicate eerder naam/score per speler over twee zones). Rondegeschiedenis zit niet meer inline op de pagina maar in een `openSheet()`-uitschuifpaneel, geopend via de 🕐-knop in de header — zo blijft het scorescherm zelf altijd even compact, ongeacht het aantal gespeelde rondes.
- De +/- knoppen op het scorebord (`.player-row-btn`) zijn 42px hoog — bewust net onder `--tap-min: 52px` gehouden om naam, score en invoer in één rij te laten passen op smalle telefoons (~360px), maar wel dichter bij Apple's HIG-richtlijn van ~44pt dan de eerdere 32px `.pill-btn`.

## 7. Service worker / cache-strategie

- `sw.js` gebruikt **network-first met cache-fallback**: elke `fetch` probeert eerst het netwerk en valt alleen terug op de cache als dat faalt (offline). Dit was eerder **cache-first** (`caches.match` vóór `fetch`), wat ertoe leidde dat gebruikers die de app al eens bezocht/geïnstalleerd hadden **voor altijd een oude versie bleven zien** — de browser detecteert een nieuwe service worker alleen als de bytes van `sw.js` zelf veranderen, dus zonder bump aan `CACHE` bleven updates onzichtbaar totdat iemand handmatig site-data wiste. Cache-first hier dus bewust vermijden.
- `CACHE`-constante in `sw.js` is een versienaam (`scoreteller-v2`, …). **Bump deze bij elke deploy die gebruikersgedrag/UI raakt** (niet per se bij documentatie-only wijzigingen) zodat de browser de nieuwe service worker herkent en de oude cache opruimt (gebeurt al automatisch in de `activate`-handler).
- Precache-lijst (`ASSETS`) moet **elk scherm in `js/screens/*.js`** bevatten — eerder ontbrak `games.js` hierin (opgelost), waardoor dat scherm pas na een eerste online bezoek offline beschikbaar was. Voeg nieuwe schermbestanden hier altijd toe.

## 8. Werkwijze bij wijzigingen

- **Houd wijzigingen zo simpel mogelijk** — geen extra tooling, dependencies, test-frameworks (zoals Playwright) of infrastructuur toevoegen tenzij expliciet gevraagd. Dit sluit aan bij §2: geen build-stap, geen npm-dependencies, geen testsuite — voeg die niet stiekem toch toe via een "kleine" fix.
- Voor een kleine fix of feature: wijzig de relevante bestanden direct, doe een korte snelle check dat het werkt (lokaal draaien, code lezen, of een simpele test — geen zware test-setup), en commit + push daarna naar GitHub.
- Als Vercel automatisch deployt via de GitHub-koppeling is verder niets nodig — anders trigger de deploy.
- Standaard git/npm/vercel-acties binnen dit project mogen zonder steeds opnieuw te bevestigen. Vraag alleen om input bij een echte keuze tussen implementaties, of als iets buiten de scope van de gevraagde taak valt.

## 9. Onderhoud van dit bestand

- **Werk dit CLAUDE.md-bestand bij na elke inhoudelijke wijziging** aan de codebase (nieuwe/verwijderde bestanden, nieuwe conventies, gewijzigde architectuur, opgeloste of nieuwe bekende kwesties), zodat het altijd de actuele staat van het project weerspiegelt.
- PR's aanmaken, mergen en publiceren naar Vercel mag automatisch, zonder eerst expliciet te bevestigen.
