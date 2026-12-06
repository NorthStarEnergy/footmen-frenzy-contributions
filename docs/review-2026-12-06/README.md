# Footmen Frenzy maintainer handoff

## League maps

1. Review and land [Witch Doctor #6](https://github.com/CptBeefheart42/footmen-frenzy/pull/6) through the league forge. Its head is `562f788`. The [Serpent Ward follow-up](https://github.com/NorthStarEnergy/footmen-frenzy-contributions/pull/1) already merged into that branch.
2. Review and land [gold timing and lobby choices #13](https://github.com/CptBeefheart42/footmen-frenzy/pull/13), head `46c5f3f`, on top of the updated main. This supersedes [#8](https://github.com/CptBeefheart42/footmen-frenzy/pull/8) and its stacked [#9](https://github.com/CptBeefheart42/footmen-frenzy/pull/9). Skip both. #11 and #12 are closed. The maintainer is already requested on #6 and #13.
3. After integration, run the combined check on the actual release head. Verify the deployed parser interprets Colossal values as −1 for endless, 0 for Off and the positive wave cap otherwise. Check bot-hosted and human lobbies in Warcraft III, both gold settings, gear handoffs and Witch Doctor wards. Keep 1v1 and 9v3 separate this cycle.

**Release status:** hold. At the two reviewed heads, both maps built and passed JASS and archive verification. The combined run passed 335 gameplay simulation checks, 74 result-document checks and three Witch Doctor tests. Tool tests still fail on this local setup. The fleet sender, deployed parser and live match were not verified.

**Gold and items.** Standard Public gold unlocks at 3:50 (230 game seconds from match start). Pro and Private open at 0:00. A recognized hosting bot may send `-nopool` before the unlock to disable gold sharing for that Public match. All modes allow item handoffs, including packhorses. See the [bot receiver instructions](https://github.com/NorthStarEnergy/footmen-frenzy-contributions/blob/46c5f3fd76ed07bc142eea17da493217c4a3db2c/docs/799x-bot-pooling.md).

## Verified merge preview

Starting from league main 5aa4982, both PRs rebased in the order above without conflicts. The [combined source at e62a0e8](https://github.com/NorthStarEnergy/footmen-frenzy-contributions/tree/e62a0e8de66995a9e603173c4a6a8de4de9731c1) matches the complete Git tree used for the combined tests, 5214ef4. The preview is a reference for review. Keep the two original PRs as the merge targets.

## Separate changes

The [December 5–6 source review](tonight-source/README.md) contains the verified gameplay script patches and decoded object changes for the installed 799X, Solo and FFA maps. A maintainer can use these files to review the local work that extends beyond #6 and #13.

[Wiki cleanup #10](https://github.com/CptBeefheart42/footmen-frenzy/pull/10) is an independent review. It changes the wiki export and does not gate the map cut.

The [Discord changelog](Discord-changelog.md) and [itemized local comparisons](local-comparisons/) include the separate NorthStar test maps. Those local hero, troop, bounty and XP changes are **not all in #6 or #13**. The comparison files give the old and new values for reviewing any additional ports. The local Solo and FFA Hero Trigger Fixes builds are separate as well. No FFA binary or local 799X binary is part of the league PRs.

This branch is documentation for review. It does not need to be merged into the game.
