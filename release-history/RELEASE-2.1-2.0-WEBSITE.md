# Pro 2.1 / Standalone 2.0 — English website preparation

Branch: `feature/website-pro-2-1-en`, isolated worktree based on `origin/main` at `2ad5c81`. This branch includes the approved English layout and thirteen localized editions. App Store Pro 2.1 (77) was submitted separately and displayed Waiting for Review. Standalone remains at 2.0.

## Customer-facing changes

- Update the compact hero release link and the single current-release spotlight after product choice. Lead with adaptive Duo layouts, the refined iPhone flow and recorded-point replay.
- Add a permanent Duo feature gallery with Matches, Calendar, Rivalries, Stats and Time Machine. Use actual captures; do not simulate a hardware fold or invent match data.
- Add Pro 2.1 before Pro 2.0 in Product Updates. Preserve historical release descriptions and images; only reclassify the 2.0 heading from latest to previous.
- Refresh the current English iPhone screenshots where an exact new capture is available. Keep older illustrations of unchanged features and all historical media.
- Keep the existing Watch live-score and Watch replay videos with their permanent feature explanations rather than removing them with the previous spotlight.

## Media

Two App Store preview recordings show the Duo overview and Time Machine on the unfolded display. Static posters, native controls, captions, text descriptions, direct MP4 fallbacks and `preload="none"` are retained. No autoplay. On iOS the existing native media-document link remains the playback path.

Responsive WebP derivatives come from the original Pro 2.1 listing screenshots, without UI retouching. `docs/assets/release-2-1-en/provenance.json` records source names and hashes. Demonstration data is identified as such; manual results do not imply recorded points or workouts.

## Approval boundaries

All thirteen translations follow the approved English layout and use the shared Duo recordings with localized captions.

## Validation

Native-video, section-menu and back-to-top checks passed; all 21 existing Python website regression tests passed. Additional English static/link/history preservation checks and responsive/media review are recorded with the local review artifacts. Browser device emulation is not a physical iPhone Safari acceptance check.
