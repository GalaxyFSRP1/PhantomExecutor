# Phantom Executor

A **real Roblox-client Luau executor** with a **fully custom, non-stock UI**, built on
**[Quorum API](https://github.com/wcrddn/wcrddn.github.io)** + the third-party **FluxusZ** backend.
WinForms, .NET 8, x64. **Nothing is faked**: attach/execute reflect real `IsAttached()` state.

> Windows + administrator + a live `RobloxPlayerBeta`. Injection is performed by the third-party FluxusZ
> backend, not by this app's own code. Nothing is claimed unless `IsAttached()` is actually true.

## Download

**[Releases](https://github.com/GalaxyFSRP1/PhantomExecutor/releases)** -> latest -> `PhantomExecutor.exe`.

Or grab `PhantomExecutor.exe` from `main`. **Run elevated (administrator); .NET 8 Desktop Runtime (x64).**

## What's on this repo

This repo hosts **only the built runtime**, not source:

- `PhantomExecutor.exe` — single-file x64 app + loose runtime layout when built locally
- `versions.txt` — current version, used for self-update checks
- `Readme.md`, `changelog.md`
- `.github/workflows/release.yml` — automatic GitHub Releases

**Source is not here** — it's kept separately (your private Discord). Nothing on this repo builds the app.

## Runtime + automatic updates

Repo: **https://github.com/GalaxyFSRP1/PhantomExecutor**

- **Self-update:** the app reads `versions.txt` on `main` (falls back to GitHub Releases `tag_name`);
  silent check on startup + `check update`. `apply update` downloads `PhantomExecutor.exe`, writes
  `apply-update.cmd`, swaps + restarts. Honest results; no token. (Releases are also published.)
- **FluxusZ runtime:** real injection needs `Bin\F\FluxusZ.dll` + `Bin\F\Injector.exe`. Provided by Quorum
  `AutoUpdate()` + local restores (`Downloads\QuorumAPI\Bin\F`, `injector\Bin\F`, app `Bin\F`, `QUORUM_HOME`);
  **`repair backend`** in-app. **Not hosted on this repo.** Quorum's `AutoUpdate()` has no URL override;
  nothing repoints Quorum internals.
- **Still required:** admin + live `RobloxPlayerBeta` + network + FluxusZ restored. Nothing faked.

## Features

Fully custom sharp UI (warm-black + amber, no stock chrome, no generic dark-SaaS look), sidebar
home / executor / clients. Luau editor + output; attach / execute / **run (attach+exec)** /
**exec selection** (Ctrl+Shift+Enter) / inject popup / **sUNC check** / kill; **find & replace**
(Ctrl+F / Ctrl+H); **recent files**; **script hub**; snippets + **save snippet**; workspace + autoexec;
word-wrap; font size; drag-drop; output timestamps / copy / autoscroll / clear / save; diagnostics;
repair backend; **session persistence**; per-PID client manager + kill selected / kill all;
**auto-attach**; **GitHub self-update**; keyboard shortcuts. Built-in Lua API injected before every
script: `appendfile`, `isfile`, `getcustomasset`, `decompile`, `replicatesignal` + `Phantom.*`.
See `changelog.md`.

## Build (local, source required)

```powershell
dotnet build injector\PhantomExecutor.csproj -c Release
powershell -ExecutionPolicy Bypass -File injector\publish.ps1   # -> injector\dist\PhantomExecutor\PhantomExecutor.exe
```

## Third-party

- **Quorum API** (`QuorumAPI.dll`), **FluxusZ** (`FluxusZ.dll`, `Injector.exe`), **Json.NET** — third-party, not this app's code.
- Real injection into a live Roblox client is outside Roblox's Terms of Service; use only where authorized.
