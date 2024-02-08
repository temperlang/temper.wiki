## Strategy

Steps here are currently manual. We want to automate a lot of this. Ideally, we set the new version number somewhere then "push a button", and it automatically gets placed in support libraries, git, and anywhere else.

## Update library versions

Steps:

- Update the version number for temper-core for each relevant backend
- Update the version number for std, which gets then compiled to backends automatically
- For both of the above, [reference blame](https://github.com/temperlang/temper-prepublic/blame/bb38d2d0f694eb58505ba4ebfcf51db6103c0c69/be-csharp/src/commonMain/resources/lang/temper/be/csharp/temper-core/TemperLang.Core.csproj) for one of the files to find [a PR with example changes](https://github.com/temperlang/temper-prepublic/pull/2026)
