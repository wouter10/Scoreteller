# Scoreteller — Projectcontext (CLAUDE.md)

## 1. Overzicht

Scoreteller is een scorekeeping-app voor kaartspellen (o.a. Toepen), gebouwd rond een gedeelde huishoud-scenario: de app wordt **live tijdens het spelen** gebruikt om na elke ronde snel punten bij te houden. UI-teksten zijn in het **Nederlands**.

## 2. Tech stack

- **Geen framework, geen build-stap, geen `package.json`/npm-dependencies.** Platte ES modules, direct geladen door `index.html` via `<script type="module" src="js/app.js">`.
- **Styling**: één handgeschreven globale `style.css` met CSS custom properties in `:root` (`--bg`, `--accent`, `--radius`, `--tap-min: 52px`, …). Geen CSS-modules, geen preprocessor.
- **PWA**: `manifest.json` + `sw.js` (cache-then-network service worker) voor installeerbaarheid/offline gebruik.
- **Hosting**: statische SPA op Vercel via `vercel.json` (rewrite-all naar `index.html`).
- **Geen testsuite, geen CI/CD, geen linter-config.** Neem dit niet aan als het er niet is.

## 3. Bestandsstructuur

- `index.html` — shell, loading-spinner, viewport/PWA meta tags.
- `js/app.js` — router/state-controller: navigatie, sessie-mutatielogica (`submitRound`, `undoLastRound`, `startSession`, `endSession`, `addPlayer`/`editPlayer`/`deletePlayer`, `addGame`/`editGame`/`deleteGame`, …). Enige bron van de actieve-sessie-state in het geheugen, gespiegeld naar localStorage via `data.js`.
- `js/screens/*.js` — één bestand per scherm (`home.js`, `players.js`, `newSession.js`, `scoreboard.js`, `end.js`, `stats.js`, `games.js`). Elk exporteert een `registerXScreen(registerScreen)` die een render-functie registreert bij `ui.js`.
- `js/ui.js` — DOM-renderhelpers (`registerScreen`/`renderScreen`, `el()` DOM-builder, `createButton()`, `showToast`, `showDelta`, `showPeltAnimation`). Raakt **nooit** localStorage direct aan.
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

## 6. Mobiele/iOS-lessen

- **Geen `<input>`-velden voor scoring** — bewust vermeden om iOS Safari's auto-zoom-bij-focus te voorkomen. Komt er ooit een tekst-/getalinvoer bij: zet minimaal `font-size: 16px`.
- **`touch-action: manipulation` staat globaal op `button`** (`style.css`) om Safari's dubbeltik-zoom-gebaar te voorkomen bij snel herhaald tikken (bv. de +/− pil-knoppen op het scorebord). Zet **geen** `maximum-scale`/`user-scalable=no` in de viewport-meta — dat breekt pinch-zoom-toegankelijkheid en lost dit specifieke probleem niet op.
- Het **scorebord-scherm** (`js/screens/scoreboard.js`) wordt live, elke ronde opnieuw, gebruikt — houd het compact zonder de primaire actieknoppen ("Bevestigen"/"Wis invoer", `--tap-min: 52px`) of scoreleesbaarheid te verkleinen. De twee-zones-indeling (spelerkaarten-grid + aparte pil-invoerlijst) is een bewuste keuze, geen ontwerp om zomaar samen te voegen.
- Bekende inconsistentie: `.pill-btn` (+/− knoppen op het scorebord) is 32px hoog, onder `--tap-min: 52px` en onder Apple's HIG-richtlijn van ~44pt. Bewust niet aangepast om de layout niet weer te vergroten — pak dit op als losse taak als het ooit relevant wordt.

## 7. Bekende kleine kwestie

`sw.js`'s precache-lijst mist `js/screens/games.js` (alle andere schermen staan er wel in) — dit scherm wordt pas gecached na het eerste online bezoek eraan, dus offline-first bij een koude eerste load werkt daar nog niet.

## 8. Onderhoud van dit bestand

- **Werk dit CLAUDE.md-bestand bij na elke inhoudelijke wijziging** aan de codebase (nieuwe/verwijderde bestanden, nieuwe conventies, gewijzigde architectuur, opgeloste of nieuwe bekende kwesties), zodat het altijd de actuele staat van het project weerspiegelt.
- PR's aanmaken, mergen en publiceren naar Vercel mag automatisch, zonder eerst expliciet te bevestigen.
