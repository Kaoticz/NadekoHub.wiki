Welcome to the NadekoHub wiki!

Navigate through the articles by using the sidebar on the right. ->

## What is NadekoHub?

NadekoHub is a desktop application designed to manage instances of the [NadekoBot][NadekoWebsite] Discord bot. It aims to replace the official solution called [NadekoUpdater][NadekoWinDocs], which is very old, works exclusively on Windows, requires administrative privileges, and is closed-source. NadekoHub addresses these issues while also expanding the feature set that NadekoUpdater provides. Here is a comprehensive comparison between the two:

| Feature                                                       | NadekoHub  | NadekoUpdater |
|:--------------------------------------------------------------|:-----------|:--------------|
| Manage multiple instances of Nadeko                           | ✅          | ✅             |
| Manage dependencies used by Nadeko                            | ✅          | ✅             |
| Easy access to the settings of your bots                      | ✅          | ✅             |
| Minimizes to the system tray                                  | ✅          | ✅             |
| Start and stop your bots directly from the app                | ✅          | ✅             |
| Watch the logs of your bot instances in real-time             | ✅          | ✅             |
| Hide the logs of your bot instances while they are running    | ✅          | ❌             |
| Save the logs of your bot instances                           | ✅          | ❌             |
| Create backups of your bot instances                          | ✅          | ❌             |
| Offers Light and Dark themes                                  | ✅          | ❌             |
| Can be resized                                                | ✅          | ❌             |
| Cross-platform                                                | ✅          | ❌             |
| Requires administrator privileges                             | ❌          | ✅             |

## How does NadekoHub work?

In simple terms, NadekoHub downloads the instance of NadekoBot appropriate for your operational system and architecture straight from [Nadeko's official releases][NadekoReleases] page. It then decompresses and moves the files to their final directory, where the bot can be executed.

The same goes for the dependencies, [yt-dlp][YtdlpReleases] and ffmpeg (for [Windows][FfmpegWinReleases], [Linux][FfmpegLinuxReleases], and [MacOS][FfmpegOsxReleases]). Redis is not included because it is only required for bots that are large enough to be [sharded][DiscordSharding], which is not a common use-case and would be [better handled by the user][RedisInstall], since sharding would require user intervention anyway.

NadekoHub also creates a settings file to keep track of the bot instances and user preferences.  
To learn more, please [click here][ConfigPage].

## Where can I download NadekoHub?

From the official [releases page][NadekoHubReleases].  
Versions for Windows, Linux, and MacOS are provided for both x64 and arm64 architectures.

## What do I do if I encounter issues?

If you found an issue with NadekoHub, please report it [here][RepoIssues].  
If you found an issue with NadekoBot, please report it [in their official repository][NadekoIssues] or their [support server][NadekoSupport].

## How can I support the project?

You can support this project by donating on:
- [Ko-fi][KofiDonation]

[ConfigPage]: https://github.com/Kaoticz/NadekoHub/wiki/Configuration
[RepoIssues]: https://github.com/Kaoticz/NadekoHub/issues/new/choose
[KofiDonation]: https://ko-fi.com/kaoticz
[NadekoWebsite]: https://nadeko.bot/
[NadekoIssues]: https://gitlab.com/Kwoth/nadekobot/-/issues
[NadekoSupport]: https://discord.nadeko.bot/
[NadekoWinDocs]: https://nadekobot.readthedocs.io/en/latest/guides/windows-guide/
[NadekoHubReleases]: https://github.com/Kaoticz/NadekoHub/releases/latest
[NadekoReleases]: https://gitlab.com/Kwoth/nadekobot/-/releases/permalink/latest
[YtdlpReleases]: https://github.com/yt-dlp/yt-dlp/releases/latest
[FfmpegWinReleases]: https://github.com/GyanD/codexffmpeg/releases/latest
[FfmpegLinuxReleases]: https://johnvansickle.com/ffmpeg
[FfmpegOsxReleases]: https://evermeet.cx/ffmpeg
[DiscordSharding]: https://discord.com/developers/docs/topics/gateway#sharding
[RedisInstall]: https://redis.io/docs/getting-started/installation/