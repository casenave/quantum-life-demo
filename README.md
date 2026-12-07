# Quantum Life — Web demo

[Play Quantum Life](https://casenave.github.io/quantum-life-demo/) · desktop browser with WebGL 2, keyboard and mouse (available after the first successful deployment).

All Systems Operational. A fictional workplace satire. Choose actions in the prologue, then play the arcade phase with WASD or ZQSD and mouse, Space to jump, E to pick up the arcade prop, left click to interact with targets, and Esc to release the pointer.

This repository hosts the compiled game pack and the GitHub Pages deployment.
It pairs the pack with the official Godot 4.7.2 Compatibility Web template
without threads. The build copies the matching engine JavaScript, WASM and
both audio worklet scripts under the `index` executable name. Missing or
empty runtime files fail the build. See [the asset notices](site/ASSET-LICENSES.txt)
and [the game licence](site/LICENSE.txt).

## Deployment

- Set Settings → Pages → Source to **GitHub Actions**.
- Configure a `private-build` environment restricted to the `main` branch,
  with the `GAME_FACTORY_READ_TOKEN` environment secret granting read-only
  Contents access to the private game-factory repository.
- Before first publication, confirm redistribution rights for the game-local
  background illustration and both music files, and update the asset notices
  as needed. The Web pack includes these files when present in the source.
- Run **Deploy Quantum Life to GitHub Pages** manually from Actions on
  `main`. As with Terrible Movers, this builds a fresh pack from the private
  source. Only the public site is uploaded to Pages.

The compiled pack is not a confidentiality or DRM boundary: distributed
resources may be inspected or extracted. Do not include confidential assets.
