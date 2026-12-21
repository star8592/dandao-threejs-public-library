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

## Complete verified build-input inventory (1.0.3)

The nine upstream Three.js r187 JavaScript inputs recorded by the WeChat candidate build are preserved byte-for-byte under three-r187/build and three-r187/examples. RUNTIME-INPUTS.sha256 records the verified SHA-256 inventory. The canonical full source and dependencies remain in the upstream r187 release. These files are unmodified upstream code with original comments, not game business logic. The separate game delivery bundle is optimized/minified and is not represented as identical to these source files.
