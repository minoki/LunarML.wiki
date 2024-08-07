* Test that the compiler works
    * `make validate-lua validate-js`
    * HaMLet and other software should work
* Run `./set-version.sh X.Y.Z`
* Update README and CHANGELOG and documentation
* Tag `vX.Y.Z`
* Run `make archive` and generate `lunarml-X.Y.Z.tar.gz` and `lunarml-X.Y.Z.zip`
* Build docs with GitHub Actions
* Make a new release with GitHub
    * Attach `lunarml-X.Y.Z.tar.gz`, `lunarml-X.Y.Z.zip`, and `lunarml-docs-vX.Y.Z.zip`
* Announce the release: Reddit? Zulip?
