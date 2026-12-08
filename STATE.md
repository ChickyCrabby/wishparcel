# WishParcel STATE
Updated 2026-12-08 SGT.
- Production: main, Christmas V2.2 root HTML unchanged, blob c28c848cbbb752f7854cbe535caf374db0ccc6de verified after preview commit.
- Active branch: review/birthday-cinematic.
- BD-03 initial implementation: 509a0bfa824cf2da20859858e91d35de3e64da83. BD-03-V fixes: 8c6fbaa725a5a566019a154f6c64faa9364191cd; nonoverlapping direct targets and alternate numbered buttons, adjusted flame mask.
- Approved image: birthday/approved-bd01.png, verified PNG signature, 1024x1536, 2263137 bytes, blob d9425ab8fc693fecc692c004c57b8e3ab7d4a648; five flame centers visually checked; SHA-256 not computed.
- Isolated preview: https://chickycrabby.github.io/wishparcel/preview/bd03/ ; main commit 155ca161fe8d5543995976de455fc517beb7aff7; source and image blobs verified in preview directory; HTTPS preview playback and core interactions confirmed by user on physical iPhone; independent browser verification not performed. Public/unlisted.
- BD-02/03 core physical iPhone acceptance: PASS 6/6, user reported 2026-12-08 SGT: smooth 12-second animation, five flickering flames, individual candle taps extinguish flames, natural flame disappearance, repeated relight/replay, personalized name/message. No independent automated/browser pass claimed.
- Final user acceptance: PASS 6/6, reported 2026-12-08 SGT: share-link round trip and personalization, long names/Chinese/special characters, malformed links, narrow screens, reduced motion, keyboard accessibility. Combined user acceptance PASS 12/12. Independent automated/browser verification not performed; SHA-256 remains uncomputed.
- Status: BD-02/03 user acceptance complete; release approval pending. No birthday production deployment authorized.
- Next: obtain explicit approval for additive birthday production release, preserving Christmas V2.2 and approved artwork; verify release paths and changes before deployment. SGD 0; no Claude.
- Handoff: docs/DEVELOPMENT.md.

## BD-04 / BD-05 checkpoint
- BD-04 implemented on review branch only: deed581 then 4ba1a15. Birthday creator adds Christmas/Birthday selection, native share with clipboard fallback, existing fragment format; Christmas selection uses unchanged production recipient URL. Birthday opening sound cue, adapted Christmas synthesis engine with original Happy Birthday arrangement, music box/piano/bell voices, audio-clock animation, mute and replay; gesture unlock timeout and replay race guards.
- Verified fetched committed JS parses; 8/8 isolated assertions (input validation including Unicode, Christmas root blob, approved birthday asset blob). URLSearchParams runtime test unavailable in connector execution environment. No actual browser/audio/device execution. BD-03 12/12 user acceptance applies to earlier preview only.
- BD-05 verification started; pending isolated BD-04 HTTPS preview authorization/publication, Safari/Chrome audio/animation/share tests, background/resume and regression checks. No production changes. No Codex/browser execution tool exposed in this session. SGD 0, no Claude.
- Next: publish additive versioned preview only with authorization; run BD-05 verification, fix findings; production requires separate explicit approval.
