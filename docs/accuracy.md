# Accuracy

The output contract is the `odota-cli` match JSON plus the `mana_restored` extension and client-sourced `gold_lost` and `tower_damage`. Validation uses five modern replays with a reference `.out.json` per match.

The corpus covers identity, KDA, level, last hits, stuns, damage, healing, mana restoration, buffs, debuffs, positions, lanes, gold counters, first blood and courier kills. Fields are compared exactly except for the documented catalog corrections, the `mana_restored` extension and client-sourced `gold_lost` and `tower_damage`.

The interval is sampled after packet entities are applied. Sampling on the net tick sees the previous packet and leaves networth and death transitions one tick behind the reference.

## Client corrections

- `gold_lost` comes from `m_vecDataTeam.<slot>.m_iGoldLostToDeath`, the game's actual total gold lost to deaths. It can be lower than the sum of `DOTA_COMBATLOG_GOLD` entries with reason 1 because only available unreliable gold is lost. The combat-log sum remains as a fallback for replays without the client field.
- `tower_damage` comes from `m_vecDataTeam.<slot>.m_flTowerDamage`, the game's final building-damage counter. The combat-log sum remains as a fallback for replays without this field; it can miss damage to the Ancient and damage attributed to illusions or other sources.

A sweep of 18 available replays (180 player rows) matched `m_iGoldLostToDeath` exactly. A sweep of 25 available replays (250 player rows) matched `m_flTowerDamage` exactly.

## Catalog corrections

`v0.5.0` matched `odota-cli` exactly. The following corrections intentionally differ from it:

- Oracle False Promise is tracked through `modifier_oracle_false_promise_timer` and counted as a save.
- Oracle Purifying Flames is a heal, not a purge. Oracle Fortune's End's basic dispel is counted from the ability cast when it targets an ally with at least one active enemy-applied modifier; the game does not leave a purge modifier on the ally.
- Wind Waker (`modifier_wind_waker`) is counted as a save.
- Eul's Cyclone, Pugna Decrepify, Underlord Dark Rift and Abaddon Borrowed Time are not save buffs.
- Disperser's movespeed buff is counted as a purge application, not a save.
- Undying's Tombstone Bunker (`modifier_undying_tombstone_bunker_friendly`) is counted as a save.
- Shadow Demon Disruption and Linken's active spellblock are saves.
- Pipe, Pavise, Crimson Guard and Solar Crest barriers are shields; Solar Crest no longer counts as `buff_stats`.
- Marci Rebound and Grimstroke Ink Swell count as haste; Ink Swell's Aghanim's Shard adds only the purge, not the haste.
- Sven Warcry, Troll Battle Trance with the level 20 talent, and Boots of Bearing are `buff_stats`.
- Marci Unleash pulse silence (`modifier_marci_unleash_pulse_silence`) is counted as silence.
- Stale modifier keys for Omniknight Repel, Pipe, Pavise, Marci Bodyguard, Chen Divine Favor and Drum were corrected.
- Bounty Hunter Wind Walk was removed from `invisibility`; it is self-only.
- `mana_restore` was removed from buff categories. `mana_restored` counts mana restored to allied heroes only; self-casts are excluded.
- `mana_restored` uses `DOTA_COMBATLOG_MANA_RESTORED` (type 24) when present and adds the actual Bottle healing-over-time applied to an ally. Current HLTV replays do not emit type 24, so those events are absent; Bottle is measured from `modifier_bottle_regeneration` and the target's mana.

## Dota 7.42 / Bex & Bogg

- Bex & Bogg (`npc_dota_hero_bex`, id 150) is in the hero catalog.
- `modifier_bex_madness_debuff` is counted as silence by exact name; the game sets `silence_modifier` on all 27 hero applications in `9132513143`. The stacking-only `modifier_bex_madness_tracker` is not a silence.
- `modifier_bex_eldritch_grasp_latch` is counted as leash. `modifier_bex_cosmic_horrors_rooted` is a root through the existing substring rule and carries `root_modifier` on all 38 hero applications.
- Largo's Catchy Lick is a basic dispel with no gate. Its trace modifier lands on the caster, so ally casts are counted as purges from ability events. `modifier_largo_song_speed_burst` is haste.
- Catalog keys use the names the 7.42a modifier registry actually contains: `item_forcestaff_active`, `item_hurricane_pike_active(_alternate)`, `magnataur_empower`, `wisp_overcharge`, `ringmaster_strongman_tonic_buff`, `tusk_snowball_movement_friendly`, `obsidian_destroyer_astral_imprisonment_prison`, `omninight_guardian_angel*`, `item_caduceus_haste`. The previous spellings matched nothing.
- `modifier_pangolier_fortune_favors_the_bold` is excluded from root; the `fortune` substring is for Oracle Fortune's End.
- `modifier_huskar_inner_fire_disarm` is a disarm, not a silence.
- Not classified on purpose: `modifier_item_nullifier_mute` (zero `silence_modifier` on 16 hero applications) and `modifier_hoodwink_bushwhack_trap` (no root flag; counted as `stun_duration`). Hex stays in the stun bucket rather than being counted as silence as well.
- Verified on 7.42a and Bex replays: `manta` v1.5.2 parses them with no encoder errors, all adapter fields are present, and the Chen (`special_bonus_unique_chen_12`), Keeper of the Light (`special_bonus_unique_keeper_of_the_light_14`) and Ringmaster (`special_bonus_unique_ringmaster_the_box_strong_dispel_and_flying`) talent keys plus the Grimstroke shard gate exist verbatim. The Chen talent is level 25 and was not selected in the sampled pro matches, so only its name is verified.

Known differences in the five-replay corpus:

- `9048749977`: Hoodwink has `wind_waker` save duration 9 where the reference has 0; `tower_damage` differs for 4 players and `gold_lost` for 7.
- `9053590215`: `tower_damage` differs for 4 players; `gold_lost` differs for 8.
- `9064082159`: `tower_damage` differs for 5 players; Huskar is 7,981 in the combat-log reference and 9,789 from the client. `gold_lost` differs for 8.
- `9064911131`: `tower_damage` differs for 6 players; `gold_lost` differs for 7.
- `9065268582`: Oracle has `oracle_false_promise` save duration 59 where the reference has 0; the reference's 46 Purifying Flames purge applications are replaced by 2 Fortune's End ally purges. `tower_damage` differs for 6 players; `gold_lost` differs for 9.

On `9064082159`, Huskar's combat-log estimate is 7,981 while the client/OpenDota value is 9,789; the 1,808 difference is damage to the Ancient (`npc_dota_goodguys_fort`). The client counter also includes damage attributed to illusions and other sources.

Undying is not present in the five-replay corpus, so the Tombstone Bunker correction adds no harness difference there. The catalog corrections and `mana_restored` add further expected differences on matches with the affected items and abilities.

`make parity` reports these differences. Do not add a tolerance; update or rebase the references, or add an explicit divergence allowlist, before claiming exact parity again.

## Removed fields

- `healing` is now the single healing total. `heal_duration`, `heal_value` and
  `heal_sources` are no longer emitted. This intentionally differs from
  `odota-cli`; the parity harness ignores those reference fields.

## Stun rework (v0.6.0)

- `stun_duration` is no longer the scoreboard `m_fStuns`. It is derived from
  combat-log modifier events: stun, hex, cyclone, sleep and banish. Taunt, fear
  and root remain in their own fields. Overlapping intervals on one target
  within the stun bucket are attributed to the first source. This intentionally
  differs from `odota-cli` and OpenDota.

## Harness

The parity harness is `tests/replay/parity_test.go`. It reads `MANTA_REPLAY_DIR` and skips when the corpus is absent. The corpus is not committed because the files are hundreds of megabytes.

If a future patch moves an interval field, add a focused comparison that prints the values around the boundary, change the sampling strategy in `internal/replay`, and run the parity harness before and after. Do not add a tolerance without a recorded reason.
