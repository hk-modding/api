Hollow Knight Modding API
=========================
![build](https://github.com/hk-modding/api/actions/workflows/build.yaml/badge.svg)
![docs](https://github.com/hk-modding/api/actions/workflows/docs.yaml/badge.svg)
![GitHub all releases](https://img.shields.io/github/downloads/hk-modding/api/total)

A Hollow Knight Modding API/loader. Uses [MonoMod](https://github.com/MonoMod/MonoMod).

If you're a mod developer, there are [examples](https://github.com/hk-modding/api/tree/master/Examples) in the repo.

Documentation can be found [here](https://hk-modding.github.io/api/).

Build
=======

**If you want to use the API, for making mods or using them, please use a release or the installer.**

1. Clone the repository!
2. Copy the Managed folder from your Hollow Knight installation into the solution folder and name it Vanilla.
3. Build the solution using an IDE or `dotnet build`. Due to dotnet build constraints, you'll need to pass the
runtime identifier using `SlnRuntimeIdentifier`. e.g. `dotnet build -p:SlnRuntimeIdentifier=linux-x64`.
4. The result will be in `OutputFinal`

License
=======
Distributed under the MIT [license](https://github.com/hk-modding/api/blob/master/LICENSE).
