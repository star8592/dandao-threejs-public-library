# DanDao third-party public library disclosure

This repository contains only the upstream Three.js public library source used by the DanDao WeChat mini game. It does not contain DanDao game code, game assets, player data, secrets, or build credentials.

## Three.js 0.187.0

- Upstream project: https://github.com/mrdoob/three.js
- Upstream fixed release: https://github.com/mrdoob/three.js/releases/tag/r187
- License: MIT (`three-r187/LICENSE`)
- Source file: `three-r187/three.module.js`
- Source provenance: copied byte-for-byte from the official npm package `three@0.187.0`, file `build/three.module.js`.
- The included ES module is readable upstream source; it has not been minified, encrypted, or obfuscated here. It contains no DanDao game business logic.

The upstream project and release remain maintained by the Three.js authors. This repository is a disclosure mirror only and does not claim ownership of Three.js.
