* Update `Cargo.toml` version string
* `cargo publish --dry-run`
* Commit Cargo.{toml,lock} changes w/ message `v<VERSION>`
* Tag commit `git tag v<VERSION>`
* `git push && git push --tags`
* `cargo publish`