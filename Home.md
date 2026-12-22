# FinStat API C# client — testers

Ready-to-run builds of the two testers for the FinStat SK + CZ API clients, always from the latest `master`.

**→ [[Downloads]]** — download links and setup steps for both testers.

| Tester | What it is | Download |
|---|---|---|
| **Desktop tester** | Avalonia app for Windows, Linux and macOS; self-contained, no .NET needed | `.zip` per platform |
| **Web tester** | Browser UI in a Docker image, for Portainer or `docker run` | `finstat-web-tester.tar.gz` |

The *Tester downloads* workflow rebuilds the files and the Downloads page on every relevant push to `master`,
so the links never change and always serve the newest build. Older builds are not kept. The console
testers (SK + CZ zips) are attached to each version on the [Releases](https://github.com/finstat/ClientApi.CSharp/releases) page.

Source and developer notes: [ClientApi.CSharp](https://github.com/finstat/ClientApi.CSharp) ·
[desktop tester README](https://github.com/finstat/ClientApi.CSharp/blob/master/Tester/DesktopFinstatApiTester/README.md) ·
[web tester DEV_README](https://github.com/finstat/ClientApi.CSharp/blob/master/Tester/WebFinstatApiTester/DEV_README.md)
