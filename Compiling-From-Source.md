## Prerequisites
- [.NET SDK][Dotnet] 7.0 or higher
- Install [Git] or download this repository [manually][RepoClone].
- If you are on Linux, you'll also need [fontconfig][Fontconfig] as Avalonia depends on it.

## Steps
- Download this repository.
  - `git clone https://github.com/Kaoticz/NadekoHub`
- Navigate to `NadekoHub/NadekoHub`
  - `cd NadekoHub/NadekoHub`
- Execute `dotnet publish`. Tweak the build with any [compilation flags][DotnetPublishOptions] you want.
  - Adding `-c Release` to your build is strongly encouraged as this will include compiler optimizations into your final binary.
  - For reference, this is the command used to generate the [official builds in this repository][RepoPublish], where `<rid>` is the [Runtime Identifier][DotnetRid].
    - `dotnet publish -c Release -r <rid> -o ~/build/NadekoHub_<rid> --self-contained`

[Dotnet]: https://dotnet.microsoft.com/en-us/download/dotnet
[Git]: https://git-scm.com/downloads
[Fontconfig]: https://www.freedesktop.org/wiki/Software/fontconfig/
[RepoClone]: https://github.com/Kaoticz/NadekoHub/archive/refs/heads/main.zip
[RepoPublish]: https://github.com/Kaoticz/NadekoHub/blob/main/.github/workflows/publish-release.yml
[DotnetPublishOptions]: https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-publish
[DotnetRid]: https://learn.microsoft.com/en-us/dotnet/core/rid-catalog