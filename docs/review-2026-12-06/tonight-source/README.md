# Tonight’s map code for review

These files show what actually changed between each local map’s last Wheel Zoom build and the final installed test on December 6. They give the league maintainer source to inspect when choosing follow-up PRs. This branch is a review reference. Merging it would only add documents.

| Map | Gameplay script | Strings and object changes |
|---|---|---|
| 799X | [JASS patch](799x/war3map.j.patch) | [799X files](799x/) |
| Solo Foots | [JASS patch](solo/war3map.j.patch) | [Solo files](solo/) |
| FFA Foots | [JASS patch](ffa/war3map.j.patch) | [FFA files](ffa/) |

The [player changes](player-changes.txt) list old and new values. Each map directory also contains its string-table patch and all changed decoded Warcraft object fields and records. In the JSON lines files each row holds the change type, key, previous value and final value. A field key records the object ID, field ID, rank, column and occurrence. Each stored field value includes its Warcraft type and suffix. Null means no override.

**Review order.** See the [current four-PR queue](../README.md). Hero and army follow-ups are #14 and #15. FFA stays a separate local map.

**Verification.** Each text patch was applied to its recorded pre-session source and reproduced the final script or string table byte for byte after CRLF normalization. Applying the decoded object edits reproduced the final field and record dictionaries. The [verification record](verification.json) identifies both maps and the tested text hashes. These checks verify the exported source. They do not establish compatibility with league main or live gameplay. The map binaries, editor containers, imported assets and local tool configuration are outside this review packet.
