# Third-party data

`lib/reading/character-fold.json` uses the character mapping from OpenCC TSCharacters.txt, distributed with opencc-python-reimplemented 0.1.7, plus a small explicit variant overlay (鬪/鬥 → 斗, 牠 → 它, 妳 → 你). Only the search index is normalized; source text and citation offsets remain unchanged. This is character-level normalization, not full contextual phrase conversion.

OpenCC: https://github.com/BYVoid/OpenCC
Copyright 2010-2020,2024 BYVoid. Licensed under Apache License, Version 2.0.
License: https://www.apache.org/licenses/LICENSE-2.0
