# Build

Use Visual Studio 2022 Build Tools with the x86 C++ tools and Windows SDK. The supplied commands use its standard BuildTools installation path; adjust that path if your installation differs.

- build-plugin.cmd builds the **32-bit** plugin in build/TTWPlayerHairPrototype.dll.
- build.cmd also builds the upstream tests and NIF inspection tool. Run build/HairCoreTests.exe to execute the core tests.
- build-body-tests.cmd and build-skull-tests.cmd build and run the collision checks.
- build-static-suite.cmd builds build/StaticHairSuite.exe. Pass a text manifest of your own local NIF paths.

The runtime is linked with /MT. No generated meshes, private test loader, save files or game assets are needed to build. Personal fixture manifests and captured hair geometry are excluded.

The runtime INI is included at the repository root. Install the compiled DLL and INI under the game's Data/NVSE/Plugins directory, preferably through a mod manager.

Public packaging reduces the embedded CodeView PDB filename to its basename using tools/strip-debug-path.mjs. This leaves executable sections unchanged. Node.js is needed only for that packaging step.


- build-compat-tests.cmd builds and runs the bounded NIF metadata and ownership tests. Optional command-line NIF paths test your own local assets. No game assets are distributed.

- build-fine-tests.cmd accepts a manifest of local NIF paths and checks pinned roots and fine-guide parents.
- build-benchmarks.cmd builds the old/new contact comparison and backpack/hat predicates. baseline-src contains the previous contact headers for comparison, not runtime code.
- ContactNew.exe output.bin parallel runs the parallel comparison. ContactNew.exe output.bin runs serially.

Private fixture-selection paths used for the full mesh suite are not included. Supply your own lawful local hair assets.
