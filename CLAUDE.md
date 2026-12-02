# Sun-Seeker repo

Son's serialized FFXIV story *Sun-Seeker* and its e-reader, published with GitHub Pages from `main` (root).

- `index.html` is the e-reader (ported from the claude.ai artifact). It reads `meta.json`, loads every file in `meta.json` → `files` in order, joins them with a blank line, and parses headings (`### **Part …**`, `#### **Chapter …**`, `#### **Epilogue …**`, `## **Book …**`). Don't change it unless Son asks.
- `story/` holds the story, one file per part or half: `part-NN-1.md` (first half), `part-NN-2.md` (second half), `part-NN.md` for a part with no halves. Two-digit part numbers.
- `companion.html` is the Companion page (portraits of S’anh and the five partners and maps of Sunwell and the Sagolii), linked from a card on the reader's library page. Its images live in `art/characters/` and `art/maps/`.
- `notes/` holds the story bible (`story-bible.md`) and the Roadmap (`roadmap.md`). After each new part, update both here and copy them to the project.
- The Claude project "Sun-Seeker" also keeps a copy of every part, the Story Bible and the Roadmap. Style and content rules live in the project instructions and the bible.

## Adding a new part
1. Save the new file(s) in `story/` with the names above.
2. Append them to `meta.json` → `files` (order is story order), set `updated` to the current UTC time and `through` to the newest part's title.
3. Commit and push to `main`. The site updates about a minute later.
4. Save the same text to the Claude project with `project_write` and `local_path`.

## Rewriting a part
Edit its file in `story/` in place and bump `updated` in `meta.json`. Keep the heading format.
