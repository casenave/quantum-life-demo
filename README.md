# Quantum Life — Web demo

[Play Quantum Life](https://casenave.github.io/quantum-life-demo/) · desktop browser with WebGL 2, keyboard and mouse.

All Systems Operational. A fictional workplace satire. Choose actions in the prologue, then play the arcade phase with WASD or ZQSD and mouse, Space to jump, E to pick up the arcade prop, left click to interact with targets, and Esc to release the pointer.

This public repository hosts the static Godot Web export on the `gh-pages`
branch. See [the asset notices](../../tree/gh-pages/ASSET-LICENSES.txt)
and [the game licence](../../tree/gh-pages/LICENSE.txt).

## Deployment

- GitHub Pages serves the root of `gh-pages` (Settings → Pages → Deploy from a branch).
- From the private Game Factory repository, manually dispatch **Publish Web demo (local runner)** on `main` and select `quantum_life`.
- The private self-hosted runner compiles the game, validates its Web files
  and pushes only the static output to `gh-pages`. GitHub Pages publishes
  the new site automatically.
- This repository does not need its own compilation workflow or access to
  the private source repository. Remove the obsolete `GAME_FACTORY_READ_TOKEN`
  environment secret here after migration; do not revoke a token used elsewhere.

Confirm redistribution rights for game artwork and audio before publishing.

The compiled pack is not a confidentiality or DRM boundary: distributed
resources may be inspected or extracted. Do not include confidential assets.
