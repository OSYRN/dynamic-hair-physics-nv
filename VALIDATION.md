# Validation — 0.1.7

Player visual check passed: physics looked better and performance smoother. A small amount of backpack distortion remains. These checks do not certify every hairstyle, backpack, hat or SMP combination.

- Clean source build: x86 runtime and inspection tool built successfully; all 71 core tests passed (18 analyzer, 38 solver, 15 compatibility). Rebuilt instructions matched after accounting only for PE-listed absolute references into RTTI shifted by the longer PDB path. The packaged executable section is byte-identical to the installed tested DLL.
- Body guard: 129,600 cases and 720 weapon/turn checks; pinned crown, anatomical frame, finite output and 2,500-vertex parallel relaxation ring passed.
- Scalp guard: 552,960 fast-turn projections, authored-rest clearance and bounded output passed.
- Contact fast paths: 300,000 cases were bit-identical to the old output (hash 6f192977ac14a29e). Serial and parallel binary results matched SHA256 79eeabbda2da7e788ad31650810857fd893ccaa4330352bbd044246362f31eb0.
- Gear fit: 360 attachment rotations, finite bounds, separate capsule slots and exact hat-hair predicates passed.
- Mesh suite: 141 files / 168 selected shapes, 240 frames each; 163 moving, four rigid/short, one effectively pinned. Finite motion, displacement policy and guide budgets passed. 500 child guides were created across the suite, not simultaneously.
- Fine-guide comparison: 780,205 pinned vertices preserved across those 168 shapes; all new child guides had earlier parents. Individual painted strands are not separate geometry.
- Live TTW sequence: original save, Kyle hair, Canvas Backpack equip/remove, Simple Hairs SHair18T, normal Recon beret, Invisible Recon Beret, then original save reload and clean exit. Both visible Hat variants were bound and updated; hidden NoHat remained untouched. No save commands, SIM ERROR, SIM FAULT or foreign-write event. Original buffers were restored on changes and exit.
- The baseline visible-beret phase used an incorrect form ID and was excluded. Candidate tests used the verified 000CCEBF form. Baseline failure with the invisible beret was reproduced.
- Canvas Backpack separated into two pose-following capsules; torso samples stayed at 1,597 / two shapes instead of absorbing the pack's 2,543 vertices. The final build groups recognized backpack parts before fitting; final active-SMP smoke test exercised this gatherer.
- Live active-SMP regression: official Spring Outfit, 77 simulated bones, one active system and nonzero outfit motion alongside Lacuna hair. Final build ran 1,705 hair updates and restored the original buffer at exit. This build was tested under NVR/Caffeine; earlier 0.1.6 renderer tests are not a new Vegas Shaders test for 0.1.7.
- Metadata/ownership tests: 148 truncations, 20,000 malformed inputs, strict/coexistence modes and foreign vertex writes passed.
- Same-save CPU profiling: Lacuna 2.71 to 1.46 ms; Kyle with pack 5.09 to 1.52 ms. These are elapsed hair-processing sections on the test machine, not FPS gains or GPU measurements. Fine guides and separate pack contacts were enabled in the candidate.
- All 71 original save files were hash-verified unchanged. Private drivers and official test fixtures were archived out of the active profile. Original plugin lists restored; normal SMP-disabled profile and all three armed-facing / holstered-360 setting files preserved.

The SMP guard is not a synchronization API: it primarily rejects known SMP-owned source meshes and yields on detected foreign writes. Longer play sessions remain useful.

Only the embedded PDB path is shortened for the packaged DLL; executable sections remain byte-identical to the tested build. Full matching runtime source, tests, build commands and notices are included. No hair, backpack, outfit or game assets are distributed.
