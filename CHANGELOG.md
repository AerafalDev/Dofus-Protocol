# Changelog

Each entry names the build it adds or the builds it changes.

## 2026-12-21

All three builds. The numbers and types of the fields are unchanged and messages are read as before; code generated from
the older files must follow the names below, and may now tell an absent optional field from one set to zero.

- 155 fields are now marked `optional`, as the client declares them: the older files lost it.
- `AllianceSummaryRequest`: `text_filer` is now `text_filter`.
- `QuestObjective`: `objective_reached` is now `objective_pending`. The old name said the opposite: true means the
  objective is still to do.
- `KOTHUpdateEvent.KOTHAllianceInformation.KOTHScore`: `unknown2` is now `cumulated_scores`, the score shown on screen.
- Added an enum of seven values that no field uses, still unnamed: `Unnamed_ctng` on 3.8.4.9, `Unnamed_lfa` on 3.8.4.8
  and 3.8.2.5, with its type URL.

## 2026-12-17

All three builds. The numbers and types of the fields are unchanged; the names below change, so code generated from
the older files must follow them.

- Named 39 more fields the client reads, among them the prisms' `cristal_number_left`, the guild's weekly activity
  points, the guild raids' rewards and ladders, the party's `dungeon_id`, the item price histories and the fight
  triggers' thresholds. The field placeholders go from 643 to 604, and 98.7 % of the fields the client reads are
  named.
- Named two messages: `FightFighterShowEvent` (a fighter and its `static_pose`) and `ExchangeRestrictedEvent`.
- The message that was called `FightFighterShowEvent` is `FightSynchronizeEvent`, its list now `fighters`, in the
  type URLs too.
- `Bonus.Type`: `TYPE_FEED_XP` moves from 10 to 26, the value the client reads; 10 is `TYPE_VALUE_10`.

## 2026-12-16

All three builds. The numbers and types of the fields kept are unchanged; the names below change, so code generated
from the older files must follow them.

- Named 204 more fields, among them the fight statistics (`damage_done`, `heal_received`...), the fight marks, the
  surrender vote, the staging events, the harvest bonus and the trade requests. On 3.8.4.9 the placeholders go from
  862 to 643, and 97 % of the fields the client reads are named.
- Renamed the message `CommonSpellItem` to `FightTurn`.
- `ExchangeRecycleTradeStartedEvent` and `ExchangeMountsPaddockRemoveEvent` had each other's name: swapped, in the
  type URLs too.
- `GameActionFightEvent.EffectRemove`: `effect` is now `entity_id`.
- Removed unnamed fields the client declares but never uses, which do not belong to the protocol: 15 on 3.8.4.9, 14 on
  3.8.4.8 and 17 on 3.8.2.5.

## 2026-12-15

- Added 3.8.4.9: 102 files, 1,637 messages, 412 nested types, 272 enums, 4,670 fields, 1,563 enum values and 2,321
  type URLs. Same protocol as 3.8.4.8 under new obfuscated names.
- 3.8.4.8: named `AnomalySubareaInformation`'s fields `reward_rate` and `subarea_id`.
- 3.8.2.5: took the names 3.8.4.8 has: 8 messages, 1 enum, 50 fields and the 4 files left unnamed. A few fields
  already named changed name.

## 2026-12-13

- Added 3.8.4.8: 102 files, 1,637 messages, 412 nested types, 272 enums, 4,669 fields, 1,563 enum values and 2,321
  type URLs. Every file now has its package and path; every oneof is named.

## 2026-12-10

- Added 3.8.2.5: 102 files, 1,637 messages, 412 nested types, 272 enums, 4,672 fields, 1,563 enum values and 2,321
  type URLs.
