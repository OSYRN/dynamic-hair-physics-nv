# Build

First extract the named Source ZIP from Releases. Run the commands below inside that folder.

Use Visual Studio 2022 Build Tools with the x86 C++ tools and Windows SDK. The supplied commands use its standard BuildTools installation path; adjust that path if your installation differs.

- build-plugin.cmd builds the **32-bit** plugin in build/TTWPlayerHairPrototype.dll.
- build.cmd also builds the upstream tests and NIF inspection tool. Run build/HairCoreTests.exe to execute the core tests.
- build-body-tests.cmd and build-skull-tests.cmd build and run the collision checks.
- build-static-suite.cmd builds build/StaticHairSuite.exe. Pass a text manifest of your own local NIF paths.

The runtime is linked with /MT. No generated meshes, private test loader, save files or game assets are needed to build. Personal fixture manifests and captured hair geometry are excluded.

The runtime INI is included at the repository root. Install the compiled DLL and INI under the game's Data/NVSE/Plugins directory, preferably through a mod manager.

Public packaging reduces the embedded CodeView PDB filename to its basename using tools/strip-debug-path.mjs. This leaves executable sections unchanged. Node.js is needed only for that packaging step.

