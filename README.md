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

## BONUS: Run local bun scripts against the production (Heroku) database

Useful when data files (CSVs, fixtures) exist only on your machine, or the script
isn't part of the deployed slug. The trick is pointing `DATABASE_URL` at production
for one shell session — but your DB connection code must get SSL right first.

### 1. Make your connection code SSL-aware (once per project)

Heroku Postgres **requires SSL**; local Postgres usually speaks plaintext. Don't gate
SSL on `NODE_ENV` — it breaks the moment that var isn't set. Decide from the
`DATABASE_URL` host instead, so every script works against any database unchanged.

**`src/db/ssl.ts`** — single source of truth:

```ts
// SSL decided by the DATABASE_URL host — never NODE_ENV.
// Managed Postgres (Heroku, RDS, Neon) requires SSL; localhost doesn't.
// Set DB_SSL=false to force it off for a remote plaintext DB.
const dbUrl = process.env.DATABASE_URL ?? "";

export const isLocalDatabase =
  dbUrl === "" || /@(localhost|127\.0\.0\.1|\[::1\])[:/]/.test(dbUrl);

export const sslConfig =
  process.env.DB_SSL === "false" || isLocalDatabase
    ? false
    : { rejectUnauthorized: false };
```

Use it in **every** place a client is created (example: postgres.js):

```ts
import postgres from "postgres";
import { sslConfig } from "./ssl";

const sql = postgres(process.env.DATABASE_URL!, {
  max: 1,
  ssl: sslConfig,
});
```

If the project uses drizzle-kit, mirror it in `drizzle.config.ts` (drizzle-kit only
accepts `ssl` on the host/port credentials form, not with `url`):

```ts
import { defineConfig } from "drizzle-kit";
import { isLocalDatabase } from "./src/db/ssl";

const remoteCredentials = () => {
  const url = new URL(process.env.DATABASE_URL!);
  return {
    host: url.hostname,
    port: Number(url.port) || 5432,
    user: decodeURIComponent(url.username),
    password: decodeURIComponent(url.password),
    database: url.pathname.slice(1),
    ssl: { rejectUnauthorized: false },
  };
};

export default defineConfig({
  // ...schema, out, dialect...
  dbCredentials: isLocalDatabase
    ? { url: process.env.DATABASE_URL! }
    : remoteCredentials(),
});
```

### 2. Point the shell at production and run

```powershell
# Session-only: nothing is saved anywhere
$env:DATABASE_URL = heroku config:get DATABASE_URL -a your-app-name

# Run any db script — SSL switches on automatically (host isn't localhost)
bun run db:seed:public

# IMPORTANT: point back at local when done
$env:DATABASE_URL = $null
```

### ⚠️ Safety notes

- **This is the real production database.** Take a backup first:
  ```powershell
  heroku pg:backups:capture -a your-app-name
  ```
- The env var only lives in the current PowerShell window — close it or `$null` it
  and you're back on local.
- Guard destructive scripts (truncates, resets) so they refuse to run against a
  non-local host unless an explicit override flag is set.
