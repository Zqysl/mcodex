# mcodex

Use your own Codex config anywhere.

## Quick Start

1. Fork this repo:
[github.com/Zqysl/mcodex/fork](https://github.com/Zqysl/mcodex/fork)

2. In your fork, generate and push your encrypted profile:

```sh
pnpm install
pnpm dev -- encrypt
git add profiles/default.age
git commit -m "add codex profile"
git push
```

`encrypt` reads these files automatically:

- `~/.codex/auth.json`
- `~/.codex/config.toml`

3. Use it anywhere:

```sh
npx -y mcodex use <your-github-name>
```

## Examples

```sh
npx -y mcodex use zqysl
npx -y mcodex use zqysl/work
npx -y mcodex exec zqysl -- codex login status
```

Global install:

```sh
npm i -g mcodex
mcodex use <your-github-name>
```

## Profile Paths

Default profile:

```text
<your-github-name>
-> https://raw.githubusercontent.com/<your-github-name>/mcodex/main/profiles/default.age
```

Named profile:

```text
<your-github-name>/<profile>
-> https://raw.githubusercontent.com/<your-github-name>/mcodex/main/profiles/<profile>.age
```

## Commands

```sh
mcodex use <owner>
mcodex use <owner>/<profile>
mcodex exec <owner> -- codex
mcodex encrypt [output]
mcodex doctor
```

Useful examples:

```sh
mcodex encrypt ./profiles/work.age --name work
mcodex encrypt ./profiles/work.age --name work --mode isolated
mcodex encrypt --codex-home /path/to/.codex
mcodex use <owner> --yes
MY_CODEX_ASSUME_YES=1 mcodex use <owner>
```
