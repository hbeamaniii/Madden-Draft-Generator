# Madden 27 gameplay trait research

Last updated: 2026-11-28. Research handoff for The Franchise Room. Offline test franchise only; do not inspect hidden live-league prospect information. This is documentation, not an implemented parser.

## Scope and evidence

Distinguish development traits (Normal/Star/Superstar/X-Factor), Persona DNA/mindset, modern gameplay tendencies (editable via franchise player Traits tab), and legacy scouting behavioral categories. Their relationship is unresolved. An empty active gameplay trait list does not prove legacy values are absent. The standalone roster manager did not permit gameplay trait edits.

Jamal Burse (WR, 74 OVR, Normal development) and Cory Hail (HB, 74 OVR, Hidden development) both had zero visible active traits immediately after drafting in the test franchise. Burse also had no visible traits in a previous post-draft run. Both are fictional test prospects. Hail's actual hidden development is deliberately not disclosed.

## Verified binary experiment

The first nine named career saves below were directly reopened and decompressed during the documentation pass. Build Madden-27-RL5-9280390, FBCHUNKS container, file size 5,662,392 bytes. A zlib stream starts at file offset 0x52 (82) in these fixtures and decompresses to an FrTk payload. Absolute offsets below refer to the decompressed bytes, not the file on disk. BASEPOSTDRAFT decompresses to 20,636,000 bytes; all eight modified saves to 20,695,961 bytes. Do not assume this stream offset or record layout is universal.

| Save (CAREER- prefix) | Burse active traits | Hail active traits | Changed bytes vs previous save of equal payload length | SHA-256 file prefix |
|---|---|---|---:|---|
| BASEPOSTDRAFT | None | None | n/a | 59e0856815f32e28 |
| BURSETRAIT01 | Highlight Reel | None | n/a (different length) | 4e9d233234a37864 |
| BURSETRAIT02 | Disciplined | None | 2 | 5a7c0df9d887b347 |
| BURSETRAIT03 | Highlight Reel, Disciplined | None | 7 | 1432601b3c518104 |
| BURSETRAIT04 | Highlight Reel, Undisciplined | None | 2 | 2a9a3539fdd0f767 |
| HAILTRAIT01 | Unchanged | Disciplined | 1 | 2b1bee5b6fc12b4d |
| HAILTRAIT02 | Unchanged | Disciplined, Highlight Reel | 1 | 31a3328afcb95855 |
| HAILTRAIT03 | Unchanged | Above + Strong Arm | 1 | fa2b735b3147f9da |
| HAILTRAIT04 | Unchanged | Above + Run Over | 1 | b11024145a4cdbb6 |

Trait changes for TRAIT03/04 and Hail saves follow the experiment instructions; the screenshot evidence directly shows Burse's first three modified configurations. The six extra changed bytes in BURSETRAIT02 -> BURSETRAIT03 are at 0x4920f0, 0x4920f1, 0x493c8c, 0x493c8d, 0x86d397, 0x86dd3f; their meaning is unknown.

### Confirmed mappings

Relative base is defined as the observed Highlight Reel byte, **not** the start of a proven player record. Burse base 0x797f7e, Hail base 0x7991be; separation 0x1240 = 4672 = 16 * 292 bytes.

| Modern trait | Relative offset | Mask | Burse absolute | Hail absolute | Evidence |
|---|---:|---|---|---|---|
| Highlight Reel | +0 | 0x02 | 0x797f7e | 0x7991be | Controlled changes on both |
| Disciplined | +4 | 0x10 | 0x797f82 | 0x7991c2 | Controlled changes on both |
| Undisciplined | +7 | 0x20 | 0x797f85 | 0x7991c5 (predicted) | Controlled Burse change |
| Strong Arm | +12 | 0x01 | 0x797f8a (predicted) | 0x7991ca | Controlled Hail change |
| Run Over | +13 | 0x01 | 0x797f8b (predicted) | 0x7991cb | Controlled Hail change |

Use bitwise AND, not equality to a mask, when testing candidate flags. Do not assume that all bits in this region are gameplay traits. Strong Arm refers to stiff-arm tendency, not throwing power; Run Over refers to trucking tendency. Highlight Reel increases spectacular catch attempts, Disciplined lowers penalty tendency.

Final HAILTRAIT04 14-byte regions, directly verified:
- Burse: `02 00 00 00 00 00 00 20 00 80 00 00 00 00`
- Hail: `02 00 00 00 10 00 00 00 00 80 00 00 01 01`
- Both baseline regions: `00 00 00 00 00 00 00 00 00 80 00 00 00 00`

### Candidate mappings (not independently binary-verified in this pass)

| Trait | Candidate relative offset | Candidate mask |
|---|---:|---|

Earlier conversation proposed veteran-player record locations and a 131-byte name-record stride / 292-byte primary-record stride. The 4672-byte separation is real and consistent with the latter stride, but does not establish the actual table, record boundaries or name-to-record join. Do not treat earlier veteran offsets, byte sequences or inferred mappings as verified until reproduced using the actual file. In-game blind predictions matched the screenshots, but that alone does not establish a binary mapping.

## Cover Ball follow-up (HAILTRAIT05)

Directly reopened HAILTRAIT04 and HAILTRAIT05 and decompressed both from file offset 0x52. Both payloads are 20,695,961 bytes. Exactly one byte differs: 0x7991c2 changes from 0x10 to 0x18. Assuming the requested Cover Ball addition was the only trait edit, Cover Ball is relative offset +4, mask 0x08, sharing the Disciplined byte (mask 0x10). Combined flags are 0x18.

HAILTRAIT05 SHA-256: 2ae546dbd7e6b509bbe3157b1cd55624952b4522543c5b7fce43565678ce0e27.

Hail's 14-byte region after this edit: `02 00 00 00 18 00 00 00 00 80 00 00 01 01`.

The earlier reported Derrick Henry value 0x18 is consistent with this finding, but his actual record join still requires independent validation.

## Whirlwind follow-up (HAILTRAIT06)

Directly read both CAREER-HAILTRAIT05 and CAREER-HAILTRAIT06 from the working filesystem and decompressed their zlib streams at 0x52. Both payloads are 20,695,961 bytes. A full byte comparison found exactly one change: 0x7991c5, 0x00 -> 0x02. Assuming the requested Whirlwind edit was made, this confirms the predicted relative offset +7, mask 0x02 on Hail, sharing a byte with Undisciplined (0x20). No other payload bytes changed.

HAILTRAIT06 SHA-256: 04323489034b546ac450854f7a2020575af5910049bc8245bd0bbcd4756c4157

Hail's 14-byte region: `02 00 00 00 18 00 00 02 00 80 00 00 01 01`.

Whirlwind is now supported by a controlled binary comparison, in addition to the earlier in-game observations. Veteran player record joins remain unverified.

## Elusive Instinct follow-up (HAILTRAIT07)

Direct filesystem verification on 2026-11-28: decompressed CAREER-HAILTRAIT06 and CAREER-HAILTRAIT07 with zlib at 0x52. Both payloads are 20,695,961 bytes; exactly one byte differs: absolute 0x7991c1, 0x00 -> 0x04. Assuming the requested Elusive Instinct addition was the only trait edit, this confirms relative offset +3, mask 0x04 (bit 2), matching the prediction.

HAILTRAIT07 SHA-256: 7202f67d2a0c1630ba77356674018f9037701c5c3d6e08bc73f8b30a5a3f0951.

Hail's final 14-byte sequence: `02 00 00 04 18 00 00 02 00 80 00 00 01 01`.

All eleven post-draft fixtures were reopened and decompressed in this pass, and all equal-length sequential comparisons reproduced the previously recorded changes. The eight controlled mappings are Highlight Reel +0/02, Elusive Instinct +3/04, Cover Ball +4/08, Disciplined +4/10, Whirlwind +7/02, Undisciplined +7/20, Strong Arm +12/01, Run Over +13/01. The unchanged byte +9/80 is unidentified. Veteran record joins and legacy trait storage remain unverified.

## In-game validation reference

These are observed gameplay trait lists, not decoded veteran records.

| Player | Active traits |
|---|---|
| James Cook III | Elusive Instinct, Disciplined (user confirmed) |
| Bijan Robinson | Highlight Reel, Whirlwind, Elusive Instinct, Disciplined |
| TreVeyon Henderson | Whirlwind |
| Saquon Barkley | Highlight Reel, Whirlwind, Elusive Instinct, Cover Ball |
| Jahmyr Gibbs | Whirlwind, Elusive Instinct, Disciplined |
| Tony Pollard | Whirlwind |
| Christian McCaffrey | RAC Receiver, Elusive Instinct, Disciplined |
| Derrick Henry | Run Over, Strong Arm, Cover Ball, Disciplined |
| Josh Jacobs | Run Over, Strong Arm, Disciplined |
| Jonathan Taylor | Strong Arm, Elusive Instinct, Disciplined |

Alvin Kamara could not be located in the game's roster UI; retirement is possible but unverified. Exclude him from validation. Whirlwind positive predictions matched four observable players, negative predictions matched five including Cook; this records the conversation's in-game outcome, not independent proof of byte extraction.

Other visible selectable WR traits include Possession Receiver, RAC Receiver, Aggressive Receiver, Steering Clear, Showboat, Cannonball and Cover Ball; the screenshot series may omit other options.

## Legacy scouting research

Source: [m27-scouting-notes.json](../server/data/lookups/m27-scouting-notes.json), tuning export containing attributeBullets, byPosition, traits, namedBullets. Draft-night attribute notes are distinct from legacy pre-draft behavioral notes. Examples: WR Catching threshold 76, Catch in Traffic 75, QB Awareness 75, Deep Accuracy 77, Carrying 82. Exact threshold equality semantics and letter grade boundaries still need testing.

Legacy categories in tuning include DropOpenPass, FeetInBounds, FightForYards, HighPointCatch, PossessionCatch, YACCatch, Penalty, SensePressure. Penalty costs 25 and has three descriptions (avoidable penalties / good discipline / rarely flagged). SensePressure costs 500 and has five descriptions covering happy feet, early release, pocket awareness, weaker recognition, and failure to sense pressure. These are tuning definitions, not proof that the underlying fields still operate in M27. Modern Disciplined and Undisciplined resemble the old Penalty states functionally; separate storage or a direct conversion remains unproven. Burse displayed legacy-style pre-draft notes even though his active modern trait list was empty after drafting. No established correlation with development.

Relevant repo files:
- [M27Parser.js](../server/src/vendor/draft-class/M27Parser.js): draft record layout; prior research noted undocumented 0x87 and 0x9c attribute offsets. These are not established trait fields.
- [m27-roster-fields.json](../server/data/lookups/m27-roster-fields.json): roster mapping; no identified legacy trait fields in prior review.
- [FranchiseService.ts](../server/src/services/FranchiseService.ts): existing madden-franchise integration, potential route to resolving table schema and IDs.

## Reproduce the comparisons

Keep original offline fixtures locally (do not commit career saves). Python 3 standard library example, run in fixture directory:

```python
from pathlib import Path
import hashlib, zlib

def read_save(name):
    raw = Path("CAREER-" + name).read_bytes()
    assert raw.startswith(b"FBCHUNKS")
    payload = zlib.decompress(raw[0x52:])
    assert payload.startswith(b"FrTk")
    print(name, len(payload), hashlib.sha256(raw).hexdigest())
    return payload

a = read_save("HAILTRAIT03")
b = read_save("HAILTRAIT04")
assert len(a) == len(b)
for i, (x, y) in enumerate(zip(a, b)):
    if x != y:
        print(hex(i), f"{x:02x}", f"{y:02x}")
# Expected: 0x7991cb 00 01
```

## Resume here

1. Cover Ball experiment completed (see follow-up above). Confirm the intended edit was made.
2. Whirlwind and Elusive Instinct experiments completed (see follow-ups above). Consider removing traits in a further save to test reversibility.
3. Resolve parent table and player-relative record layout through actual schema/parser; validate player ID joins against veteran screenshots.
4. Investigate whether legacy traits remain encoded, are generated dynamically, or are unused tuning remnants. Compare pre-draft, post-draft and altered-trait saves without advancing weeks during controlled edits.
5. Only after validation, consider a read-only trait decoder and scouting-note integration. Do not expose hidden live league data or assume unsupported fields.

No application code or save files were modified during this documentation pass. Some older chat attachments may expire; the nine post-draft test saves were available at the time of verification. Preserve them independently for reproducibility.
