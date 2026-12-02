# Vendored real three.js

The skill does not use the npm three package and does not use the monopoly mini-engine. It uses a vendored copy of the real three.js library, checked into the skill itself.

## Version and layout

- Installed version: 0.187.0.
- Location: ~/workspace/custom-skills/claude-zack-low-poly-films/vendor/three/
- One folder per version: vendor/three/0.187.0/
- A symlink vendor/three/current points at the installed version. Always import through current, never through a version number, so an update does not change any import.
- Inside a version folder: build/ holds the core builds, examples/jsm/ holds the full addons tree, LICENSE and package.json come from the npm package, VERSION holds the version string, MANIFEST holds the sha256 of every vendored file.
- Counts for 0.187.0: 10 core builds, 510 addon files in 61 folders, 524 files total including VERSION and MANIFEST, about 19 MB.
- The src/ raw-source tree is deliberately not vendored. The builds are compiled from it and it is not part of the runnable library.

## Where the files come from

Two sources, split by what each one hosts.

- Core builds come from cdnjs: https://cdnjs.cloudflare.com/ajax/libs/three.js/0.187.0/<file>. The 10 files are three.core.js, three.core.min.js, three.module.js, three.module.min.js, three.tsl.js, three.tsl.min.js, three.webgpu.js, three.webgpu.min.js, three.webgpu.nodes.js, three.webgpu.nodes.min.js.
- The addons tree, LICENSE, and package.json come from the npm package three, same version, taken as a tarball from https://registry.npmjs.org/three/-/three-0.187.0.tgz.
- Honest note: cdnjs hosts the core builds only. It does not host the examples/jsm addons, and for this version it no longer ships three.min.js or three.cjs. The addons only exist in the npm package, so that is where they come from.
- The 5 non-minified cdnjs builds are byte-identical to the same files in the npm tarball (checked by sha256). The 5 .min.js files are cdnjs-only, minified by cdnjs itself, because the npm package does not ship them.
- The jsdelivr .tgz URL 404s, so the updater takes the tarball from registry.npmjs.org and only falls back to jsdelivr per-file downloads when the registry is unreachable.

## Using it in the Remotion project

- The Remotion project still has the npm three installed, because @react-three/fiber and @react-three/postprocessing list it as a peer. The vendored copy replaces it at bundle time through a resolve alias, so every import of three in the bundle, including imports inside fiber and postprocessing, resolves to the same vendored file.
- In remotion.config.ts, add an overrideRspackConfig block (from @remotion/cli/config). The config file already sets Rspack mode, so this override is the supported way to add aliases.
- Alias three to the vendored module build, alias three/examples/jsm to the vendored addons folder, and alias three/addons to the same folder for the zach import-map style. The addons import core classes with a bare import from three and import each other with relative paths, so these three aliases cover every import the engine uses. The longest alias key wins, so a subpath import like three/examples/jsm/postprocessing/EffectComposer.js takes the addons alias, not the bare three alias.
- Verify the alias with a still render before any full render. A wrong alias fails loudly at bundle time, so the still render is the proof.
- Version caution: the project pins npm three 0.170.0 as the peer for fiber and postprocessing, while the vendored copy is 0.187.0. If a still render shows errors from fiber or postprocessing after the alias is wired, the vendored version and the project peer version disagree, and the fix is to pin the vendored version to the project peer version or upgrade the project packages.

Code sketch (paths are absolute so the alias works from any project folder):

```ts
import { Config } from "@remotion/cli/config"
import path from "path"

const vendorThree = "/home/hatch/workspace/custom-skills/claude-zack-low-poly-films/vendor/three/current"

Config.overrideRspackConfig((currentConfiguration) => {
  return {
    ...currentConfiguration,
    resolve: {
      ...currentConfiguration.resolve,
      alias: {
        ...currentConfiguration.resolve?.alias,
        three: path.join(vendorThree, "build/three.module.js"),
        "three/examples/jsm": path.join(vendorThree, "examples/jsm"),
        "three/addons": path.join(vendorThree, "examples/jsm"),
      },
    },
  }
})
```

## Auto-updater

- The hourly skill-update hook watches the three.js repo for new rNNN tags. Entries with check latest-tag compare the newest tag commit with installed_head instead of HEAD. The tag commit is the peeled commit (the ^{} line) for annotated tags, not the tag object itself.
- When a new tag appears, the hook wakes a worker. The worker runs ~/workspace/skill-updater/threejs-update.sh <version>, for example threejs-update.sh 0.188.0.
- The script downloads the new version into a new versioned folder, verifies it, then flips the current symlink and updates the registry entry (installed_version, installed_head, last_updated). It never deletes an old version folder, so rollback is a symlink flip back to the old version.
- Verification before the swap: the build count matches the cdnjs file list, all key addons are present (EffectComposer, RenderPass, ShaderPass, BokehPass, UnrealBloomPass, OutputPass, MaskPass, CopyShader, LuminosityHighPassShader, BokehShader), LICENSE and package.json are present, and node --check passes on build/three.module.js. If any check fails, current and the registry stay untouched.
- The script is idempotent: running it for the already-installed version exits 0 with already at <version>.
- The registry entry is threejs-vendor in ~/workspace/skill-updater/registry.json: repo https://github.com/mrdoob/three.js.git, branch main, check latest-tag, source_dir vendor/three.
- After an update, verify with a still render of a zack video before trusting the new version. A new three.js version can change rendering behaviour, so the swap is verified, not assumed.
