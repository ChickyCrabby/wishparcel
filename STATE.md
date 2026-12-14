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

## BD-05 preview publication
- User authorized separate preview, not production replacement or merge. Added only preview/bd05/index.html on main at 338707a965c924e4b820b07b9fcae755b1b4c791. URL https://chickycrabby.github.io/wishparcel/preview/bd05/ ; reuses ../bd03/approved-bd01.png; no artwork duplication.
- Fetched preview JS parses; 4/4 repository regression assertions passed (preview source matches branch except asset path, Christmas root unchanged, BD-03 preview HTML unchanged, approved asset blob unchanged). Pages runs observed: [{"id":48038811356,"status":"in_progress","conclusion":null,"name":"pages build and deployment","html_url":"https://github.com/ChickyCrabby/wishparcel/actions/runs/48038811356"}].
- HTTPS fetch through web tool inaccessible; independent browser/audio/device tests not performed. BD-03 earlier user acceptance remains 12/12, not BD-05 evidence. Actual music, animation, candle taps, personalization, replay and share links require BD-05 browser/device verification. Public/unlisted preview; SGD 0. No production merge.

- Draft PR #2 created: https://github.com/ChickyCrabby/wishparcel/pull/2 ; unmerged. Pages run 48038811356 latest observed status in_progress, conclusion null. Final user approval still required.

- 2026-12-08 SGT: user confirmed BD-05 HTTPS preview playable on physical iPhone Safari. Detailed BD-05 music synchronization, candle interactions, mute/unmute, replay, personalization/share and Android Chrome acceptance remain unconfirmed. Production approval pending.

## Production release — 2026-12-14 SGT
- Owner explicitly approved production release. PR #2 merged into main: 25006d8686ca81d0f44a128c4bc0a474d0cce9d9.
- Additive homepage birthday creator link: ac4aa0198a22aa74a53a3e4568f1c3cc13f4f734. Root comparison against previous production (removing only new anchor): PASS. Birthday source blob: 1c7b3719be8b000906c060904d83ad2e23c4fb26. Existing Christmas recipient links retain their original path and fragment.
- Production URLs: https://chickycrabby.github.io/wishparcel/ and https://chickycrabby.github.io/wishparcel/birthday/ . Pages workflow observed: []. Actual production HTTPS playback and full BD-05 device regression not independently verified. SGD 0.
