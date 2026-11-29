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


## Schema-based breakthrough (2026-11-28)

Retrieved and decompressed upstream [M27_620_0.gz](https://github.com/bep713/madden-franchise/blob/master/data/schemas/27/M27_620_0.gz), meta major 620/minor 0/gameYear 27. Player schema has 389 attributes and 94 PT_ Boolean fields (including unused/archetype fields, not necessarily selectable traits). The actual HAILTRAIT07 Player table has 389 members and the decoded masks match all eight controlled experiments. All eleven post-draft fixtures were reopened from /mnt/data and sequential differences reproduced in this pass.

### Actual Player table header (HAILTRAIT07)

Using the upstream M20/M24 table-header parsing strategy, the table begins at decompressed offset 0x6b1458; name Player, unique ID 1612938518 (0x60237d16), internal table ID 4236. Primary data begins 0x6b1b54, capacity 3960 rows, stride 292 bytes. Secondary string data begins 0x7cc034, length 518760 (131 bytes per row). Offset directory starts table+0xe8, 389 big-endian uint32 entries. These are fixture-specific locations; locate table by validated name/UID and parse its header dynamically.

Burse row 3229, Hail row 3245; trait base is row byte 278. FirstName is a big-endian string offset at row byte 56, LastName at row byte 48, relative to the secondary string region. Both pointers were checked against actual names. This replaces the earlier inferred name-stride join.

### Field names and verified bit positions

| Field | Declared schema index | Attribute array index | Byte within primary row | Mask |
|---|---:|---:|---:|---|
| PT_HIGHLIGHTREEL | 254 | 37 | 278 | 02 |
| PT_ELUSIVEINSTINCT | 237 | 20 | 281 | 04 |
| PT_COVERBALL | 230 | 13 | 282 | 08 |
| PT_DISCIPLINED | 231 | 14 | 282 | 10 |
| PT_RACRECEIVER | 281 | 64 | 284 | 10 |
| PT_WHIRLWIND | 307 | 90 | 285 | 02 |
| PT_UNDISCIPLINED | 303 | 86 | 285 | 20 |
| PT_STRONGARM | 293 | 76 | 290 | 01 |
| PT_RUNOVER | 285 | 68 | 291 | 01 |

RAC Receiver is schema-derived and corroborated by McCaffrey's in-game trait list, not a controlled toggle. The eight other rows match controlled comparisons.

The schema attribute array order is different from declared index. Follow upstream [FranchiseFileTable.js](https://github.com/bep713/madden-franchise/blob/master/src/FranchiseFileTable.js) readOffsetTable: read index offsets in array order, skip final/const/function/repeated offsets, sort by indexOffset, calculate bit widths from next valid offset (cap 32), reverse within each packed 32-bit chunk as implemented there. For this exact schema, PT_ fields occupy array indices 4..97, FirstName 177, LastName 210, TeamIndex 365. The six explicit skipped fields are array indices 181..185 and 351. A Python implementation of the upstream algorithm was run on actual saves. Do not assume these indices apply to other schemas.

### Actual decoded player rows (HAILTRAIT07)

| Player | Row | Active PT_ fields (prefix omitted) |
|---|---:|---|
| Saquon Barkley | 140 | COVERBALL, ELUSIVEINSTINCT, HIGHLIGHTREEL, WHIRLWIND |
| James Cook III | 542 | DISCIPLINED, ELUSIVEINSTINCT |
| Jahmyr Gibbs | 933 | DISCIPLINED, ELUSIVEINSTINCT, WHIRLWIND |
| TreVeyon Henderson | 1123 | WHIRLWIND |
| Derrick Henry | 1129 | COVERBALL, DISCIPLINED, RUNOVER, STRONGARM |
| Josh Jacobs | 1305 | DISCIPLINED, RUNOVER, STRONGARM |
| Alvin Kamara | 1462 | ELUSIVEINSTINCT, RACRECEIVER, WHIRLWIND |
| Christian McCaffrey | 1721 | DISCIPLINED, ELUSIVEINSTINCT, RACRECEIVER |
| Tony Pollard | 2144 | WHIRLWIND |
| Bijan Robinson | 2279 | DISCIPLINED, ELUSIVEINSTINCT, HIGHLIGHTREEL, WHIRLWIND |
| Jonathan Taylor | 2624 | DISCIPLINED, ELUSIVEINSTINCT, STRONGARM |
| Jamal Burse | 3229 | HIGHLIGHTREEL, UNDISCIPLINED |
| Cory Hail | 3245 | COVERBALL, DISCIPLINED, ELUSIVEINSTINCT, HIGHLIGHTREEL, RUNOVER, STRONGARM, WHIRLWIND |

Kamara's row exists but active roster/retirement status remains unverified. Prior veteran offset/byte claims are superseded by this direct schema-based decode.

### Pre-draft implications

Ran the same reader on CAREER-BASEPREDRAFTJOSH. Burse and Hail occupy the same Player rows 3229 and 3245 with no active PT_ flags. Thus these undrafted prospects have Player records with modern trait storage before drafting; no inference about standalone CAREERDRAFT export support follows automatically. DraftPlayer schema has a Player reference; DraftBoardPlayerEvaluation includes TraitUnlock01..12 Boolean fields (scouting unlock state, not necessarily actual traits).

### Legacy structures

The upstream schema declares PlayerTraitTable with Boolean selectors and associated Boolean/int values (PenaltyValue and SensePressureValue are ints), PlayerTraitDisplayTable with EnumTable references for legacy categories, PlayerTraitGenerator with MinValue/MaxValue/Trait/GenerateTrait, and PlayerTraitEval with PlayerTraitEnumTable and PlayerTraitTuning references. This supports legacy infrastructure existing in the schema, not proof of independent per-player legacy storage. PlayerTraitTable and PlayerTraitGenerator literal null-terminated names were not found in the two decompressed saves; PlayerTraitDisplayTable and PlayerTraitEval were found. Their record contents and references remain to be examined. Do not claim old gameplay mechanics are active merely because tuning/schema definitions exist.

### Remaining work

- Integrate named-field reader via madden-franchise (already used by FranchiseService.ts) and test against different saves; the npm library was not runnable in this environment because dependency downloads were unavailable. Header/offset/name decoding was directly implemented and tested instead.
- Investigate legacy evaluation and scouting note tables and their relationship to modern flags.
- Test offline whether editing pre-draft Player flags survives drafting, and separately whether CAREERDRAFT export/import preserves them. Do not edit live league data.

No game files or application code changed; only this research document.


## In-game trait assignment constraints (2026-11-28)

User-reported controlled editor observations on Josh Allen (offline franchise):
- Starting with nine active traits, adding Paranoid caused the editor to display "Max Traits Reached" at ten. This supports a ten-trait cap for the tested QB/editor context; global applicability is not yet verified.
- With Paranoid active, Oblivious was absent from the Add Trait menu. The user removed another unrelated trait to bring the active count below the cap and checked again; Oblivious remained absent. This isolates the incompatibility from the maximum-count restriction.
- The editor therefore filters at least this incompatible combination before selection. Reverse-direction filtering and reappearance after removing Paranoid have not yet been separately reported.
- The modern PT_PARANOID and PT_OBLIVIOUS fields are consistent with mutually exclusive pressure-sensitivity behaviors, but do not prove that a separate legacy SensePressure value is absent.
- PlayerTraitTuning declares ExclusionGroups and MaxTraitsAllowed. These are likely configuration mechanisms; their actual values and full compatibility matrix remain to be retrieved. Other proposed incompatible pairs (Disciplined/Undisciplined, Conservative/Risk Taker, Frozen Solid/Snow Ball, Anchored/Quick Clock) are hypotheses, not tested results.

Evidence here is the user's in-game report, not a fresh binary comparison. Preserve the distinction between schema declarations, observed UI behavior and decoded tuning instances. The previously recorded binary results are historical claims requiring independent reproduction from the original fixtures before upstream publication; this update does not reverify them.


### ExclusionGroups schema and save reference inspection

Reopened and decompressed upstream M27_620_0.gz (meta 620/0, gameYear 27). Exact definitions:
- PlayerTraitTuning (base BaseTuning): ExclusionGroups, type FootballPlayerTraitEnumTableEntry[][]; MaxTraitsAllowed, int 0..15, schema default 0 (not configured value).
- FootballPlayerTraitEnumTableEntry (base EnumTableEntry): Description, LongName, ShortName, TraitRef (FootballPlayerTrait), Value (FootballPlayerTraitEnum).
- FootballPlayerTrait: Description, GUID, Name, PositionFlagTable (PositionFlagTable).
- PlayerTraitEval: PlayerTraitEnumTable (EnumTable), PlayerTraitTuning (PlayerTraitTuning).
- The only direct reference to PlayerTraitTuning in the schema is PlayerTraitEval.PlayerTraitTuning.

Directly read and zlib-decompressed CAREER-BASEPREDRAFTJOSH and CAREER-HAILTRAIT07 from /mnt/data in this pass. PlayerTraitEval table starts at 0xa947f4 and 0xa94afc respectively, internal table ID 5062, UID 1058952504, one record of eight bytes. Offset directory 00000020 00000000, raw row 80a8b23e 80a8b19e in both fixtures. Using the upstream 15-bit table ID / 17-bit row reference split, the two words decode to table 16468, rows 45630 and 45470 respectively. In schema field order, offsets are 32 then 0, so the tentative mapping is enum table = second word, tuning = first word. A scan for padded table names followed by the expected SPBF header signature found no local table ID 16468 in either save. Literal null-terminated PlayerTraitTuning, ExclusionGroups, MaxTraitsAllowed and FootballPlayerTraitEnumTableEntry names are absent from HAILTRAIT07. External tuning references are a hypothesis, not proven.

No configured exclusion groups or maximum values were recovered from these saves. The nested-array type supports grouping, but actual group memberships and enforcement semantics must be extracted from tuning assets or tested in the editor. Search the original Frosty franchise tuning export for PlayerTraitTuning and the enum/position records. The fork tree contains the scouting-notes lookup, but no separately named exclusion/tuning export was located. No application or game files changed.
