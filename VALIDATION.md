# Validation — 0.1.5

- 129,600 body collision cases and 720 weapon-pose/turn cases passed. The older frame reversal was reproduced; the anatomical frame stayed stable.
- 552,960 scalp projections passed. A 2,500-vertex sheet exercised parallel collision relaxation.
- The unchanged core previously passed 71 tests. The 93-file mesh suite was run for 0.1.4; it was not repeated for 0.1.5.
- Live TTW test: Shaine, fitted body and five-bone face, 1,500 logged updates. The old front/back reversal was observed (forward dot -1). User confirmed improved back collision with weapons drawn and normal scalp.
- Last logged plugin timing: 3.6469 ms average, 4.38 ms worst. Maximum displacement 9.7087 local units. Some vertices reached the correction budget; residual clipping remains possible.
- Lifecycle/restoration code is identical to the tested 0.1.4 code. This session ended through window close without an NVSE exit callback in the log.
- Normal saves, plugin order and movement configuration were verified unchanged. Private test loader removed.

The public binary only shortens the embedded PDB filename; executable sections are byte-identical to the user-tested build. Media shows actual manual walking from the first approved development recording. Longer sessions, other hair and other outfits need more testing.
