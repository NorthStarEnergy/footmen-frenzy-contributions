**1/5 · Installed locally | 799X RC6 Pooling**
• **Public gold** — the previous Open Pooling test unlocked gold at 0:00. It now unlocks at **3:50 (230 game seconds)** from match start, matching 799W-RC6. The Allies menu, F3 and autopool follow that clock.
• **Pro and Private gold** — both remain open at 0:00. Transfers are limited to teammates.
• **New bot option for Public** — a recognized league host bot can send `-nopool` before 3:50 to keep gold closed for that match. With no command the usual timer applies. Players and watcher bots cannot set it. A late command cannot close an open pool.
• **Items** — no binding to players, heroes or packhorses. Teammates can still pass gear, crafted items and dropped boots before 3:50 and even under the bot’s gold lock. Existing item and inventory limits are unchanged.
• Both local 799X copies are installed and verified. The fleet-side sender and live match are unverified. The league test map has not shipped.

---

**2/5 · League lobby changes | Proposed in #13**
• Public default — bots skip menus and start Public Single Draft with 100 gold. Public Colossals change from 10 waves to endless.
• Player-hosted lobbies — opening choices go from 4 to 3 (Public, Pro, Private/Tournament). Teal gets first choice, then the first active human. A 10-second timeout starts Public Single Draft.
• Public hero selection — preset Single Draft becomes one 10-second vote for Single Draft, All Pick or All Random. It ends early if everyone votes. A tie gives Single Draft. There is no pooling vote.
• Pro — fixed 10 Colossal waves become a vote for 5 or 10. A tie gives 10. Pro keeps Single Draft and 100 starting gold.
• Private — the host chooses Off or 1–10 waves. Private keeps Single Draft, 275 gold, no towers and no autosend. A 10-second timeout falls back to Public Single Draft.
• Gold and items — Public gold opens at 230 seconds. Pro and Private open at 0 seconds. The optional host-bot command affects gold only. The 799X Public AFK check again waits for the trading timer. Gear stays shareable throughout.
• League results — endless waves change from 0 to −1. Off stays 0 and a capped game reports its wave count. Deployed parser verification is pending.

---

**3/5 · Witch Doctor | Proposed for league 799X and Solo**
• 799X replaces Forked Bolt and Phase Shift with Serpent Ward and Sentry Ward. Solo already had ward slots. Both maps now wire the ward ranks to the intended summons and match the selection text and buttons. Cast keys Z/X/C/V, learn keys Q/W/E/R.
• **Serpent Ward (Z)** summons 2/3/2/3/3/4 wards. Each hits for 26–28/26–28/51–56/61–65/71–76/71–76 piercing damage. Duration is 20/22.5/25/25/25/30 seconds. Cooldown is 11/10/9/8/7/6 seconds.
• **Sentry Ward (X)** is visible, grants True Sight and has 600 day/night sight. HP is 50/100/125/175/200/250. Duration is 10/12/15/20/25/30 seconds. Cooldown is 30/25/20/18/15/10 seconds.
• **Healing Ward (C)** now uses a rank-specific ward. It heals 1/1.5/3/3.8/4.5/5% of maximum HP per second within 500 range. Each ward has 50 HP. Duration is 15/17/20/25/30/35 seconds. On Solo, duration rises from 15 seconds at every rank to those values. Solo cooldown falls from 12/12/10/10/10/10 to 11/10/9/8/7/7 seconds. On 799X those timings are unchanged.
• **Transmute (V)** stays in the kit. The added tests verify its existing 145/130/120-second cooldown and 450 range.
• **Merged into the #6 branch.** Follow-up #1 replaces the generic Serpent Ward skin ability at ranks 3/4/5–6 with the matching rank ability. Spell immunity stays. All three Witch Doctor regression tests passed locally on both maps. Upstream #6 is still open.

---

**4/5 · Earlier local changes carried forward from Editor Sync**
• **New since 799W-RC6:** Gragas and Gul'dan have roster slots. Akama trades Shadow Clone for a moving Veil of Silence lasting 15 seconds, with 500/600/700 radius. The Craziest Cat Ever trades Cleaving Attack for Drunken Haze.
• Eligible Public games extend Mass from 148.5 to 178.5 seconds. Five reinforcements are due at 133.5 seconds, 45 seconds before Mass ends. The first standard Colossal timer moves from 290 to 320 seconds.
• Bases gain alternative troop production with a 60-second switch lock. Burning Archer, Mountain Giant, Marine, Grunt and Kodo spawn every 6.25/12/7/6/6.75 seconds respectively. Marine Stim costs 100 HP for 10 seconds, on a 30-second cycle.
• Soviet Sniper's Golovu Shot cooldown increases from 220/210/200 to 300/300/300 seconds. Mana cost increases from 150/175/200 to 200/225/250. Ring of J33Bus gold cost increases from 30,000 to 50,000.
• **Since Troop Cadence:** Burning Archer HP falls from 560 to 540. Mountain Giant spawn interval drops from 15 to 12 seconds and base Public XP rises from 85 to 90. Ghoul spawn interval rises from 5.50 to 5.75 seconds and base Public XP falls from 40 to 39.
• **Since Troop Rewards:** 19 switched-tier bounties were corrected. All 25 now match the regular tier. Switched Night Elf T1 Archer gold falls from 39–41 to 35–37. Its regular payout stays 35–37.
• The Editor Sync predecessor was preserved in the local test archives. No live match or native World Editor save was verified. These local changes are separate from the pending league PRs. See the attached review for every recorded value change.

---

**5/5 · More changes worth trying in local 799X**
• **Public XP catch-up.** The normal rate is 100%. Once the first Colossal arrives, heroes below level 7 get 200%. A level-5 hero before that wave gets 150%. For eligible enemy kills from level 7, a one-level lead carries no penalty. Beyond that, XP and gold fall by 15% per extra level, capped at 60%. Hero kills use the higher of the victim's level and the opposing team average.
• **Shere-Khan.** Starting Strength/Agility/Intelligence changes from 19/20/17 to 17/19/14. Growth per level changes from 1.8/2.4/1.7 to 2.0/2.5/1.5.
• **Guardian.** Purification Nova, Force Field, Conduit Aura and Time Spiral become Time Warp, a revised Force Field, Psionic Recall and Guardian Shield.
• **Moon Walk.** Normal duration changes from 16/20/22/25/27/30 to 15/16/17/18/19/20 seconds. Hero duration changes from 16/20/23/25/27/30 to the same new values.
• **Burning Archer and Ghoul.** Burning Archer starts with 125 mana and adds 10 damage for 7 mana per Searing Arrow. Ghoul's primary attack deals 20–24 every 0.90 seconds. Its structure attack deals 11–12 every 0.82 seconds.
• **Wiki cleanup, separate from gameplay.** Proposed league wiki listings shrink from 247 to 134 items on 799X and from 152 to 136 on Solo. Hidden helper units drop out of the summon pages. The Dragon Tamer's rank-three Blue Drake stays listed.
