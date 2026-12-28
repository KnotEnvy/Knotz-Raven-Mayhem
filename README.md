# Knotz Raven Mayhem

**Clear the flock. Chain the combo. Take on the Raven King.**

A free cabinet-style arcade shooter from Hacktivate Nation Studios. Earn stars and coins, unlock weapons and equipment, then chase a better grade on your next run. Play with a mouse or touch input right in your browser.

[**▶ Play Raven Mayhem free**](https://knotenvy.github.io/Knotz-Raven-Mayhem/) · [More studio games](https://hacktivatenation.itch.io/) · [YouTube](https://www.youtube.com/@hacktivatenation) · [X](https://x.com/Hacktivate16708)

[![Knotz Raven Mayhem official game cover: nine stages, boss fights, S-ranks and Jackpot Alley](public/social-preview.png)](https://knotenvy.github.io/Knotz-Raven-Mayhem/)

| Stages | Loadout | Progression |
| :--- | :--- | :--- |
| 9 themed stages, a bonus round and boss encounters | 4 guns, 4 Assist Chips and 6 powerups | Stars, run grades, coins and permanent armory upgrades |

Runs and records are saved locally in the browser. No account required.

Built in Phaser and TypeScript, Raven Mayhem grew out of an early click-target prototype. Developer documentation follows.

## Current Game Loop

- Start from the animated arcade attract screen.
- Pick or unlock guns, Assist Chips, and permanent stat upgrades in the armory.
- Tune music, SFX, motion, and screen shake from Options.
- Enter a run and clear escalating raven stages with stage-clear interstitials between rounds.
- Shoot enemies, chain combos, collect powerups, and keep escaped ravens low for better stars.
- Boss stages introduce the Raven King as a high-health gate.
- Run reports award coins based on score, stage reached, accuracy, stars, boss kills, and drops, then point directly to useful armory actions.
- Coins persist in local storage and feed the next armory upgrade cycle.

## Stack

- Phaser 3 for the game canvas, scene flow, sprites, animation, camera shake, and effects.
- TypeScript for game data, save state, progression, and scene code.
- Vite for local development and static production builds.
- DOM overlays for the arcade landing page, HUD, stage-clear flow, pause menu, armory, records, options, credits, and run-report GUI.
- Procedural WebAudio cabinet music and sound effects layered with the original boom sample: a clock-scheduled drum/bass/arp/pad/lead sequencer per stage that adds layers as your combo climbs, noise-based weapon and impact SFX, stereo panning, reverb, and a compressor/limiter master bus.
- Boot-time art pipeline: rim-lit, color-coded raven variants with per-type silhouettes, and Canvas-painted multi-layer parallax backdrops for every stage.
- Graphics tiers (Auto / High / Balanced / Low). Desktop High adds a GPU cabinet-glass pass (threshold bloom, scanlines, chromatic kicks, grain) and denser effects; phones default to a tuned Balanced tier, and Auto steps down if the frame rate drops.

## Project Structure

```text
src/
  game/
    data/       # enemies, stages, weapons, upgrades, asset keys
    scenes/     # Boot, Attract, Gameplay
    systems/    # run state, progression, wave director
    save.ts     # localStorage save and reward handling
    types.ts    # public game data contracts
  ui/
    app.ts      # DOM overlay rendering
    events.ts   # scene/UI event bridge
  main.ts
  styles.css
public/assets/  # shipped raven, explosion, and boom audio assets
public/icons/   # release app icons used by the web manifest
```

## Commands

```bash
npm install
npm run dev
npm run balance:report
npm run typecheck
npm run build
npm run release:check
npm run release:smoke
npm run release:verify
```

The Vite config uses `base: './'`, so `dist/` can be deployed as static GitHub Pages output for the live project URL: <https://knotenvy.github.io/Knotz-Raven-Mayhem/>.

## Release Readiness

- Balance and economy constants live in `src/game/data/tuning.ts` so spawn overflow, player stats, powerup behavior, combo pacing, and reward payouts can be tuned without digging through scene code.
- Mobile and presentation constants live in `src/game/data/tuning.ts` for touch hit forgiveness, powerup collection radius, starfield density, and particle caps.
- `index.html` and `public/` now include the public release shell: canonical URL, title/description, Open Graph/Twitter cards, favicons, app icons, web manifest, robots file, sitemap, and social preview art.
- Final manual QA should use `DOCS/RELEASE-QA-CHECKLIST.md` after `npm run release:verify`.
- `npm run release:verify` runs the balance report, production build, `dist/` asset checks, release-shell checks, and an HTTP smoke test from the simulated GitHub Pages project path.
- `DOCS/BALANCE-NOTES.md` records the current economy baseline and the tuning entry points for manual playtest adjustments.
- `DOCS/DEPLOYMENT-RUNBOOK.md` documents the GitHub Actions CI and manual GitHub Pages deployment path.
- Current v1 release scope is local records and local progression only; online leaderboard and account features are deferred unless explicitly brought into scope.

## Controls

- Mouse / touch pointer: aim.
- Click / tap: fire, collect powerups, and interact with targets.
- Space or P: pause and resume, or continue from stage-clear screens.
- Esc: pause, or quit to menu while paused.

## Content Implemented

- 9 named stages with different spawn pools, palettes, speeds, rewards, and a Jackpot Alley bonus round.
- 11 enemy definitions including fast, golden, armored, mini, shield, splitter, dive, wraith, brute, and boss ravens.
- 4 guns: Quarter Pistol, Burst Rifle, Scattergun, and Arc Laser.
- 4 Assist Chips: Stock Cabinet, Turbo Capacitor, Threat Scanner, and Chaos Net. These are cabinet hardware purchases that tune recharge feel and target forgiveness while the live reticle still follows the equipped gun.
- 4 permanent upgrades: cooldown, combo window, grade buffer, and payout scaling.
- 6 powerups: slow-mo, multi-shot, score boost, grade shield, overdrive, and coin rush.
- Local records for high score, best stage, best run stars, best run grade, best combo, stage medals, lifetime kills, unlocked gear, and coins.
- Persistent options for music volume, SFX volume, screen shake, reduced motion, and graphics quality.
- Game feel: lock-on reticle, hit-stop on heavy impacts, falling raven corpses, feathers/embers/shards/coin showers, shield bubbles that shatter, left-edge escape warnings, a Raven King health bar with damage trail, and COMBO xN announcer banners.
- Procedural arcade audio with stage-aware music motifs, weapon-specific shots, enemy-specific hits, powerup cues, boss warning/defeat stings, stage clear, and run reports.
- Between-stage summaries with a dramatic grade reveal, stars, grade percentage, escapes, grade-adjusted rewards, combo highlights, retry-stage action, next-stage preview, bonus warnings, and new enemy warnings.
- Run report sequence with banked coins, total stars, average grade, and armory recommendations.
- Stage-specific procedural background set dressing for graveyard, boardwalk, tower, junkyard, carnival, Raven King's Nest, bonus alley, viaduct, and clocktower runs.

## Asset Direction

The original `raven.png`, `boom.png`, `boom.wav`, and `boom.mp3` are copied into `public/assets/` and used as the seed visual/audio set. Every other visual is generated from code at load time (`src/game/fx/`), and all music and SFX are synthesized. Display type uses the bundled SIL OFL fonts Bungee and Chakra Petch; their licenses ship in `public/licenses/`. The release shell also includes generated favicon/app-icon files and `public/social-preview.png` for link sharing. The current release candidate adds procedural stage set dressing in Phaser, cabinet-style HUD framing in CSS, stage-aware procedural music, and dedicated procedural event SFX. Future production asset work should add normalized sprite sheets, dedicated boss art, richer UI cabinet art, and optional recorded sound/music through the manifest/data layer instead of hardcoding filenames in scenes.

---

**Hacktivate Nation Studios** · [Games & devlogs](https://hacktivatenation.itch.io/) · [YouTube](https://www.youtube.com/@hacktivatenation) · [Build updates on X](https://x.com/Hacktivate16708)
