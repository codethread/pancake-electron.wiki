At this time, there is no CD set up for releases so I do it off my mac.
Limitations being windows and linux are not yet fully supported and will look into those after the initial mac release.

## Process
- merge in whatever features are desired into `main`
- `git log $(git describe --tags --abbrev=0)..HEAD --pretty=format:"%h %s"` and store the log
- create a version bump using
  - npm version patch
  - npm version minor
  - npm version major
- `git push --follow-tags` to get the tag on github
- create a [draft of the release](https://github.com/AHDesigns/pancake-electron/releases/new) pointing at the current tag (there's a dropdown), and keep title the same as the version
- locally `yarn publish` this takes some time, and will push the artifacts to github.
  - as a pre-release check, everything not noted by git is deleted, and then node_modules are re-installed, along with a full CI check
- the draft release will be available for download (it's the dmg for mac, everything else is updater meta data).
- the draft will not tirgger auto updater for existing users
- can upgrade to pre-release, which still won't trigger auto updater
- once the release is finalised, publish the release, and auto-updater on mac will pick this up

## Notes <06-03-2021>
Currently builds on:
- macbook pro 13 inch (2015 model)
- macOs Big Sur v 11.0.1

`--linux` is not passed yet because this fails the mac build from publishing the `latest-mac.yml` which is needed for `auto-updater` to do it's magic.
Should look into addressing, or better yet, moving the whole thing to CD using [github action](https://github.com/marketplace/actions/electron-builder-action)

## Signing macos
[useful info](https://samuelmeuli.com/blog/2019-04-07-packaging-and-publishing-an-electron-app/#code-signing)
the above basically boils down to downloading Xcode (the full thing sadly, tools don't cut it), create a new token
```
Open Xcode → Preferences → Accounts → Manage Certificates. Add one of each macOS-related certificate. Having one of each type allows for distribution both inside and outside the Mac App Store. The certificates are automatically added to your Keychain, where electron-builder can detect them. Your code will now automatically be signed whenever you run the build script.
```
They get picked up magically (I was unable to work out how to get this from the developer portal when I wiped an old mac)

for new apps, also need: https://samuelmeuli.com/blog/2019-12-28-notarizing-your-electron-app/

For building on arm, see [link](https://github.com/electron-userland/electron-builder/issues/5689)