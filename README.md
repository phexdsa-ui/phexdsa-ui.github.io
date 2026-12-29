# phexdsa-ui.github.io

Last Man Standing, its tools and apps, and Phex's other public projects. New public repos show up on their own (read live from the GitHub API).

The page starts with Last Man Standing (Phex, 2026-12-28: "a clear start with LMS as first. All serious tools and APKs named, linked and download ready in the initial post. Other projects can follow in sections"): the game with its app, Pointella Assets right under it ("its seriously important for testers"), its own mini games Brawl, Relic Dealer and Gate Racer ("LMS internal Mini Games so they need to be above tools in cards"), then the tools it is made with. After it come More (one section for the floating face, the dice, new games and other repos: "More Games and Other Games are a bit redundant"), Resources, News and Watch, each with a tab in the game's style.

- **Sections are folded** (Phex, 2026-12-29: "all the sections should be collapsed showing the mini format and open able in the card format. except of LMS (first entry) and News / Watch should be showing the large first entry"). An entry is a row with its icon, name and download (or its way in). *A tap on a row opens its card under it, Show cards in the heading opens the whole section: choices made while building.* A direct link to a card opens it. Closed cards load no clips.
- **The first block's lists** are in `index.html`: `LMS`, `ASSETS`, `MINIS`, `TOOLS`. *Which nine pages count as serious tools is a choice made while building.*
- **No button leads nowhere.** An app's button shows only when GitHub has its file in its release. A tool without one says "App coming" and gets its button by itself once the release is out. When GitHub doesn't answer, the apps known to be out keep their buttons; a tool whose app is not out yet needs `soon: true` in its `app`.
- **App icons** (Phex, 2026-12-28: "show the APKs on the github page also with their icons"): every app shows its own launcher icon, on Last Man Standing, the tools, the other apps and the game cards. They are `img/apps/<apk's name>.webp`, 144 px, copied from `mipmap-xxxhdpi/ic_launcher.png` of the app in pointella (`android/`) or pointella-floater. A new app needs its icon there; until then its picture shows.
- **Read live from Pointella's own site** (`home.js`, `games/lms/icons.js`): resources, news, the tab icons, and the games without a card in `APPS`, with their apps. A game or a news line added there shows here too. If it can't be read, the first block and the cards from `APPS` stay, and Resources and News stay away.
- **The floating face** lives in [pointella-floater](https://github.com/phexdsa-ui/pointella-floater) (`FACE`); its card has the face's mini games, so their hub has no entry of its own.

Nothing may lie over anything else (Phex: "overlaps like those are a nogo"): the test measures every tab, button and card at six widths.

Every card has its own address (`#last-man-standing`, `#battle-simulator`, `#ship-designer` and the other tools, `#pointella`, `#pointella-dice`, `#pointella-tower`, `#relic-dealer`, `#gate-racer`, `#brawl`, `#characters-in-dots`); its Link button, in the row under the text, copies it. Looks follow Pointella's brand (its `docs/brand.md`): night ground, the face's blue as the only glow, Fredoka and Bungee (OFL, in `fonts/`), one filled pill per card (a tool's Open is a quiet one, so the game's Play stands out). Tests: open `tests/test-site.html` (it answers the GitHub API itself).

Only "Phex" may appear as a name here. In every new clone run `node tools/names.mjs setup` once: it checks each commit, and GitHub checks every pull request ([how](https://github.com/phexdsa-ui/pointella/blob/main/docs/names.md)).

Concept and design by Phex, built with AI assistance.

Code: MIT (see [LICENSE](LICENSE)). The "Pointella" name (formerly "Dot Face") and all art in `img/` and the pictures the page shows: all rights reserved by Phex (see [NOTICE.md](NOTICE.md)).
