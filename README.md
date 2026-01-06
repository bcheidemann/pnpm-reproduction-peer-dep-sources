# PNPM Reproduction - Peer Dependencies with Alternative Sources

This repo contains the results of running:

```sh
$ pnpm init
Wrote to /home/[USER]/repos/pnpm-reproduction-peer-dep-sources/package.json

{
  "name": "pnpm-reproduction-peer-dep-sources",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "packageManager": "pnpm@10.27.0"
}
$ pnpm add jsr:@std/html --save-peer
Packages: +1
+
Progress: resolved 1, reused 1, downloaded 0, added 1, done

dependencies:
+ @std/html <- @jsr/std__html 1.0.5

peerDependencies:
+ @std/html jsr:^1.0.5

devDependencies:
+ @std/html jsr:^1.0.5 already in devDependencies, was not moved to dependencies.

Done in 424ms using pnpm v10.27.0
```

This results in an invalid `package.json` file, and it is now impossible to add new packages via the CLI:

```sh
$ pnpm add sass
pnpm add sass
 ERR_PNPM_INVALID_PEER_DEPENDENCY_SPECIFICATION  The peerDependencies field named '@std/html' of package 'pnpm-reproduction-peer-dep-sources' has an invalid value: 'jsr:^1.0.5'

The values in peerDependencies should be either a valid semver range, a `workspace:` spec, or a `catalog:` spec
```

