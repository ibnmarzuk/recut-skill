# Sound Library for Recut

These sound effects come from your personal Drive libraries and are meant to be used with Recut’s `sfx.py`, `library.py`, and cue-sheet system.

## Categories available

- Whooshes
- Risers
- Pop
- Clicks
- Camera Shutters
- UI Sound Effects
- Foley
- Bass Hits
- Alerts & Dings
- Crowd Reactions
- Data Collect
- Gear
- Money
- Horror
- Cartoon

## Full libraries

The complete collections live in these two Drive folders (already shared):

1. https://drive.google.com/drive/folders/1SAk6MIfbaVNcpPjBgecbfvsW1mPBqFhM
2. https://drive.google.com/drive/folders/11f5ih2YdrKcxYcawC9mRx7CK99Yb_dl_

## How to use with the skill

1. Download the categories you need into a local `sounds/` folder (or keep the Drive folders mounted).
2. Point Recut’s library at them:
   ```bash
   python3 scripts/library.py pack /path/to/sounds --licence own
   ```
3. Reference them in `cues.csv` or let the skill pick by type (whoosh, hit, riser, click, etc.).

## Sample files already downloaded for testing

- `sounds/whooshes/cinematic-fast-whoosh.wav`
- `sounds/pop/slow-smooth-pop.wav`
- `sounds/risers/premium-riser.wav`

These three are small enough to keep in the repo. The rest stay on Drive so the repository stays light while still giving the skill a working sound kit anytime you point it at the folders.

Licence note: treat these as your own / licensed assets. Only sounds you own or have rights to should go into final renders.
