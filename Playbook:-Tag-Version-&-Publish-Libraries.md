## Strategy

Steps here are currently manual. We want to automate a lot of this. Ideally, we set the new version number somewhere then "push a button", and it automatically gets placed in support libraries, git, and anywhere else.

## TLDR

- Update core & std library version numbers
- Build any temper library to get core & std in temper.out/
- Publish to Maven Central, NPM, & PyPI
- Merge to main and tag the commit
- Build from main using CI and share new binaries

## Future steps?

We haven't done these things but maybe should:

- Update or create a change log file for the release

## Update library versions

- Update the version number for temper-core for each relevant backend
- Update the version number for std, which gets then compiled to backends automatically
- For both of the above, [reference blame](https://github.com/temperlang/temper-prepublic/blame/bb38d2d0f694eb58505ba4ebfcf51db6103c0c69/be-csharp/src/commonMain/resources/lang/temper/be/csharp/temper-core/TemperLang.Core.csproj) for one of the files to find [a PR with example changes](https://github.com/temperlang/temper-prepublic/pull/2026/files)
- Make a draft PR for just these changes
- Manually [make and test a dev release bundle](https://github.com/temperlang/temper-prepublic/actions/workflows/release-dev.yml) for the branch
- Verify that the tests pass
- To be very thorough, you can look at the logs to ensure the commit ID matches your expectations

## Provide easy access temper-core and build std

- Download [the release](https://github.com/temperlang/temper-prepublic/releases/tag/dev) you just built and unpack it somewhere
- Use that temper for later steps
- Create an empty temper project or go to an existing one
- Remove any temper.out/ dir
- Run `...path-to-fresh-release.../temper version` to ensure you get the same version as you downloaded
- Run `...path-to-fresh-release.../temper build`
- Go into the new "temper.out/"
- Verify that the version number is on both temper-core and std, such as in the js package.json files

## Configure keys for repos

TODO Link to instructions for each of these.

- C\#: NuGet
- Java: Maven Central
- JS: NPM
- Lua: Maybe LuaRocks?
- Python: PyPI

## Publish built libraries

For each backend, run publish steps for both libraries, and probably in this order, since `std` depends on core:

- temper-core
- std

### C\#

We haven't yet published to NuGet. We need to update these instructions once we've done that.

### Java

The first step stages your build, and the second actually publishes it. If you are working from clean output, perhaps the `clean` part is overmuch, but it also shouldn't hurt anything.

```
mvn clean deploy
env MAVEN_OPTS="--add-opens=java.base/java.util=ALL-UNNAMED" mvn nexus-staging:release
```

The `deploy` step typically takes over a minute for me, and the `release` step takes about 20 seconds, but it's not necessarily actually visible at these links until sometime later, perhaps several minutes.

- https://central.sonatype.com/artifact/dev.temperlang/temper-core
- https://central.sonatype.com/artifact/dev.temperlang/temper-std

### JS

The dry run isn't strictly needed, but you can run it first if you want.

```
npm publish --dry-run
npm publish
```

Published versions are typically visible immediately after publish.

- https://www.npmjs.com/package/@temperlang/core
- https://www.npmjs.com/package/@temperlang/std

### Python

I'm unsure if the `poetry build` step is needed, but you can review the result in the "dist/" dir after that if you want, and I've done it myself as a first step in recent publications. If we verify it's unneeded, we can remove it here. And again, the dry run is optional.

```
poetry build
poetry publish --dry-run # Did mine upload anyway???
poetry publish
```

Published versions are typically visible immediately after publish.

- https://pypi.org/project/temper-core/
- https://pypi.org/project/temper-std/

## Tag the commit

- Merge the PR to main
- Pull, tag, and push tags

Some useful commands to review after you've merged to `main`.

```
git switch main
git pull
git log
git status
```

And some useful commands to tag and push tags, using the actual version number instead of the `#` chars here.

```
# Notice the `v` here after the `-a`. That's expected for us.
git tag -a v#.#.# -m "Version #.#.#"
git push --tags
```

The `push --tags` might complain about pushing the `dev` tag, since that tends to move around using the release-dev action, but your new version tag ought to be pushed properly anyway.

## Build and share new binaries

- [Build bundles](https://github.com/temperlang/temper-prepublic/actions/workflows/release-dev.yml) from `main` again
- These ought to be marked with your new version number tag
- I tried building specifically from that tag, but it didn't pick it up for some reason
- Upload [binaries](https://github.com/temperlang/temper-prepublic/releases/tag/dev) to our [shared Google Drive folder](https://drive.google.com/drive/folders/1sIzTbCWnVD4MyyPjuAkXUJYItfSrsRSu)
- Build a short list of release notes, and notify in our Discord server
- TODO Sooner than later, where should we store release notes for better reference?
