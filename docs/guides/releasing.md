# Releasing

Each release ships in two places: a signed GitHub release with Windows and
Linux archives (used by the in-app updater), and the `tokenkeeper` crate on
crates.io (used by `cargo install tokenkeeper`). Both come from the same
`v<version>` tag.

## One-time setup

1. Create a crates.io API token at <https://crates.io/settings/tokens> with the
   `publish-update` scope, limited to the `tokenkeeper` crate.
2. Add it as the repository Actions secret `CARGO_REGISTRY_TOKEN`
   (Settings > Secrets and variables > Actions, or
   `gh secret set CARGO_REGISTRY_TOKEN --repo ricnewton/tokenkeeper`, which
   prompts for the value without echoing it).
3. `TOKENKEEPER_UPDATE_SIGNING_KEY` must also be set; see
   [Signed application updates](../howto/updates.md).

## Release steps

1. Bump `version` in `Cargo.toml`, run `cargo update -p tokenkeeper --offline`
   so `Cargo.lock` matches, and merge to `main`.
2. Check the package locally:

   ```sh
   cargo package --workspace --locked
   ```

   This builds the packaged crate the way crates.io will, using only the files
   in the `include` list and the locked dependencies from crates.io.
3. Run the **Release** workflow from the Actions tab. It builds and tests both
   platforms, signs the archives, creates tag `v<version>` and the GitHub
   release, then calls **Publish to crates.io**
   (`.github/workflows/publish-crate.yml`), which runs
   `cargo publish --workspace --locked`.
4. Check the result:

   ```sh
   cargo install tokenkeeper --locked
   tokenkeeper --version
   ```

Pushing a `v*` tag by hand also runs **Publish to crates.io** (but not the
GitHub release). The workflow fails if the tag does not match the `Cargo.toml`
version, and does nothing if that version is already on crates.io, so rerunning
it is safe.

## Notes

- crates.io versions are permanent. A bad version can be yanked
  (`cargo yank --version <v> tokenkeeper`), which stops new installs from
  picking it, but the number cannot be reused.
- The crate has no workspace members, path or git dependencies; every
  dependency comes from crates.io. Keep it that way, or each one must be
  published first.
- Files the code embeds (`update-public-key.bin` via `include_bytes!`) must
  stay inside the crate folder and in the `include` list in `Cargo.toml`.
- New crates on crates.io are rate limited. If a publish returns HTTP 429,
  wait for the time given in the error and run it again.
- A copy installed with `cargo install` still offers signed updates from
  GitHub Releases, which replace the binary in `~/.cargo/bin`.
