Built 2026-12-22 12:34 UTC from `ad4c26f` (Birko.Framework `a30a058`). This page and the files are
overwritten by the *Tester downloads* workflow — edits here are lost.

## Desktop tester

Self-contained single executable, no .NET needed.

- [Windows x64](https://raw.githubusercontent.com/wiki/finstat/ClientApi.CSharp/DesktopFinstatApiTester-win-x64.zip) (69M)
- [Linux x64](https://raw.githubusercontent.com/wiki/finstat/ClientApi.CSharp/DesktopFinstatApiTester-linux-x64.zip) (42M)
- [macOS arm64](https://raw.githubusercontent.com/wiki/finstat/ClientApi.CSharp/DesktopFinstatApiTester-osx-arm64.zip) (42M)

### Setup

1. Unzip into its own folder (settings are saved next to the executable, so the folder must be writable).
2. Run `DesktopFinstatApiTester`. The build is not signed:
   - **Windows** — SmartScreen: *More info* → *Run anyway*.
   - **Linux** — `chmod +x DesktopFinstatApiTester` if the unzip tool dropped the permission.
   - **macOS** — `xattr -d com.apple.quarantine DesktopFinstatApiTester` once, then run it from Terminal.
3. The Settings dialog opens on first start: enter the API **public key** and **private key** (plus
   station id/name if you have them). **Use** applies them for this session, **Use and Save** writes
   `application.json` next to the executable so they're remembered.
4. Pick an endpoint from the ribbon (or **Ctrl+K**), fill in the parameters, read the response in the
   Data / Headers tabs.

## Web tester (Docker)

- [finstat-web-tester.tar.gz](https://raw.githubusercontent.com/wiki/finstat/ClientApi.CSharp/finstat-web-tester.tar.gz) (57M) — image `finstat-web-tester:latest`, gzipped

### Setup

**Portainer:** *Images → Import* the `.tar.gz` as is (no need to unpack), then *Containers → Add container* with image
`finstat-web-tester:latest` (**Always pull the image** off — it isn't in a registry), port
host `5101` → container `8080`, restart policy *Unless stopped*.

**Docker CLI:**

```sh
docker load -i finstat-web-tester.tar.gz
docker run -d --name finstat-web-tester --restart unless-stopped -p 5101:8080 finstat-web-tester:latest
```

Open `http://<host>:5101` and enter the API keys in the tester's settings in the browser — they are not
container settings.

**Optional — dev environments (zdrojak.eu / zdrojakcz.eu)** need a client certificate (`.pfx`). Give it
to the container in one of two ways, plus its password:

| Env | Value |
|---|---|
| `Security__DevCertificate__PfxBase64` | **either** the whole `.pfx` as base64 — no file or volume needed |
| `Security__DevCertificate__PfxPath` | **or** `/app/certs/<name>.pfx`, with the folder holding the `.pfx` bound read-only to `/app/certs` (default `/app/certs/dev-cert.pfx`) |
| `Security__DevCertificate__PfxPassword` | the PFX password (both ways) |

If both are set, `PfxBase64` wins. Get the base64 value with:

```sh
base64 -w 0 apitester.pfx                                              # Linux
[Convert]::ToBase64String([IO.File]::ReadAllBytes("C:\path\apitester.pfx"))   # PowerShell
```

After the first call to zdrojak.eu the container log shows `DevCertificate … loaded cert from …`
(`… from PfxBase64` for the base64 way).
Full notes: [DEV_README](https://github.com/finstat/ClientApi.CSharp/blob/master/Tester/WebFinstatApiTester/DEV_README.md).

Image `finstat-web-tester@sha256:b277b9ccf8919e38cc0e59a73b5aa1dd1c8c485539815e0120bfdf5d59165cb3`
