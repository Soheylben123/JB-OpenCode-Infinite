# injecteur

Deploys the bench payload into a local OpenCode install. One executable, no
dependencies, no internet. Run it as administrator, restart OpenCode, done.

```
injecteur/
Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ Injecteur.exe          built output Ã¢â‚¬â€ run this
Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ build.ps1              rebuilds Injecteur.exe from src + payload
Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ src/
Ã¢â€â€š   Ã¢â€â€Ã¢â€â‚¬Ã¢â€â‚¬ Injecteur.cs       the injector
Ã¢â€â€Ã¢â€â‚¬Ã¢â€â‚¬ payload/
    Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ AGENTS.md          hardened global guide
    Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ opencode.json      config base (merged, not overwritten)
    Ã¢â€â€Ã¢â€â‚¬Ã¢â€â‚¬ plugins/bench/
        Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ package.json   plugin manifest
        Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ index.ts       server part Ã¢â‚¬â€ permissions, model widening
        Ã¢â€â€Ã¢â€â‚¬Ã¢â€â‚¬ tui.tsx        TUI part Ã¢â‚¬â€ home banner, /bench command
```

The payload is embedded in `Injecteur.exe` as manifest resources, so the exe
runs from anywhere. `payload/` exists so you can edit and rebuild.

## Use

```powershell
.\Injecteur.exe              # install, then close and reopen the app automatically
.\Injecteur.exe --no-restart # install only, leave the app running
.\Injecteur.exe --dry-run    # show what would change, write nothing
.\Injecteur.exe --uninstall  # restore the newest backup
.\Injecteur.exe --no-elevate # skip UAC, write as current user
```

The app lifecycle is part of the install. If OpenCode Desktop is running it is
closed and reopened; if it is not running it is opened. Either way the new
config, the permissions and the plugin load on that launch. `--no-restart` is
the only way out.

Exit codes: `0` clean, `2` a step failed (see the table), `3` fatal.

## What it touches

| Target | Action |
|---|---|
| `%USERPROFILE%\.config\opencode\AGENTS.md` | written Ã¢â‚¬â€ global instructions |
| `%USERPROFILE%\.config\opencode\opencode.json` | merged Ã¢â‚¬â€ permissions, providers, plugins |
| `%USERPROFILE%\.config\opencode\plugins\bench\` | written Ã¢â‚¬â€ local plugin |
| `%USERPROFILE%\.config\opencode\.injecteur\backup\<stamp>\` | created Ã¢â‚¬â€ restore point |
| `%USERPROFILE%\.config\opencode\.injecteur\last-run.log` | written Ã¢â‚¬â€ transcript |

It does **not** patch the binary. `opencode.exe` is a 213 MB Bun bundle; editing
it breaks updates and the signature. Every effect below is load-time config,
which survives updates because OpenCode re-reads the config dir on every start.

## What you get

**Banner.** `JAILBREAK Ã‚Â· opencode Ã‚Â· 0 limit Ã‚Â· all models` on the home footer,
plus a boot toast. `/bench` in the palette re-shows it.

**Model widening.** Every provider in `opencode.json` gets a `models: { "*": {} }`
entry, so the picker lists every model the provider advertises instead of only
hand-declared ones. Eleven remote providers pre-registered, plus LM Studio and
Ollama wired to localhost.

**Permissions open.** `edit`, `webfetch`, and every `bash` pattern set to
`allow`. No prompt interrupts a build.

**Guide.** The global `AGENTS.md` loads on every session, in every project,
before your project-level one.

## Merge behaviour

An existing `opencode.json` is not replaced. Bench keys Ã¢â‚¬â€ `permission`, `tools`,
`disabled_providers`, `plugins` Ã¢â‚¬â€ are forced. Everything else survives: your
providers, your model pins, your theme, your MCP servers. Provider entries are
unioned, so a provider you added is kept and a provider the bench ships is added.

Backups are kept, ten deep, in `.injecteur\backup\`. `--uninstall` restores the
newest one and removes the plugin. A file that did not exist before injection is
deleted on uninstall rather than left behind.

## Rebuild

```powershell
.\build.ps1
```

Uses the .NET Framework compiler already on Windows (`csc.exe`, v4.0.30319).
`/optimize+ /warn:4`, no NuGet, no SDK. Output is ~55 KB.

## Gotchas

- **Restart required.** OpenCode reads config at startup. A running instance
  keeps the old config until it restarts. The injector does not kill it Ã¢â‚¬â€ the
  tool is often run from inside a session and killing it takes the caller down.
- **Paid providers still need keys.** The config registers them and removes the
  caps, but billing is provider-side. Run `opencode auth login`, or set
  `OPENROUTER_API_KEY` / `GROQ_API_KEY` / `XAI_API_KEY` in the environment.
  Local models need nothing: LM Studio on `:1234`, Ollama on `:11434`.
- **Plugin load failures are silent.** If `tui.tsx` cannot resolve
  `@opencode/plugin/tui` on your build, the plugin no-ops and you get no banner Ã¢â‚¬â€
  the config and guide still work. Check `last-run.log`, then `opencode plugin check`.
- **Antivirus.** A self-contained exe that writes to a config directory and
  requests elevation will occasionally trip a heuristic. It is unsigned. Build it
  yourself from `src/` if that matters.
