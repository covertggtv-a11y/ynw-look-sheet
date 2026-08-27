# LOOK STATUS — YNW Home and Snapshot

Built 27 August 2026. Mockup only. **No repo code changed, nothing pushed, PR #18 / #19 untouched.**
Every dollar in every frame is EXAMPLE. No live balance appears anywhere.

## Click this first

**`/workspace/ynw-launch/sheet.html`** — the look sheet. Open it in a browser.
It carries Product · area, What, Why, Before, After · default, After · open, Why this way,
One thing to settle, and a What-to-click index. Every embedded shot links to its live HTML frame.

Then, in this order:

1. **`frames/home-desktop.html`** — Home at a real desktop size, 1440 × 900. This is the one that
   answers the Grok #19 look-no: icon-and-word sidebar, white cards on `#f6f7f9`, a genuine Mercury
   card grid. Not a stretched phone column.
2. **`frames/snapshot-empty-desktop.html`** — Chase empty. One line, one Attach pill, no dashed drop.
3. **`frames/snapshot-loaded-desktop.html`** — Chase in. Total completes, then Save.

## Output paths

### The sheet
| Path | What |
|---|---|
| `sheet.html` | The look sheet (upgraded — the old phone-only version is gone) |

### After frames — HTML, all live and clickable
| Path | Size |
|---|---|
| `frames/home-phone.html` | 390 × 844, bottom tab bar |
| `frames/home-ipad.html` | 1194 × 834, sidebar + card grid |
| `frames/home-desktop.html` | 1440 × 900, sidebar + card grid |
| `frames/snapshot-empty-phone.html` | 390 × 844 |
| `frames/snapshot-empty-ipad.html` | 1194 × 834 |
| `frames/snapshot-empty-desktop.html` | 1440 × 900 |
| `frames/snapshot-loaded-phone.html` | 390 × 844 |
| `frames/snapshot-loaded-ipad.html` | 1194 × 834 |
| `frames/snapshot-loaded-desktop.html` | 1440 × 900 |

### Renders — PNG at 2×, embedded in the sheet
`shots/home-phone.png` · `shots/home-ipad.png` · `shots/home-desktop.png`
`shots/snapshot-empty-phone.png` · `shots/snapshot-empty-ipad.png` · `shots/snapshot-empty-desktop.png`
`shots/snapshot-loaded-phone.png` · `shots/snapshot-loaded-ipad.png` · `shots/snapshot-loaded-desktop.png`

### Before
`before-home-phone.png` — live-ish cream Home, embedded in the sheet's Before section.

### Build
| Path | What |
|---|---|
| `build.py` | Generates all nine frames from one set of tokens and one set of copy |
| `shoot.sh` | Renders every frame to `shots/*.png` via headless Chrome at 2× |

Regenerate with `python3 build.py && ./shoot.sh`.
(`shoot.sh` passes `--disable-dev-shm-usage`; `/dev/shm` is 64 MB on this box and Chrome crashes
on the large shots without it.)

## What changed since the last pass

- **Desktop and iPad now exist.** Previously phone-only, which was the main gap.
  Both are real Mercury card grids with an icon-and-word sidebar, not a phone column widened.
- **Snapshot reports dollars, not counts.** The old frames said `502` / `406` / `180` — mystery
  counts. Now: Amex EXAMPLE $63,420, Apple Card EXAMPLE $9,840, Chase EXAMPLE $28,160, total
  EXAMPLE $101,420, with the caption "dollars spent across the years on file — not a row count."
- **Typed vs. read is explicit.** Ending balance is a typed field marked "you type this."
  Year spend is marked "from the CSV." That split is now visible on every account card.
- **Home gained density without gaining jargon.** The hit card carries twelve months of product
  revenue against the $7,500 target line; a "Plan to $7,500" card names four product lines that add
  to exactly the number above them. Still one target, still a quiet list of moves.
- **`DESIGN_IDENTITY.md` updated.** The Snapshot section said "Count, not a dashed drop." It now
  says year spend is read from the CSV in **dollars** — never a row count like 81 — and records that
  ending balance stays a typed field, plus the loaded state's Save.
- **Superseded files moved, not deleted.** The prior phone-only pass is in `superseded/`
  (`home-after.html`, `snapshot-empty.html`, `snapshot-loaded.html`, and the three `after-*.png`).
  Nothing in there is referenced by the sheet — it holds the wrong counts.

## The one thing to settle

**Where the attach act lives.** `Finish the picture` is Home's primary only while Chase, her pay
stub and her Apple year are out. When all three land, Home has no primary at all.

- **A (as built):** Home carries the pill while the picture is incomplete, then loses it. Attach and
  Save belong to Snapshot.
- **B:** attaching is only ever a Snapshot job. Home never carries a pill; "Still out" is plain
  navigating rows.

Both are drawn in the sheet's *One thing to settle* card.

## Not done, on purpose

- No GitHub push, no branch, no PR touched, no merge, no deploy.
- No YNW repo code written — these are standalone mockup frames in `/workspace/ynw-launch` only.
- Spend and Ask are drawn in the nav but not designed; the brief covered Home and Snapshot.
