## Strategy

Steps here are currently manual. We want to automate a lot of this. Ideally, we set the new version number somewhere then "push a button", and it automatically gets placed in support libraries, git, and anywhere else.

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

- Download [the release](https://github.com/temperlang/temper-prepublic/releases) you just built and unpack it somewhere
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

The `deploy` step typically takes over a minute for me, and the `release` step takes about 20 seconds, but it's not necessarily actually visible at these links until sometime later.

- https://central.sonatype.com/artifact/dev.temperlang/temper-core
- https://central.sonatype.com/artifact/dev.temperlang/temper-std

### JS

The dry run isn't strictly needed, but you can run it first if you want.

```
npm publish --dry-run
npm publish
```

### Python

I'm unsure if the `poetry build` step is needed, but 