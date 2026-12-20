# Sarra's English flashcards

Static site. The flashcard player in `cards/` is a built copy of the player from the study-notes repo.

- Add a deck: put the `.apkg` file in `cards/decks/` and add an entry to `cards/decks/decks.json`
  (`id`, `title`, `file`, and `version` = SHA-256 of the file, so browsers reload it when it changes).
- Run locally: `python -m http.server 5120 --bind 127.0.0.1`, then open http://127.0.0.1:5120/
