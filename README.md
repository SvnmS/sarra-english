# Sarra's English flashcards

Static site. The flashcard player in `cards/` is a built copy of the player from the study-notes repo.

- Current deck: "3000 Mots les plus courants Français-> Anglais" (AnkiWeb shared deck 899883645, word list from EF top-3000).
- Also: "Spoonfed Chinese" (AnkiWeb shared deck 1271086873, Mandarin sentences with pinyin, English and audio).
- Also: "4000 Essential English Words" (AnkiWeb shared deck 1898344648), split in 3 parts (each under 90 MB) with a French translation field added on the back of every card.
- Add a deck: put the `.apkg` file in `cards/decks/` and add an entry to `cards/decks/decks.json`
  (`id`, `title`, `file`, and `version` = SHA-256 of the file, so browsers reload it when it changes).
- Run locally: `python -m http.server 5120 --bind 127.0.0.1`, then open http://127.0.0.1:5120/
