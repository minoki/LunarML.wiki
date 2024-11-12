* Make sure that the compiler works
    * `make validate-lua validate-js`
    * HaMLet and other software should work
* Run `./set-version.sh X.Y.Z`
* Update README and CHANGELOG and documentation (`docs/intro.rst`)
* Tag `vX.Y.Z`
* Make a new release with GitHub
    * `lunarml-X.Y.Z.tar.gz`, `lunarml-X.Y.Z.zip`, and `lunarml-docs-vX.Y.Z.zip` are attached by GitHub Actions
* Announce the release: Reddit? Zulip?
