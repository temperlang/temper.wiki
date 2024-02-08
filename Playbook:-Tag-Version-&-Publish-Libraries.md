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

## Provide easy access temper-core and build std

- Download [the release](https://github.com/temperlang/temper-prepublic/releases) and unpack it somewhere
- Use that temper for later steps
- Create an empty temper project or go to an existing one
- Remove any temper.out/ dir
- Run `...path-to-fresh-release.../temper version` to ensure you get the same version as you downloaded
- Run `...path-to-fresh-release.../temper build`
- Go into the new "temper.out/"

## Configure keys for repos

TODO Link to instructions for each of these.

- C#: NuGet
- Java: Maven Central
- JS: NPM
- Python: PyPI
