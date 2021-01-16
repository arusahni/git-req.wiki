* Update `Cargo.toml` version string
* Have cargo propagate the new version: `cargo publish --dry-run`. This should fail with an error.
* Commit Cargo.{toml,lock} changes w/ message `v<VERSION>`
* Tag commit `git tag v<VERSION>`
* `git push && git push --tags`
* `cargo publish`
* [Update the AUR repo](https://github.com/arusahni/aur-git-req)
* [Update the Homebrew tap repo](https://github.com/arusahni/homebrew-git-req)