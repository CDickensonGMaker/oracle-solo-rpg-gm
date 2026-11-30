# Oracle: Solo RPG and Wargame Game Master

A desktop assistant for playing tabletop games alone. It acts as the game master for solo roleplaying and as the opponent for solo miniature wargames. Written in Python with a DearPyGui interface. It runs offline and does not use a language model: the "GM" is rules, weighted tables and pattern matching over what you type.

![Oracle solo RPG session](docs/images/oracle_session.png)

## Three modes

- **Solo RPG.** A yes/no oracle weighted by odds and a chaos factor, dice, random events, and tracking for scenes, threads and NPCs. Type a question ending in "?" and the oracle answers it; other input goes to the narrative responder.
- **Wargame.** An AI opponent for tabletop battles: army rosters, turn and phase tracking, threat assessment, commander personalities and battle narration. Separate rules engines handle each supported system.
- **Domain campaign.** Kingdom-level play with regency, bloodlines, holdings and domain turns.

## How it is built

- **Models hold the logic, views hold the pixels, TOML holds the rules.** Game models make no DearPyGui calls; panels contain no game rules; numbers and tables live in TOML files.
- **Data driven.** About 260 TOML files cover genre tables (fantasy, sci-fi military, cyberpunk, WWI, WWII, Vietnam, weird war and more) and wargame data.
- **GM brain** (`oracle/gm/`): intent classification, context, NPC memory, pacing and a personality layer that decide how to answer each line of input.
- **Wargame AI** (`oracle/wargame/ai/`): tactical threat scoring, an opponent that plays through the rules engine, and a narrator that turns dice results into battle text.
- About 42,700 lines of Python in 82 files.

## Tech

Python 3.10+, DearPyGui, tomllib (tomli on 3.10), rich and prompt_toolkit for the command-line version, pytest. spaCy is optional for better input parsing.

## How to run

```
pip install -e .[gui]
python -m oracle.gui.mode_picker
```

On Windows, `Oracle.bat` opens the same mode picker. Tests: `pytest tests/` (69 test functions across the GM and the wargame engines).

## Rules content

Licensed army lists and setting data (Games Workshop, Birthright, Trench Crusade) are not included in this repository. You can supply them locally as TOML files under `oracle/data/`, filled in from books you own; the app runs without them. The rules engines include simplified mechanics charts used for play. The One Page Rules Age of Fantasy and Grimdark Future packs are included under their free licence.

## Status

Personal tool, in use and still changing. The solo RPG and wargame modes work; parts of the domain campaign are rough. Built with an AI-assisted workflow (Claude Code with a small team of agent roles: architect, rules designer, engineer, reviewer, tester), which is described in `CLAUDE.md`.

## License

All rights reserved. The code is shared so people can read it.
