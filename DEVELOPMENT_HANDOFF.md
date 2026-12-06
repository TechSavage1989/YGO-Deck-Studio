# YGO Deck Studio Development Handoff

## Latest version

3.0.0-alpha.221-duelcore.1-rc265 (owner request: sign the app and make a full release; the first release whose YGODeckStudio.exe is Authenticode-signed through Azure Artifact Signing (Trusted Signing) from the publish button, see docs/releases/CHANGELOG_rc265.txt). rc264 (published 2026-11-17; owner report: rc263's Link Arrows did not line up with the arrows printed on the card; they are now centred on the printed arrows, the stat strip sits on the text box and the source badge on the name bar, see docs/releases/CHANGELOG_rc264.txt). rc263 (published 2026-11-17; owner request: Link Arrows on selection cards use the deck builder's arrow images and positions around the artwork square, see docs/releases/CHANGELOG_rc263.txt). rc262 (published 2026-11-17; owner requests: selection prompts show ATK/DEF, Level/Rank/Link, Scale and Link Arrows on each offered card, and a prompt widened for its cards is no longer capped at 300px, which cut off inspected cards; see docs/releases/CHANGELOG_rc262.txt). rc261 (published 2026-11-16; replay review: recorded duels replay, seek, save/open, checkpoint and branch correctly; fixed a stale decision loop recording into a rewound duel and the end-of-replay state, see docs/releases/CHANGELOG_rc261.txt). rc260 (published 2026-11-16; deck builder review: search scoring with typo tolerance, filters without choosing Card Type, clearer sort buttons, denser result grid, hidden shortcut hints; README screenshots recaptured, see docs/releases/CHANGELOG_rc260.txt). rc259 (published 2026-11-16; summons made by a card effect were silent because the summon sound was tied to the card showcase; every summon now plays the spellcast recording on its own, see docs/releases/CHANGELOG_rc259.txt). rc258 (published 2026-11-16; owner correction: spell casting is for activations, and every summon type uses the Normal Summon sound, see docs/releases/CHANGELOG_rc258.txt). rc257 (published 2026-11-16; owner's own sound assignments for Normal Summon, other summons, negation and Field Spell activation, see docs/releases/CHANGELOG_rc257.txt). rc256 (published 2026-11-16; owner request: Normal Summon uses a magical spell cast like the Xyz sound, and a card sent to the Graveyard uses the earth spell, see docs/releases/CHANGELOG_rc256.txt). rc255 (published 2026-11-16; each sound was checked against its action by measuring where its main event falls; six were reassigned or re-cut, see docs/releases/CHANGELOG_rc255.txt). rc254 (published 2026-11-16; battle, summon and effect sounds are now excerpts of Pixabay sound effects the owner chose and uploaded, see docs/releases/CHANGELOG_rc254.txt). rc253 (published 2026-11-16; owner request: the Deck shuffle is a recording of real cards and activation is a magical whoosh, see docs/releases/CHANGELOG_rc253.txt). rc252 (published 2026-11-16; owner request: detailed card-action effects drawn on a particle canvas, playFx in web/js/duel-core.js, and simpler sounds: a plain whoosh for phases, cards-only sounds for card moves, magic sounds for effects; see docs/releases/CHANGELOG_rc252.txt). rc251 (published 2026-11-16; duel sounds are now recorded clips mixed from CC0 recordings, after the owner judged the synthesized sets too basic; the clips live in web/js/app.js as globalThis.YGO_DUEL_SFX and the synthesized recipes remain as fallback, see docs/releases/CHANGELOG_rc251.txt). rc250 (published 2026-11-16; second pass on animations and sound after the owner judged rc247 not noticeably different; previews were rendered before shipping, see docs/releases/CHANGELOG_rc250.txt). rc249 (published 2026-11-16; owner feedback: Card Details closes on outside click, short effect hints resolved to card text, see docs/releases/CHANGELOG_rc249.txt; open owner feedback: the rc247 animations and sounds were judged not a visible or audible improvement and need a bolder second pass with previews). rc248 (published 2026-11-16; roadmap phase 6: importance-based pacing, see docs/releases/CHANGELOG_rc248.txt; this completes the six-phase roadmap). rc247 (published 2026-11-16 through the publish button; verified from the live feed; roadmap phases 4 and 5: battle and summon animations, layered synthesized sound set, see docs/releases/CHANGELOG_rc247.txt; remaining roadmap item is phase 6, importance-based pacing). rc246 (unpublished; roadmap phase 2: feature audit, update banner placement and background-error behaviour, see docs/releases/CHANGELOG_rc246.txt). rc245 (unpublished; roadmap phase 3: presentation of previously silent engine events and log wording, see docs/releases/CHANGELOG_rc245.txt). rc244 (unpublished unless tagged; build pipeline only: terser minification and patching of web/duel-core.css, see docs/releases/CHANGELOG_rc244.txt).

Previous published baseline: 3.0.0-alpha.221-duelcore.1-rc243 (published 2026-11-04; assets, manifest and checksums verified from the live feed, and the unchanged rc242 updater client found, downloaded and validated it). Before that: rc242 (published 2026-11-03; the published manifest, executable, archives and checksums were verified from the live feed and the unchanged rc241 updater client found, downloaded and validated it). Before that: rc241. The owner confirmed the rc240 desktop icon is fixed. Native Windows installation and restart are not inferred from icon confirmation.

## Source and repository state

Repository: https://github.com/TechSavage1989/YGO-Deck-Studio

Repository visibility: public. Git parent: bfdd322ea9babad795698f3262cf654451ba9727.

The complete published rc240 Source ZIP was verified against SHA-256 499e37e2a1b5a79b3243cef1177487c9ec89824ff9fba72aace983c9384040ea before continuing. RC241 uses the generic public executable name YGODeckStudio.exe for standalone releases, updater assets, and portable packages. The installed EXE path is preserved during updates so existing shortcuts continue to work. The owner-confirmed rc240 embedded icon remains unchanged.

The rc238 Download-button correction is retained. Available updates must not receive progress-only interaction restrictions. The existing real mouse regressions continue to load source and packaged native stylesheets at 823 and 1280 pixel viewport widths.

Use the complete versioned Source ZIP identified in docs/SOURCE_SNAPSHOT.md for recovered binary assets and unchanged dependencies. Published rc236, rc237, and rc238 artifacts remain unchanged.

## Architecture

The project still preserves the recovered rc189 native Go application core because its original native source is unavailable. Browser assets are rebuilt into that verified binary with tools/patch_embedded_web.py.

RC236 adds a new source-controlled Windows launcher around the recovered core. The launcher:

- uses a stable launch path and filename
- extracts the current core to per-user Local AppData
- hosts a loopback-only update service while the app is running
- checks the repository's GitHub Releases feed
- uses ETags and cached release results
- honors Retry-After and GitHub rate-limit reset headers
- validates download URL hosts, SHA-256, size, PE architecture, app identity, and version
- retains only one rollback backup
- stages replacement on the target filesystem
- restarts only after explicit user action
- waits for the new browser UI to report healthy and rolls back if it does not

The existing browser application owns update scheduling and presentation. It checks at startup, every five minutes while active and online, and after focus/visibility return when the last check is at least two minutes old.

## Release/update feed contract

Repository owner/name: TechSavage1989/YGO-Deck-Studio

Release collection: GitHub Releases API for the repository. Draft releases are ignored. Pre-release releases are supported.

Every application release intended for auto-update must contain:

1. update-manifest.json
2. the YGODeckStudio.exe Windows executable named by asset_name in the manifest
3. checksums and normal release assets

Manifest app_id must equal com.techsavage1989.ygo-deck-studio.

The launcher does not use GitHub credentials or embedded tokens. Public release downloads are unauthenticated and therefore subject to shared-IP API limits.

## Stable executable and application data

Stable public executable filename: YGODeckStudio.exe

The standalone asset, updater manifest asset_name, and portable EXE use YGODeckStudio.exe. Release tags and ZIP filenames retain the version for archive identification.

The updater always replaces and restarts the actual launcher path returned by Windows. This preserves existing shortcuts, including installations using the old YGO Deck Studio 3.exe name, versioned filenames, or a user-chosen filename. Do not rename an existing target during installation or derive it from the downloaded asset basename. New installations should use the generic name in a permanent writable folder.

Windows data root:

%LOCALAPPDATA%\YGO Deck Studio 3\

Updater state:

%LOCALAPPDATA%\YGO Deck Studio 3\Updater\

Current extracted core:

%LOCALAPPDATA%\YGO Deck Studio 3\App\<version>\YGODeckStudioCore.exe

Existing deck/app settings remain owned by the recovered application and are not moved or deleted by the launcher.

## Build commands

Release build (quick core gate, the default):

py -3 scripts\build_release.py --out dist

Every regression test (what the nightly workflow runs):

py -3 scripts\build_release.py --tests full --out dist

The release builder:

1. verifies and patches the rc189 native baseline with current web assets
2. writes the generated core payload for the launcher
3. runs JavaScript syntax checks
4. runs updater Go tests
5. runs the core regressions (or all of them with --tests full), plus any test file named in YGO_EXTRA_TESTS
6. cross-builds the Windows amd64 launcher with the checked-in icon resource object and validates all linked icon images
7. validates the built candidate through the updater's download/identity path
8. creates standalone, portable, source, update manifest, and checksum artifacts

## Test tiers (owner, 2026-12-06)

The owner wants quicker releases with fewer tests. Releases, pull requests and pushes run only the core set in CORE_TESTS of scripts/build_release.py (signing hook, update timers, update banner clicks, duel review and embedded-slot fit, Practice Dummy decisions, deck search), plus JavaScript syntax checks, the updater Go tests, the built-candidate validation, and any tests/*.py file the change itself touched (the workflow passes them in YGO_EXTRA_TESTS). Signing, the icon check, the manifest, checksums and the immutable-release guards are unchanged.

The full suite below and the complete Source ZIP rebuild (scripts/check_source_package.py) run in .github/workflows/nightly-full-tests.yml at 07:00 UTC, skipped when main has not changed since the last passing night, and can be started by hand from Actions. A nightly failure does not block a release; fix it in the next change.

Full suite (FULL_TESTS):

- tests/test_rc262_choice_cards.py
- tests/test_rc261_replay.py
- tests/test_rc260_deck_search.py
- tests/test_rc257_owner_sound_map.py
- tests/test_rc253_shuffle_activation_sfx.py
- tests/test_rc252_particle_fx.py
- tests/test_rc251_recorded_sfx.py
- tests/test_rc249_effect_labels.py
- tests/test_rc248_pacing.py
- tests/test_rc247_battle_fx_sound.py
- tests/test_rc245_event_presentation.py
- tests/test_rc244_minified_embed.py
- tests/test_rc243_duel_review.py
- tests/test_rc242_practice_dummy_decisions.py
- tests/test_rc236_update_client_timers.py
- tests/test_rc238_update_banner_clicks.py
- tests/test_rc235_named_identity_legality_explanations.py
- tests/test_rc234_shared_extra_monster_zones.py
- tests/test_rc233_xyz_material_and_final_chain.py
- tests/test_rc232_visual_log_click_routing.py
- tests/test_rc230_exact_material_autosubmit.py
- launcher/updater Go tests, including ETag, throttling, version comparison, candidate validation, and wrong-identity rejection

## Launcher icon build

launcher/rsrc_windows_amd64.syso contains the original seven application icon images, from 16 through 256 pixels. Go links this Windows amd64 object at compilation. The source icon is web/assets/app_icon.ico. tools/generate_windows_icon.py regenerates the object with github.com/akavel/rsrc pinned to v0.10.2, preserving image bytes and normalizing zero-plane ICO metadata to one plane for Windows group descriptors. Ordinary builds do not download this tool.

tools/validate_windows_icon.py reads the finished launcher PE resource tree and verifies the primary group, metadata, and every icon image against the source ICO. The release builder runs this check even with --skip-tests. This check rejects the published rc239 launcher because it has no resource directory. The recovered original baseline provides an independent positive check. Never modify the completed EXE to insert an icon.

## Native validation status

RC241 is built as a Windows amd64 GUI PE. The release build runs JavaScript syntax checks, Go updater tests, real mouse interactions against source and packaged CSS, focused duel regressions, linked icon resource validation, and validation of the generated candidate. The version comparison tests include the exact rc240 to rc241 transition. Portable ZIP CRC and launcher byte identity are checked during packaging. See docs/validation/DUELCORE_VALIDATION_alpha221_duelcore1_rc241.txt for the recorded results.

This Linux environment cannot execute the native Windows GUI or confirm running-launcher replacement, Windows restart, visible-window health confirmation, shortcuts, or rollback. Those checks remain pending the owner's Windows test.

The repository workflow can run source checks without the recovered baseline. A tag workflow cannot build release artifacts unless that verified baseline is supplied. Publication of validated local artifacts is separate from hosted build status.

## Security limitations

The updater validates trusted HTTPS GitHub hosts and expected SHA-256 hashes. Since rc265, releases published with the publish button have an Authenticode-signed YGODeckStudio.exe (Azure Artifact Signing, certificate profile jpaull-codesign on account networktoolkit-signing, reached from GitHub Actions through the github-codesign app's federated credential ygo-deck-studio-main, so no secret is stored; the repository secrets AZURE_CLIENT_ID and AZURE_TENANT_ID hold only identifiers). The updater itself still validates by SHA-256 and size, not by signature. The embedded core is not signed. rc264 and earlier are unsigned.

The update helper is copied to per-user application data only for an explicit install operation and exits after replacement/health verification. No unattended worker or persistent background service is installed.

## Known release-state limitation at handoff

RC240 is published. Its six uploaded assets matched the prepared sizes and server SHA-256 digests. The unchanged rc239 updater client discovered and downloaded rc240, including candidate integrity/identity/version validation, an HTTP 304 cache check, and an installed-rc240 up-to-date check. The owner confirmed the desktop icon is fixed.

RC241 uses tag v3.0.0-alpha.221-duelcore.1-rc241. Publish the generic YGODeckStudio.exe asset and its matching manifest with the portable/source ZIPs, validation report, and checksums. After publication, verify all six server asset digests and run the unchanged rc240 updater client against the public feed to confirm that it accepts and downloads the generic asset name.

Owner test from rc240: save work and end active duels, use Check for Updates, select Download, then Install and restart. Press F1 and confirm rc241. Launch the app again through the same desktop shortcut. Existing installed filenames should remain unchanged; new standalone and portable packages use YGODeckStudio.exe.

For affected rc236/rc237 builds, Tab/Enter can activate Download once despite the old mouse-only CSS defect; alternatively use the latest portable package for manual launcher replacement. Do not infer Windows replacement or rollback success from feed/download tests.

## Initial public source import

The original initial Git import contained launcher/updater source, tests, build scripts, documentation, workflow, and baseline digest. Browser entry points and focused browser tests are added for rc237. The complete recovered tree, including unchanged browser dependencies, artwork, and the original rc189 executable, is included in the versioned Source ZIP.

The native baseline remains excluded from Git by .gitignore. Validate base/BASELINE_SHA256.txt before use. Do not replace it with an unverified executable.

## Git import completeness

The current Git branch is authoritative for project ownership, versions, changed browser entry points, launcher/updater, and handoff documentation. The complete release Source ZIP is authoritative for the recovered-source tree as a whole. Use its release checksums; do not reconstruct missing files from guesses or older packages.

Python browser test dependencies are listed in requirements-dev.txt. Install them and run python -m playwright install chromium before building. The focused tests use Playwright's installed Chromium instead of a fixed Linux-only browser path.

For an existing Chromium installation, set YGO_CHROMIUM_EXECUTABLE to its full executable path before running the build or focused browser tests.

## Repository organization — 2026-10-26

Documentation and historical build wrappers are grouped under docs/ and scripts/history/ where applicable. Current source architecture and release artifact names are preserved. `scripts/check_layout.py` enforces the root contract in CI and build/package entry points, including extracted source archives. This is organization-only: no application version, updater behavior, media safety policy, published tag or release asset changes.

## Repository spelling correction — 2026-10-27

The owner renamed `TechSavage1989/YDO-Deck-Studio` to `TechSavage1989/YGO-Deck-Studio`. Repository ID `1432770484`, public visibility, existing history, and all six releases/36 assets were retained. Release IDs and asset IDs, filenames, sizes, and SHA-256 digests matched the pre-rename inventory. RC241 remains the current published version; no new tag or release was created for this correction.

Current README, build workflow, Go module/imports, launcher feed setting, and maintained handoff references use the corrected name. Historical validation records and published Source ZIPs retain their original URLs intentionally. Do not rewrite published release artifacts. Existing local clones can use `git remote set-url origin https://github.com/TechSavage1989/YGO-Deck-Studio.git`.

Installed launchers still use `YDO-Deck-Studio`. The existing rc240/rc241 updater implementation was tested unchanged with that legacy name against the live service: the release API returned a 301 to `/repositories/1432770484/releases`, the client found rc241, downloaded and validated its executable, reused the ETag through a 304 response, and reported an installed rc241 as up to date. The canonical name also passed feed/cache checks. The old manifest and executable download URLs still redirected successfully; downloaded bytes matched the published hashes. No redirect-host checks were weakened. Regression tests cover both repository names, redirected manifests, ETag caching, and rejection of unsafe redirect hosts.

[GitHub documents repository redirects](https://docs.github.com/en/repositories/creating-and-managing-repositories/renaming-a-repository). **Never recreate a repository under the old `YDO-Deck-Studio` name:** doing so would break the redirects used by installed applications. A new application build is not needed solely for the rename.

Local validation passed: repository layout, JavaScript syntax, all updater Go tests (including the existing rc241 executable candidate), `go vet`, and the live feed/download checks above. Local Chromium regression launch was blocked by the execution sandbox, so those browser checks remain for hosted CI. Native Windows installation, restart, shortcut behavior, and rollback were not exercised by this rename verification.

## Practice Dummy decision fixes — 2026-11-03 (rc242)

The Practice Dummy was exercised end to end against the real OCGCore engine (ocgcore-wasm, Project Ignis cards.cdb and CardScripts) in headless Chromium with scripted Player responses. Five defects were fixed in web/js/duel-core.js: unmapped CHAINING.triggering_controller (wrong chain attribution and threat assessment whenever the Dummy opened the duel), "any trigger in the window" disabling every response rule (self-negation, stacked interruptions), board-blind activations (Dark Hole into its own board, Mystical Space Typhoon on its own set card), no recognition of opponent summons/attacks as response events, and cost-style selections choosing the Dummy's best card. The field refresh no longer requests OcgQueryFlags.TYPE, which no ocgcore-wasm build parses and which truncated every later field of each card query. Casual/Competitive/Expert action caps are now difficulty based. tests/test_rc242_practice_dummy_decisions.py guards the new rules. The embedded slot for duel-core.js (798,551 bytes after the patcher's stripping) is nearly full; sixteen unreferenced methods were removed to fit, and AGENTS.md records how to measure the budget before committing.

Not performed here: native Windows build and packaging (no recovered baseline in the environment), tests/test_rc238_update_banner_clicks.py (needs the packaged core), owner playtesting of the Dummy feel at each difficulty.

## Duel core and Practice Dummy review — 2026-11-03 (rc243)

The duel controller, the Best-of-3 match flow and the Dummy decision functions were reviewed against the Rules Engine contract and exercised with a 24-duel headless campaign (vanilla, Blue-Eyes, Salamangreat and Traptrix lists; Casual, Competitive and Expert; Dummy first and second; passive and mirrored Player). Fixed: the Player's optional-chain auto-pass swallowed event windows such as the Damage Step of the Player's own attack; the Dummy toggled battle positions every Main Phase 2 and flipped walls; LP-cost prompts were always accepted; weak attackers rammed set monsters. tools/patch_embedded_web.py now compacts whitespace on literal-free JavaScript lines so the review fixes fit the duel-core.js slot with about 1.5 KB to spare; tests/test_rc243_duel_review.py guards the compactor and the fixes. Rules legality remains the engine's: every Dummy response is still validated by OCGCore, and the campaign recorded no RETRY.

Not performed here: native Windows build, packaging and owner playtesting.

## Minified embed and improvement roadmap — 2026-11-16 (rc244)

The release build now needs Node.js with npx: tools/patch_embedded_web.py minifies app.js and duel-core.js with a pinned terser (local names only) and also patches web/duel-core.css. This is phase 1 of an owner-approved plan: (1) make room and fix the pipeline, (2) test every feature of the deck builder and Test Duel headlessly, (3) present the engine events that are currently silent (coin, dice, counters, equips, control changes, missed timing) and fix log wording, (4) battle and action animations, (5) layered synthesized sound, (6) importance-based pacing. Synthesized audio only; no recorded samples.


## Publish button — 2026-11-16

The Build and Release workflow accepts a manual run (workflow_dispatch) on main that builds and publishes the version in launcher/version.go, creating the tag itself. Since 2026-11-17 each published build is a full release marked Latest (previously prereleases); Mark Latest Release re-promotes an older one. Tag pushes still work. Both paths now check the built manifest against the tag before publishing. No application change and no version bump.

## README showcase layout — 2026-12-06

The README moved to the shared showcase layout (docs/REPOSITORY_STANDARDS.md section 1) on Dec 6 2026: logo at docs/images/logo.png (converted from web/assets/app_icon.ico), badges, feature tiles, a 2x2 screenshot table with the other four screenshots in a collapsible block, and a Download table of the real asset names. Docs-only; no version bump.
