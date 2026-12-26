# Changelog

All notable changes to this project are documented here. The format follows Keep a Changelog and the project uses Semantic Versioning.

## Unreleased

### Added

- Bex & Bogg (`npc_dota_hero_bex`, id 150, Dota 7.42 hotfix 2026-12-09) in the
  hero catalog. Without the entry `hero_id` silently resolved to 0.
- Bex modifiers: `modifier_bex_madness_debuff` counts as silence (exact-name
  match; the stacking tracker does not), `modifier_bex_eldritch_grasp_latch`
  counts as leash, and `modifier_bex_cosmic_horrors_rooted` as root.
- Largo: Catchy Lick ally casts count as purges (basic dispel, no gate; the
  trace modifier lands on the caster, so the count comes from the ability
  cast), and `modifier_largo_song_speed_burst` counts as haste.
- `modifier_item_caduceus_haste` (Dota 7.42 item) counts as haste.
- `modifier_huskar_inner_fire_disarm` counts as disarm. It was matched as a
  silence before even though Inner Fire only disarms and knocks back.

### Changed

- Catalog keys now use the names the game actually emits, verified against the
  modifier registry of 7.42a replays: `item_forcestaff_active`,
  `item_hurricane_pike_active` (and `_alternate`), `magnataur_empower`,
  `wisp_overcharge`, `ringmaster_strongman_tonic_buff`,
  `tusk_snowball_movement_friendly`,
  `obsidian_destroyer_astral_imprisonment_prison` and
  `omninight_guardian_angel*` (the game spells it without the `k`). The old
  spellings matched nothing, so these buffs were silently missing.
- `modifier_pangolier_fortune_favors_the_bold` is no longer counted as a root;
  the `fortune` substring meant for Oracle Fortune's End also caught this
  self-buff.
- Go directive `1.25` -> `1.26` (the 1.25 branch is EOL since 2026-08) and the
  CI matrix to `1.26.x` + stable.
- `klauspost/compress` v1.20.3 -> v1.20.5 (GitHub PR #10), `spf13/pflag`
  v1.0.10 -> v1.1.0 (GitHub PR #8), `google.golang.org/protobuf`
  v1.36.11 -> v1.36.12. `golangci-lint` pin -> v2.16.0, goreleaser pin -> v2.20.6.
- Sentry ward gold uses `catalog.SentryWardCost` instead of a literal `50`
  duplicated in the aggregator.

### Notes

- `dotabuff/manta` stays at v1.5.2: it is the latest upstream tag
  (2026-10-23, includes the fixed8 serializer fix) and no upstream release
  covers 7.42/7.42a or Bex replays yet.
- Verified on 7.42a replays (`9132513143`, `9134741911`, `9140471389`,
  `9115861673`, `9138220624`, `9140532580`, `9102537211`, `9114506950`,
  `9135950304`): parsing succeeds with no encoder errors, every entity field
  the adapter reads is present and non-zero where the game has data, and the
  Chen/Keeper of the Light/Ringmaster talent keys plus the Grimstroke shard
  gate still exist verbatim. Bex's Madness silence now reports 52 s instead of
  0 for the recorded match.
- Deliberately not classified, because the game's combat-log flags say
  otherwise: `modifier_item_nullifier_mute` (16 hero applications, zero
  `silence_modifier`) and `modifier_hoodwink_bushwhack_trap` (no root flag; the
  engine encodes it as `stun_duration`, which the stun bucket already counts).
- Hex (`modifier_shadow_shaman_voodoo` and friends) is still counted as a stun
  through `stun_duration` and is not added to silence, to avoid counting the
  same seconds twice.
- `duration_sec` still comes from `CDemoFileInfo.playback_time`, so it includes
  draft and pause time and can exceed the game clock by minutes on pro matches.

## 0.7.1 - 2026-11-08

### Fixed

- Reactive Tazer disarm is now attributed to Techies (the caster) instead of
  the bearer.

## 0.7.0 - 2026-11-08

### Changed

- `stun_duration` is now derived from combat-log modifier events (stun, hex,
  cyclone, sleep, banish) instead of the scoreboard `m_fStuns`. Taunt, fear and
  root remain separate. Overlapping intervals on one target are attributed to
  the first source.

## 0.6.0 - 2026-11-08

### Changed

- `healing` is now the single healing total, including abilities, items and
  heal-over-time ticks. `heal_duration`, `heal_value` and `heal_sources` were
  removed from the player JSON and the public `stats.Player` type.

### Fixed

- `tower_damage` now uses the game's `m_flTowerDamage` counter when present, matching client and OpenDota values.

## 0.5.7 - 2026-11-04

### Fixed

- Oracle Fortune's End is counted as a purge when cast on an ally with an active enemy debuff, even though the game leaves no purge modifier on the ally.

## 0.5.6 - 2026-11-04

### Fixed

- Oracle Purifying Flames is no longer counted as a purge. Oracle Fortune's End's basic dispel is counted instead.

## 0.5.5 - 2026-11-04

### Fixed

- Grimstroke Ink Swell is named correctly; its haste is counted without Aghanim's Shard, and the Shard adds only the purge.
- Marci Unleash pulse silence is counted as silence.
- `mana_restored` includes the actual Bottle healing-over-time applied to an ally.

## 0.5.4 - 2026-11-04

### Fixed

- `gold_lost` now uses the game client's `m_iGoldLostToDeath`, matching the post-game `gold_lost_to_death` value. The combat-log reason-1 sum remains as a fallback for replays without the client field.

### Notes

- `gold_lost` intentionally differs from `odota-cli` where available unreliable gold was lower than the theoretical death cost. See `docs/accuracy.md`.

## 0.5.3 - 2026-11-04

### Added

- `mana_restored` per player, counting mana restored to allied heroes. It is sourced from `DOTA_COMBATLOG_MANA_RESTORED`; current HLTV replays may not emit type 24.
- Save sources for Shadow Demon Disruption and Linken's active spellblock.
- Shield sources for Pipe, Pavise, Crimson Guard and Solar Crest.
- Haste sources for Marci Rebound, Grimstroke Ink Swell and the current Drum active.
- `buff_stats` sources for Sven Warcry, Troll Battle Trance with the level 20 talent, and Boots of Bearing.

### Fixed

- Corrected the Omniknight Repel, Pipe, Pavise, Marci Bodyguard, Chen Divine Favor and Drum modifier keys.
- Removed self-only Bounty Hunter Wind Walk from `invisibility`.
- Removed the empty `mana_restore` buff category.

## 0.5.2 - 2026-11-04

### Fixed

- Undying's Tombstone Bunker counts as a save through `modifier_undying_tombstone_bunker_friendly`.

## 0.5.1 - 2026-11-04

### Fixed

- Oracle False Promise is counted as a save through `modifier_oracle_false_promise_timer`.
- Wind Waker is counted as a save.
- Eul's Cyclone, Pugna Decrepify, Underlord Dark Rift and Abaddon Borrowed Time are no longer save buffs.
- Disperser's movespeed buff is counted as a purge application instead of a save.

### Notes

- These corrections intentionally differ from `odota-cli` for the affected modifiers. See `docs/accuracy.md`.

## 0.5.0 - 2026-11-02

### Added

- Public `manta` package with `ParseFile` and `ParseReader`.
- Public `stats` package with `Match`, `Player` and `SourceEntry`.
- `ErrNotReplay` and `ErrNoPlayerResource` error sentinels.

### Changed

- The command moved from the module root to `cmd/manta-cli`; install with `go install github.com/drawiks/manta-cli/cmd/manta-cli@latest`.
- The internal output model was renamed to `stats.Match` and made public.

### Notes

- `v0.5.0` is the first public API release and a preview. The API shape is frozen for `v0.5.x`; formal Go module compatibility starts at `v1.0.0`.

## 0.4.0 - 2026-11-02

### Added

- Product CLI with `--version`, `--output`, `--quiet`, `--compact`, `--stdin` and `-` input.
- Replay adapter, typed events, aggregator, catalog, roles, output model and app packages.
- Lefthook pre-commit, commit-msg and pre-push checks.
- CI, GoReleaser, SBOM, Docker image and JSON Schema.
- Resource benchmark and parity harness.

### Changed

- The module path is `github.com/drawiks/manta-cli`.
- Manta is pinned to v1.5.2.

## 0.1.0 - 2026-11-02

### Added

- First product release: parses a Dota 2 replay into the odota-cli match JSON.
