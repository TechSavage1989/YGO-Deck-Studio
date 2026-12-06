# YGO Deck Studio - Read First

## Current baseline

The current development baseline is 3.0.0-alpha.221-duelcore.1-rc265.

This project is a recovered-source continuation. The original native Go source for the rc189 application shell was not available. The current browser entry points, launcher/updater, tests, and release handoff are maintained in Git. The complete recovered-source tree, including web dependencies, artwork, and the verified rc189 native baseline, is distributed in the versioned Source ZIP identified in docs/SOURCE_SNAPSHOT.md. Use that complete snapshot together with newer confirmed Git changes; do not reconstruct missing files from older revisions. tools/patch_embedded_web.py patches the maintained browser assets into the verified rc189 native baseline before the launcher embeds that core executable.

Do not replace the recovered native baseline or reconstruct duel-engine behavior unless the project owner explicitly requests it.

## Repository and release feed

Repository: https://github.com/TechSavage1989/YGO-Deck-Studio

Expected release feed: GitHub Releases from the same repository.

App identity: com.techsavage1989.ygo-deck-studio

Stable public executable filename: YGODeckStudio.exe

Do not change repository visibility, publish source, create credentials, embed tokens, overwrite a published release, or change release ownership without explicit owner approval.

## Versioning

Increment the release candidate consistently in:

- launcher/version.go
- tools/patch_embedded_web.py
- web/index.html
- web/js/app.js
- web/js/duel-core.js
- release changelog and validation filenames

Published tags use v followed by the complete application version. Never reuse an existing tag or overwrite its release assets.

Publishing: use the publish button (GitHub -> Actions -> Build and Release -> Run workflow on main, type "publish"). The button builds main, signs YGODeckStudio.exe, and creates the tag and release named by launcher/version.go; it refuses if that tag already exists. Since rc265 a pushed version tag fails on purpose, because Azure trusts sign-ins only from main and a release must be signed. The workflow also refuses a release whose built manifest does not match the tag, so a tag placed on the wrong commit cannot publish a mislabeled release. Claude cloud sessions cannot push tags or create releases through their git proxy; the button is how to publish without a local git client. Every build is published as a full release and marked Latest (owner request, 2026-11-17; rc261 and earlier were published as prereleases). To make an older release Latest again, use Actions -> Mark Latest Release -> Run workflow with its tag; it changes only the prerelease and Latest flags, never assets. The in-app updater ignores the prerelease flag (it skips only drafts and compares version numbers), so neither changes what the app offers.

## Build

Primary build command:

Windows:
py -3 scripts\build_release.py --out dist

Linux/macOS development environments with Go and Python:
python3 scripts/build_release.py --out dist

The build produces a standalone Windows executable named YGODeckStudio.exe, a portable ZIP containing the stable launch filename, source ZIP, update-manifest.json, validation report when present, and SHA-256 manifest.

The Windows launcher must link launcher/rsrc_windows_amd64.syso. The checked-in object contains the original application icon and is verified against web/assets/app_icon.ico in the finished executable during every release build. Run python tools/generate_windows_icon.py to regenerate it after an icon change. Never patch the completed launcher to add icons.

## Tests

Run at minimum:

- node --check web/js/app.js
- node --check web/js/duel-core.js
- go test ./launcher/updater
- python tests/test_rc236_update_client_timers.py
- python tests/test_rc238_update_banner_clicks.py (loads source and packaged stylesheets; real mouse clicks only)
- current targeted duel-selection, Xyz-material, shared-EMZ, visual-log, and named-identity regressions

Release gate (owner, 2026-12-06: quicker releases, fewer tests): the release builder runs only the core set in CORE_TESTS of scripts/build_release.py, plus any tests/*.py file the change touched (the workflow passes them in YGO_EXTRA_TESTS). The full suite (`--tests full`) and the Source ZIP rebuild run nightly in .github/workflows/nightly-full-tests.yml, not before each release. When a new feature becomes a main feature, add its test to CORE_TESTS; otherwise add new tests to FULL_TESTS only. Never drop signing, the icon check, manifest/checksum generation or the release guards to save time.

## Update architecture

The stable launcher embeds the current recovered native core and starts it from per-user application storage. The browser UI discovers the launcher's loopback update service and performs scheduling/UI only. The launcher performs GitHub release queries, ETag/backoff handling, download validation, staging, replacement, health confirmation, and rollback.

Automatic checks occur at startup, every five minutes while active/online, and on focus/visibility return after two minutes. Automatic download/install/restart is prohibited.

Update release requirements:

- update-manifest.json asset
- YGODeckStudio.exe launcher asset named by update-manifest.json
- matching SHA-256 and file size in the manifest
- GitHub Release tag matching the manifest tag

A matching hash is integrity validation, not publisher code signing.

Code signing hook: scripts/build_release.py calls tools/sign_windows.py on YGODeckStudio.exe right after `go build`, before the icon check, updater candidate tests, manifest hash and portable ZIP, so the manifest's SHA-256 and size describe the signed file. It runs YGO_SIGN_COMMAND (with {file} for the path) from the environment and verifies a certificate table exists afterwards; without it the build stays unsigned, and YGO_REQUIRE_SIGNING=1 makes that an error. Never commit certificates, keys or tokens; signing credentials belong in repository secrets. The embedded core is not signed (it is extracted to per-user storage without a download mark). tests/test_code_signing_hook.py covers the hook.

Signing setup (rc265): Azure Artifact Signing account networktoolkit-signing (endpoint eus.codesigning.azure.net, certificate profile jpaull-codesign, owner's subscription), shared with the owner's other apps. The release workflow signs in with azure/login through OIDC as the Entra app github-codesign, which holds the Artifact Signing Certificate Profile Signer role on the account and a federated credential named ygo-deck-studio-main with subject repo:TechSavage1989@44094233/YGO-Deck-Studio@1432770484:ref:refs/heads/main. Repository secrets AZURE_CLIENT_ID and AZURE_TENANT_ID hold only identifiers; there is no client secret. The workflow then fetches an access token and runs jsign 7.1 from Maven Central, pinned by SHA-1, with RFC 3161 timestamping. Signing runs only for the publish button (workflow_dispatch on main). Pull request and push builds stay unsigned.

The public standalone asset, manifest asset_name, and portable EXE must all use YGODeckStudio.exe, without any release or version suffix. Versioned archive/tag names remain supported. The installer must continue replacing and restarting the actual running launcher path. Preserve existing custom or legacy executable paths so current shortcuts remain valid; never derive the installed target name from the release asset name.

## Data locations

Launcher/updater data on Windows:

%LOCALAPPDATA%\YGO Deck Studio 3\

Important subfolders:

- App - extracted current core payload
- Updater - ETag/cache state, downloads, helper, health markers, last result, and one rollback backup
- Logs - reserved launcher/update diagnostics

Do not persist updater downloads, caches, staging files, or settings beside the portable executable. Temporary same-volume replacement files may exist beside the executable only during an install and must be cleaned after the helper exits.

## Preservation rules

Preserve working deck editor, duel simulator, settings, visual design, rules integration, visual Duel Log, attack effects/audio, Direct Hand/Field selection, Xyz-material handling, shared Extra Monster Zone mapping, and existing user data unless a requested change requires otherwise.

OCGCore remains authoritative for duel legality. UI work must not silently override engine candidate lists or rules decisions.

Practice Dummy gotchas (rc242):

- Every player-bearing field in a core message must be mapped from core to logical numbering in mapCoreMessageValue; CHAINING.triggering_controller was missed until rc242 and silently flipped the Dummy's threat assessment whenever the Dummy went first.
- Do not request OcgQueryFlags.TYPE in card queries. No published ocgcore-wasm build parses it, and an unparsed entry desynchronizes every later field of that query. tests/test_rc242_practice_dummy_decisions.py guards the refresh flag set.
- Dummy decision rules live in the dummy* methods at the end of web/js/duel-core.js. Keep "trigger" (a card's own When/If-this-card effect) distinct from event-activated Traps; only the former skips the response assessment.
- Embedded-slot size cap: tools/patch_embedded_web.py can only write each browser asset into the slot the rc189 executable allocated for it (web/js/duel-core.js: 798,551 bytes, web/js/app.js: 463,846, web/styles.css: 586,884, web/index.html: 97,860) after processing. Since rc244 the JavaScript is minified with terser (pinned in tools/patch_embedded_web.py, run through npx; local names only, class and property names kept), which leaves roughly 140 KB of room in each JavaScript slot; without npx the patcher falls back to whitespace compaction and the files may not fit. web/duel-core.css (slot 361,955) is patched since rc244 too; before that, edits to it never shipped. CI fails at "Prepare verified recovered source" when a file no longer fits. Measure before committing JavaScript changes: `python -c "import sys;sys.path.insert(0,'tools');import patch_embedded_web as pw;from pathlib import Path;print(len(pw.replacement_bytes(Path('web/js/duel-core.js'),'web/js/duel-core.js')))"`. rc242 freed room by deleting methods nothing referenced; comments are free, code is not. tests/test_rc243_duel_review.py asserts both JavaScript files still fit.
- Duel sounds are recorded clips since rc251: about 40 short Ogg Opus clips (mono, 20 kbit/s, at most 1.8 s), base64, split between globalThis.YGO_DUEL_SFX at the end of web/js/app.js and DUEL_SFX_LONG at the end of web/js/duel-core.js so both embedded slots keep headroom (about 97 KB left in app.js and 68 KB in duel-core.js; measure before adding clips) and decoded once by preloadSoundSamples in duel-core.js. playSound and the attack sound play the clip for a kind when it is decoded and otherwise fall back to the synthesized recipe, so every clip key must also be a recipe kind, an attack clip (attack, atkbeast, atkmagic, atkfire) or shuffle (rc253: playDeckShuffleSound waits for that clip because the shuffle is often the first sound of a duel; the older data-URI shuffle is only the fallback). Card-handling and a few remaining clips are mixed with ffmpeg from CC0 recordings (sources credited in docs/LEGAL_NOTICE.txt); the owner rejected two synthesized sets as too basic, so do not go back to tones, and send the owner an audio preview before changing the set. Use only CC0 or similarly unrestricted recordings and credit them. tests/test_rc251_recorded_sfx.py decodes every clip in a real browser. The fallback recipes: sounds are synthesized from the recipe table in soundRecipes() (tones and filtered noise bursts, rendered by renderSoundRecipe through a shared compressor and generated reverb; gains are absolute, roughly 0.1 to 0.7 per layer, because the rc247 set at 0.03 to 0.06 was close to inaudible). Judge loudness and length by rendering recipes through an OfflineAudioContext, and effects by capturing frames from the live app, before shipping; the owner cannot be the first to find out. Two older data-URI clips (deck shuffle, default attack) remain in duel-core.css. Add a sound by adding a recipe, a category in soundCategoryForKind and, for a new category, a row in soundEffectDefinitions; tests/test_rc247_battle_fx_sound.py fails if a recipe is silent or uncategorized. Board effects that must overlay the field are appended to document.body with position:fixed (the duel root is a fixed layer, not a top-layer dialog).
- Card-action effects (rc252) are drawn by playFx(name,x,y,options) in web/js/duel-core.js on one fixed full-window canvas (.duel-fx-canvas) with additive blending; the canvas exists only while particles are alive. Effects: summon, special, fusion, synchro, xyz, link, ritual, activate (colour by card type), negated, disabled, destroyed, togy, banished, tohand, todeck, targeted, statup, statdown, unaffected, impact. They are triggered from playSummonRing, playActivationPulse, playBattleDestruction, playAttackLunge, playMoveAnimation (through fxForMove: a card leaving for the Graveyard, banished pile, hand or Deck) and the affected-card outcome popup. They are original designs in the style players expect from current card-game simulators, not copies of another game's assets. Sizes scale with the card rectangle and counts with the battle effect intensity; nothing plays with animations off, during replay seek, or under prefers-reduced-motion. Render a frame-by-frame preview (stub requestAnimationFrame, step fxTick, screenshot) and send it to the owner before changing the look. Owner-chosen sounds (rc254): the owner uploaded 31 Pixabay sound effects they like (magical whooshes, spell casts and impacts, sword slices and clashes, explosions) and most battle, summon and effect clips are now 2-second excerpts of those files, one recording per action rather than layered mixes; the mapping is in docs/releases/CHANGELOG_rc254.txt. They are under the Pixabay Content License (use inside the app is allowed, standalone redistribution is not), so do not commit the source files; pixabay.com is behind a bot check this environment cannot pass, so new ones must be uploaded by the owner. Clips are 18 kbit/s and split by size between the two tables (largest into DUEL_SFX_LONG up to about 49 KB of base64) to keep more than 50 KB free in each JavaScript slot. When cutting a clip, measure where the recording's main event is (envelope peak) before trimming: rc254 cut the Synchro spell cast before its climax at two seconds, fixed in rc255. Match character to action: bright and airy for LP gain and stat increases, pitched down for decreases, instant hits for impacts and damage, swells for casts and summons, explosions for destruction and results; an Equip is not always a weapon, so it uses a spell cast, not a sword. Owner's explicit assignments (rc258, by Pixabay file name; do not change without the owner asking): spellcast-46164 = every summon (Normal, Special, Fusion, Synchro, Xyz, Link, Ritual; one stored clip under summon, aliased in playSoundSample), the recording alone with no card layer, and played for every summon animation: until rc259 the sound was gated on the card showcase, so a summon made by a card effect, which has no showcase, was silent); spell-casting-229208 = activating a Spell, Trap or effect; magical-rock-spell-190273 = activating a Field Spell (sound kind fieldspell, chosen in summonPresentationKind from the card's Spell type and Field race); earth-spell-393923 = sent to the Graveyard; magic-surprise-145912 = negated. In rc257 "spell-casting for most" was misread as most summons; the owner meant most activations. Owner sound preferences (rc252): no bells, chimes, dings or gongs anywhere; dramatic and realistic sounds that fit warrior, magic and dragon battles (magical blasts, explosions, thunder, roars, blades) and match the action; phase change is a plain whoosh; card moves (draw, set, return, discard, material) use only card-handling recordings, except that since rc256 the owner wants a magical spell cast for Normal Summons (they like the Xyz rock-spell sound and asked for something similar) and the earth spell for a card sent to the Graveyard; activation of a Spell, Trap or effect is a clearly magical whoosh, not a blast and with no wobbling or warbling tone (the owner disliked a "woowoowoo" opening), and the Deck shuffle is a fast riffle of real cards (rc253); magic recordings are for effects (activation, chain, targeting, negation, stat changes, Special and Extra Deck Summons). tests/test_rc252_particle_fx.py runs every effect.
- Deck builder search (rc260): web/js/core.js belongs to the recovered baseline and is not patched into the executable, so changes to search live in web/js/app.js. deckSearchScore replaces core's cardSearchScore (word-boundary and punctuation-insensitive matching; single-character tokens such as the "d d d" of "D/D/D" never match on their own; a typo-tolerant second pass runs only when the strict pass finds nothing), searchEffectTags corrects the baseline effect tagger (PSY-Framegear monsters are hand traps), and searchFilterContext().stats lets Attribute, Type, Level and ATK/DEF apply while Card Type is Any. The search grid is sized by rules on `#searchResults.search-results.priority-layout-v4.grid-view`; an override needs that full selector or it loses on specificity. README screenshots use a fictional 18-card "Lanternwing" sample set with generated placeholder artwork at 1440 by 900; no capture script or sample data is kept in the repository, so recreate a fictional set to recapture. tests/test_rc260_deck_search.py covers the scoring.
- Replay (rc261): a replay is the seed, both decks, the first player and every decision; playback and seeking re-run the engine from the start (seeking backwards restarts the duel), so anything that awaits inside processLoop must re-check loopSerial against processLoopSerial before recording or answering. Until rc261 the check after the player's answer was missing, and an answer left over from before a live-history seek was recorded into the rewound duel, producing a replay that later failed with "Replay divergence". Replay was verified by recording full engine duels headlessly, capturing turn, phase, LP and per-zone card counts at every decision, and comparing after full playback, forward and backward seeks, step, save/open through JSON text, checkpoint resume and a live-history branch; the branched recording must itself replay to the same result.
- Selection prompts (rc262): appendChoiceCardStats adds ATK/DEF (live values when the card is on the field), Level/Rank or Link rating, Pendulum Scale and Link Arrows (the deck builder's red arrow images and LINK_ARROW_COMPOSITE_ROTATIONS, centred on the arrows printed on the card frame: measured on official Link card images as percentages of the whole card, top 49.9%/16.8%, bottom 49.9%/71.8%, left 9.9%/44.4%, right 90.2%/44.4%, corners 11.2% or 88.9% by 17.8% or 70.8%, edge arrow 9.5% and corner 7% of card width. rc263 reused the deck builder's offsets, which belong to its padded image box, and missed by several percent; the owner noticed. Judge alignment against a real card image, not against another overlay. Prompt card-image rules stretch any img to the card and force the card aspect ratio, so the arrow rules need !important and aspect-ratio:auto. The stat strip sits on the text box at 74.5% and the source badge moves to the name bar) to every tile built by actionCard and to inspected-card tiles, from the engine's cardData so it works for every card; text sizes use container query units so the strip wraps on small cards. syncSelectionPromptSizing sets the prompt's inline width and max-width together: a stylesheet rule caps some prompts at min(300px, 100% - 20px), and on wide screens that cut off the third inspected card. To check a prompt layout without playing to it, start a duel headlessly and replace the first player prompt with a synthetic SELECT_CARD message plus a recentRevealBatch, then measure the tiles.
- A headless end-to-end Dummy duel can be driven with the real engine (ocgcore-wasm from npm, Project Ignis cards.cdb and CardScripts) by serving web/ plus the /api/duel-engine endpoints and calling the controller's start() with a fixedSetup; see docs/validation/DUELCORE_VALIDATION_alpha221_duelcore1_rc242.txt for the procedure used.

## Repository layout contract

Keep the root limited to the entries in `scripts/check_layout.py`. Put implementation in the existing source directories, tests in `tests/`, automation in `scripts/` or `tools/`, and longer documentation/evidence in `docs/`. Do not add generated builds, logs, dependency trees, or versioned notes to the root. Any deliberate layout change must update the guard, all build/test/package path consumers, and this handoff in the same change. Run `python scripts/check_layout.py` before committing; CI and packaging enforce it. Preserve public executable/DLL/archive names and update endpoints.

## Repository standards (all contributors and AI tools)

This repository follows the shared TechSavage1989 standard in [`docs/REPOSITORY_STANDARDS.md`](docs/REPOSITORY_STANDARDS.md), the same file in every app repository. Read it before changing anything. In short:

- **README:** centered header (real icon, one `<h1>`, tagline, quick links Download · Get started · Features · Screenshots · Updates · Development, hero image), then the standard section order. Update it in the same pull request as any user-visible change.
- **Screenshots:** real captures with fictional data in `docs/images/` (`hero.png` + kebab-case names). Recapture any screenshot a UI change makes stale, in the same pull request.
- **Layout:** compact root; respect the root allowlist and checks above. Never commit build output, binaries, archives, logs, caches or secrets.
- **Branches:** short-lived `feat/` `fix/` `docs/` `chore/` `release/` branches, one focused change per pull request, merge only on green checks, delete the branch after merging.
- **Instructions:** this file is the single source of project rules for every tool; `CLAUDE.md` imports it. Add new rules and gotchas here.

Where this file's project-specific rules differ from the shared standard, this file wins; an enforced check script wins over both.
