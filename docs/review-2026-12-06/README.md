# Footmen Frenzy · maintainer review for December 5–6

**Latest balance revision against the original 799W-RC6** · [Itemized changelog and handoff](https://github.com/NorthStarEnergy/footmen-frenzy-contributions/blob/3699fa712e929343f506dda425a9e69b9f8dd859/docs/shared-balance-review/README.md) · [Copy-ready Discord summary](https://github.com/NorthStarEnergy/footmen-frenzy-contributions/blob/3699fa712e929343f506dda425a9e69b9f8dd859/docs/shared-balance-review/Discord%20summary.txt)

The final stack uses the 799W War Stomps and troop rolls, keeps the Chain Lightning buff, and gives Solo the 799X hero kits and army choices. Earlier overnight numbers below are historical.

**Merge queue: #6 → #13 → #14 → #15.** Use the league forge for each merge. This page and the original authoring branch are reference material. Neither needs to be merged.

| Order | Review and approve | What changed | Published head |
| --- | --- | --- | --- |
| 1 | [#6 Witch Doctor](https://github.com/CptBeefheart42/footmen-frenzy/pull/6) | Ward kit, ward skin alignment and tests. The [Serpent Ward follow-up](https://github.com/NorthStarEnergy/footmen-frenzy-contributions/pull/1) is already included. | `562f788` |
| 2 | [#13 Lobby modes and gold](https://github.com/CptBeefheart42/footmen-frenzy/pull/13) | Public gold unlocks after 230 seconds. Pro and Private open immediately. Only a recognized bot can keep Public gold closed. Heroes and packhorses can share items in every mode. | `46c5f3f` |
| 3 | [#14 Heroes and spells](https://github.com/CptBeefheart42/footmen-frenzy/pull/14) · [review only these changes](https://github.com/NorthStarEnergy/footmen-frenzy-contributions/compare/e62a0e8de66995a9e603173c4a6a8de4de9731c1...a4a937bfa3230a4857e08b4d52e0d725e3cadc2f) | Akama, Cat, per-caster Pounce, other hero and spell adjustments, Solo icons and regression tests. | `a4a937b` |
| 4 | [#15 Army and Public XP](https://github.com/CptBeefheart42/footmen-frenzy/pull/15) · [review only these changes](https://github.com/NorthStarEnergy/footmen-frenzy-contributions/compare/a4a937bfa3230a4857e08b4d52e0d725e3cadc2f...e9ae3ede06069ff5312c44e138e9fb29430e0600) | Five alternate troops, army cap and one-hero safeguard, troop stats, gold bounties, reinforcements and Public XP. 799X only. | `e9ae3ed` |

Skip #8 and #9. Wiki #10 is independent. The four-step rebase rehearsal matched the reviewed source tree after each step against league main `5aa4982`. Recheck on the actual forge head before merging. All four PRs are open for human review. Maintainer edits are enabled. Auto-merge is off. The maintainer still needs a green forge check before merging.

## Review the numbers

- [Discord posts by heroes, spells, units and items](discord/README.md) — map-specific old and new values.
- [League editor changes by PR](discord/league/README.md) — old and new values on the league baseline.
- [Complete changelog and intermediate build history](discord/complete-review.zip) — downloadable archive.
- [Original authoring inputs](https://github.com/NorthStarEnergy/Footmen-Frenzy/tree/dd6c9b7e9b1b3ca400f2062a0536dd3842743b5d/overnight-authoring) and [verified native map diffs](tonight-source/). Local-only FFA is recorded separately. Older experiments are not additional merge requests.

## Before a test map

1. Seed the offline checker's cache in the **maintainer checkout**, including the [ten pinned assets](https://github.com/NorthStarEnergy/Footmen-Frenzy/blob/f37b7f659d540bd12da5601c82574f162b963e80/manifest.json). Four are needed for #14 and all ten for #15. From a checkout of the reviewed source, `python tools/cache_overnight_art.py` verifies each file under `.tools/blobs/`. Copy the verified blobs into the maintainer cache before `ff pr check`. No credential is needed to download these ten files. Mirror them to the normal league asset store before release.
2. Follow the normal forge flow, one PR at a time. Fetch and review the indicated PR, run `ff pr check N`, and, once approved, use `ff pr land N` to open the forge PR. Fast-forward only after forge CI passes. Keep 799X and Solo separate this cycle.
3. At #15 both maps built and passed JASS and packed-map verification. The combined run passed 343 gameplay checks and 74 result-format checks. The full Windows check still has the five tooling failures also seen on the baseline. #14 had 341 gameplay checks and 74 result-format checks pass.
4. Verify both maps in Warcraft III. Check overlapping hero casts, ward buttons, army switching, the one-hero limit, gold timing and hero/packhorse item handoffs. Verify the real bot sender and the deployed results parser for endless, off and capped Colossals. Those live checks have not been performed.

No league map has been released by these changes.
