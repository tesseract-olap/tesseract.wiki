Current release procedure:
Note that this is linux only. OSX artifacts may be available, but they are currently built locally and uploaded.

for linux, you'll need [cargo deb](https://github.com/mmstick/cargo-deb)

- update the cargo.toml version in tesseract-server
- cargo build (to update the Cargo.lock)
- create a new commit with the new version number in the title
- tag the commit with the version number `git tag -a v0.14.3 -m "v0.14.3"`
- push the commit, and push the tag (`git push --tags`, `git push`)
- create a deb package (cargo deb in tesseract-server)
- go to github releases and edit the new tag/release. Add in changes from the last release, and upload the `tesseract-olap.deb` binary

This is everything I do for a release, including the linux artifact