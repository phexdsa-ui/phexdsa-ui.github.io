# phexdsa-ui.github.io

Overview of Phex's public projects. The list is read live from the GitHub API, so new public repos show up on their own.

The page has five sections, each with a tab in the game's style: Projects, Games, Resources, News, Watch. Resources, news, the tab icons and the games that have no app of their own (Mini games, Relic dealer, Gate Racer, Brawl) are read live from Pointella's own site (`home.js`, `games/lms/icons.js`): a game or a news line added there shows here too. The games with an app are in `APPS` in `index.html`, and `home.js` never adds a second card for them. If Pointella's site can't be read, Games keeps those cards and the other two sections stay away.

Nothing may lie over anything else (Phex: "overlaps like those are a nogo"): the test measures every tab, button and card at six widths.

Every card has its own address (`#pointella`, `#last-man-standing`, `#pointella-dice`, `#pointella-tower`, `#relic-dealer`, `#gate-racer`, `#brawl`, `#characters-in-dots`); its Link button, in the row under the text, copies it. Looks follow Pointella's brand (its `docs/brand.md`): night ground, the face's blue as the only glow, Fredoka and Bungee (OFL, in `fonts/`), one filled pill per card. Tests: open `tests/test-site.html` (it answers the GitHub API itself).

Concept and design by Phex, built with AI assistance.

Code: MIT (see [LICENSE](LICENSE)). The "Pointella" name (formerly "Dot Face") and all art in `img/` and the pictures the page shows: all rights reserved by Phex (see [NOTICE.md](NOTICE.md)).
