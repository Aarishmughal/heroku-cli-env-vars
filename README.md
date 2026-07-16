# Heroku Deployment — Setting Environment Variables via CLI (Windows / PowerShell)

> **Updated July 2026.** The old `heroku config:push` command came from the community
> **heroku-config** plugin, which no longer installs on current Heroku CLI versions
> (`Error: plugin is invalid`). Use the PowerShell script below instead — no plugin needed.

## 1. Prerequisites

- Install the Heroku CLI & Git: [https://devcenter.heroku.com/articles/heroku-cli](https://devcenter.heroku.com/articles/heroku-cli)
- Keep the CLI current (old CLIs cause plugin/command problems):

  ```powershell
  heroku update
  ```

- Log in:

  ```powershell
  heroku login
  ```

## 2. Create a production env file — never push your dev `.env`

Pushing a dev `.env` wholesale sets things like `NODE_ENV=development` in production,
which can break SSL, error handling, and more. Keep a separate `.env.production`:

- ✅ `NODE_ENV=production`
- ✅ Real secrets — generate strong ones, don't reuse dev placeholders:

  ```powershell
  # 64-char random hex, e.g. for JWT_SECRET
  bun -e "import { randomBytes } from 'node:crypto'; console.log(randomBytes(32).toString('hex'))"
  ```

- ❌ **No `PORT`** — Heroku assigns it dynamically
- ❌ **No `DATABASE_URL`** — the Heroku Postgres add-on sets it
- ❌ No `*_TEST` URLs or localhost values

Add it to `.gitignore`:

```gitignore
.env
.env.production
```

## 3. Save the push script

Save this as `heroku-env-push.ps1` in the project root (gitignore it too, or keep it — it holds no secrets):

```powershell
<#
.SYNOPSIS
  Push all variables from a .env file to a Heroku app's config vars (no plugin required).
.EXAMPLE
  .\heroku-env-push.ps1 -App my-app
  .\heroku-env-push.ps1 -App my-app -EnvFile .env.production
  .\heroku-env-push.ps1 -App my-app -DryRun
#>
param(
    [Parameter(Mandatory)]
    [string]$App,

    [string]$EnvFile = ".env",

    [switch]$DryRun
)

$ErrorActionPreference = 'Stop'

if (-not (Get-Command heroku -ErrorAction SilentlyContinue)) {
    throw "heroku CLI not found on PATH. Install it: https://devcenter.heroku.com/articles/heroku-cli"
}
if (-not (Test-Path $EnvFile)) {
    throw "Env file not found: $EnvFile"
}

# Parse .env -> KEY=value pairs
$pairs = Get-Content -Path $EnvFile |
    ForEach-Object { ($_ -replace '^\s*export\s+', '').Trim() } |
    Where-Object { $_ -and $_ -notmatch '^#' -and $_ -match '=' } |
    ForEach-Object {
        $key, $val = $_ -split '=', 2
        $key = $key.Trim()
        $val = $val.Trim()
        # strip one pair of surrounding quotes, if present
        if ($val -match '^"(.*)"$' -or $val -match "^'(.*)'$") { $val = $matches[1] }
        "$key=$val"
    }

if (-not $pairs) { throw "No variables found in $EnvFile" }

Write-Host "Found $($pairs.Count) variable(s) in '$EnvFile' for app '$App':" -ForegroundColor Cyan
$pairs | ForEach-Object { Write-Host "  $(($_ -split '=', 2)[0])" }

if ($DryRun) {
    Write-Host "`nDry run - nothing sent." -ForegroundColor Yellow
    return
}

Write-Host "`nPushing to Heroku app '$App'..." -ForegroundColor Cyan
heroku config:set @pairs -a $App
Write-Host "Done." -ForegroundColor Green
```

What it handles: comment/blank lines, `export ` prefixes, values containing `=`
(connection strings, base64), quoted values (`KEY="x"` → `x`), and it prints **only
key names** — secrets never hit your terminal history.

## 4. Run it

Open PowerShell in the project folder (Shift + Right-click → "Open PowerShell window here"):

```powershell
# Preview what would be pushed (names only, nothing sent)
.\heroku-env-push.ps1 -App my-app -EnvFile .env.production -DryRun

# Push for real
.\heroku-env-push.ps1 -App my-app -EnvFile .env.production
```

**If you get "running scripts is disabled on this system"**, either run it one-off:

```powershell
powershell -ExecutionPolicy Bypass -File .\heroku-env-push.ps1 -App my-app -EnvFile .env.production
```

…or allow locally created scripts permanently (no admin needed):

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

> Setting config vars restarts the app and re-runs the release phase automatically.

## 5. Verify

```powershell
heroku config -a my-app                   # all vars with values
heroku config:get JWT_SECRET -a my-app    # a single var
```

**Trust the CLI over the dashboard.** The dashboard is a single-page app and can
render a stale/incomplete list (often caused by browser extensions). If it looks
empty, hard-reload (`Ctrl+Shift+R`) or check in an incognito window — the CLI
queries the same API the platform actually uses.

## 6. Managing individual vars later

```powershell
heroku config:set KEY=value -a my-app     # add / update one
heroku config:unset KEY -a my-app         # remove one
```

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| `config:push is not a heroku command` | The heroku-config plugin is gone/broken — use the script above. |
| `plugins:install heroku-config` → `plugin is invalid` | Plugin is incompatible with modern CLI — use the script above. |
| Script blocked: "running scripts is disabled" | Execution policy — see step 4. |
| Vars pushed but dashboard looks empty | Dashboard rendering issue — hard reload / incognito; verify with `heroku config -a my-app`. |
| App breaks after pushing vars | You probably pushed dev values (`NODE_ENV=development`, `PORT`, localhost URLs). Fix with `heroku config:set NODE_ENV=production -a my-app` and `heroku config:unset PORT ... -a my-app`. |
