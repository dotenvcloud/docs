---
title: Troubleshooting
slug: troubleshooting
order: 9
description: Diagnose and fix common DotEnv CLI failures — authentication, organization selection, encryption keys, TLS, and more.
tags: [cli, troubleshooting, errors, debugging, auth, encryption]
---

# Troubleshooting

Run any command with `--debug` for extra diagnostic output:

```bash
dotenv --debug pull myapp/production/api
```

## Authentication

### "no accounts configured. Run 'dotenv login' to add an account"

You have no stored account and no `DOTENV_API_KEY` set. Either log in:

```bash
dotenv login
```

or, for CI, set an API key in the environment:

```bash
export DOTENV_API_KEY="your-org-api-key"
```

### OAuth token expired

`dotenv status` shows the token status. If it is expired, refresh it:

```bash
dotenv account refresh   # or: dotenv refresh
```

If the refresh token has also expired, log in again with `dotenv login`. API keys cannot be
refreshed — they keep working until deleted or rotated.

### "no organization selected"

Most commands act on the current organization. For OAuth accounts, list and select one:

```bash
dotenv org list
dotenv org use "Acme Corp"
```

If the list is empty or stale, refresh it:

```bash
dotenv org refresh
```

### API key only shows one organization

This is expected. An organization API key is tied to a single organization. Use OAuth
(`dotenv login`) if you need to list or switch between multiple organizations.

## Encryption keys

### Wrong key on push (key proof mismatch)

When pushing to a client-managed project, the CLI verifies your key against the project's stored
proof and refuses the push if it does not match:

> the encryption key does not match project '…' — refusing to push secrets encrypted with a
> different key

Supply the project's established key (a wrong or mistyped key would orphan the level). See
[Client-side encryption](./client-side-encryption.md) for how the key is resolved.

### "no client-key verification configured"

The client-managed project has no proof set up. Re-establish its encryption key through the web
key setup, or recreate the project with `dotenv project create --storage client`.

### Cannot decrypt: encryption key not provided

The level holds encrypted content but no key was available. For a client-managed project, pass
`--client-key=<file>` (or set `DOTENV_CLIENT_KEY`). To fetch the raw encrypted blob without
decrypting, use `--decrypt=false`.

### "--client-key takes a path to a key file, and the value given is not a readable file"

`--client-key` and `--old-key` take only a path to a readable key file, and the CLI checks it
before sending any request, on every project, including server-managed ones. Fix the path, or
drop the flag. To pass the key itself, use `DOTENV_CLIENT_KEY` (current key only) or the
interactive prompt.

### A version needs an old key

A backup version encrypted under a rotated client-managed key requires that old key. Pass it
with `--old-key` (a key file, repeatable) or enter it at the prompt. `DOTENV_CLIENT_KEY` is never
used as an old key:

```bash
dotenv secret show myapp/production/api --version 42 --old-key=./old.key
```

Versions under old **server-managed** keys are never exposed by the API; use
`dotenv secret restore <id>` instead so the server re-encrypts onto the current key.

### Client-managed key cannot be rotated from the CLI

This is by design. Rotate client-managed keys from the web dashboard, then use
`dotenv key re-encrypt-history` to move old backup versions onto the new key locally.

## Secret versions

### 404 on version commands

The server may predate secret versioning. Confirm the version ID is correct; older servers
return 404 for these endpoints.

### Version is "locked"

The version falls outside your plan's history window. Upgrade your plan to view or restore it.
`dotenv secret versions <path>` marks locked versions.

## Network and TLS

### TLS certificate errors

The CLI requires valid TLS against real endpoints. `DOTENV_TLS_SKIP_VERIFY` is honored **only**
when the API URL points at a local development host (`localhost`, `127.0.0.1`, `*.test`,
`*.local`, `*.localhost`); it is ignored against `api.dotenv.cloud` and other real hosts.

For a local dev server:

```bash
export DOTENV_API_URL="https://dotenv.test"
export DOTENV_TLS_SKIP_VERIFY=1
dotenv list projects
```

### Wrong API endpoint

Check which API URL is in effect with `dotenv status`. Override it with `DOTENV_API_URL` or by
selecting the right account.

## Files and output

### "File … exists. Create backup?"

When `pull --output` targets an existing file, the CLI offers to back it up first. The backup goes
to the first free name of `<file>.backup`, `<file>.backup.1`, `<file>.backup.2`, …, so an earlier
backup is never overwritten. Answer yes to proceed, or use `--quiet` to skip the prompt (the existing file is still
backed up). Declining cancels the operation.

### Push asks to overwrite

The destination level already has secrets. Confirm the overwrite, or pass `--force` to skip the
prompt.

## Installing

### "Refusing to load cask … from untrusted tap"

Homebrew does not load casks or formulae from a tap that has not been trusted. Install with the
full name, which taps `dotenvcloud/tap` and trusts that cask in one step:

```bash
brew install dotenvcloud/tap/dotenv-cli
```

### `dotenv-cli` was installed as a Homebrew formula

The DotEnv CLI is now a Homebrew cask. If it was installed from the earlier formula, replace it:

```bash
brew uninstall --formula dotenv-cli && brew install --cask dotenvcloud/tap/dotenv-cli
```

### `dotenv` runs the Ruby dotenv gem

If `dotenv version` does not print `DotEnv CLI …`, or a `dotenv` command is not recognised, the
Ruby `dotenv` gem's executable may come first on your `PATH`. Homebrew warns about this as
executables "shadowed by commands in …/lib/ruby/gems/…/bin". List every `dotenv` on your `PATH`:

```bash
which -a dotenv
type -a dotenv
```

To fix it, do one of the following:

- Put Homebrew's `bin` (or wherever the DotEnv CLI is installed) before the gem's `bin` in `PATH`.
- Call the DotEnv CLI by its full path, for example `$(brew --prefix)/bin/dotenv`.
- Run `gem uninstall dotenv` if you don't need the gem.

Bundler projects that use the gem keep working through `bundle exec dotenv`.

## Updating

### `dotenv update` cannot find a release

Verify network access to GitHub. If you installed via Homebrew, update with
`brew upgrade dotenv-cli`; if via `go install`, re-run
`go install github.com/dotenvcloud/cli/cmd/dotenv@latest`.

### Verifying your version

```bash
dotenv version          # full details
dotenv version --short  # version number only
```
