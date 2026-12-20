# SkyThread: language files

Languages for the mobile game **SkyThread** (Google Play: `com.skythread.game`).

English is built into the game. Every other language is one small JSON file in `v1/`, downloaded only when a player
chooses that language (or has a phone in that language), then kept on the phone. Once per start the game looks for a
file with a higher `version`.

- `texts`: each English text and its translation. `{0}`, `{1}`... are filled in by the game.
- `names`: countries and languages, from the Unicode CLDR project (Unicode License v3).
- `facts` (if present): the curiosity about each city.

These files are made from the game project. Suggestions for better translations are welcome as an issue.
