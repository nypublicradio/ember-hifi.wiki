0. `$ git fetch origin && git checkout master && git reset --hard origin/master`
1. Update CHANGELOG.md with a list of PRs merged, bugs fixed, or other changes made to `master` since the last release. The commit message should read "Changelog for <next version number>"
2. `$ npm version [major|minor|patch]`. This makes a commit and also adds a tag for the version number.
3. `$ git push origin <version number> && git push origin master`
4. Use the Github interface to create release for the tag you just pushed: https://github.com/nypublicradio/ember-hifi/releases
5. Include a link to the CHANGELOG commit from Step 1 and a link to a diff of the changes since the prior release.