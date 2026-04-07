# ProjectTracker

A lightweight project & task tracker (single-page React app, password-gated, with cloud sync via GitHub).

Live: https://jiahui-peng.github.io/ProjectTracker/

## How it works

- **`main` branch** → holds `index.html`. Served by GitHub Pages. Contains **no data**.
- **`db` branch** → holds `data.json`. **Not** served by Pages. Read/written only via the GitHub Contents API using your Personal Access Token. The repo is private, so without a valid token nobody can read this branch.
- **Browser localStorage** → working copy. The React app reads/writes here directly. The sync layer mirrors it to/from the `db` branch automatically.

The result: open the app on any device → enter password → enter token (one time per device) → see your latest data → edit → it auto-saves to the cloud.

## First-time setup (per device)

1. Open https://jiahui-peng.github.io/ProjectTracker/
2. Enter the password (default: `dudu2026`)
3. You'll be prompted to set up sync. Click ⚙ in the top-right.
4. Create a Personal Access Token at https://github.com/settings/personal-access-tokens/new with these settings:
   - **Token name**: `ProjectTracker sync`
   - **Expiration**: your choice (longer = less rotation hassle)
   - **Repository access**: Only select repositories → `ProjectTracker`
   - **Repository permissions** → **Contents: Read and write** (everything else can stay at "No access")
5. Generate, copy the `github_pat_…` string, paste into the settings panel, click "保存 token 并同步".
6. The app reloads and shows your latest data from the cloud.

## Floating top-right bar

| Button | What it does |
|---|---|
| ● (sync dot) | Sync status: green = synced · orange (pulsing) = saving · red = error · grey = no token |
| ⚙ | Open sync settings (token, sync now, clear token) |
| 🔑 | Change password |
| ⏻ | Log out (requires password again next visit; does NOT clear token) |

## Sync behavior

- Every change auto-saves locally **immediately**, then pushes to the `db` branch after a 1.5-second debounce.
- On page load, the app first pulls the latest `data.json` from `db` so you always start with the newest data.
- **Conflict policy**: last write wins, with a warning. If two devices edit at once, the slower device gets a confirm dialog: overwrite remote with local, or discard local and reload remote.
- All sync activity creates commits on the `db` branch — that branch's history is your data history. To reset: roll back the branch.

## Security caveats

- **The password gate is obfuscation, not security.** SHA-256 hash is in `index.html` and the page is served publicly. Don't share the URL.
- **Your PAT is stored in the browser's localStorage.** Anyone with access to your unlocked browser profile can read it. Use a fine-grained token scoped only to this repo so the blast radius is small.
- **The `db` branch is the source of truth.** Anyone who exfiltrates your token can read AND modify your data. Revoke the token immediately if you suspect compromise.

## Rotating the *initial* default password

The committed default hash lives near the top of `index.html`:

```js
const PT_DEFAULT_HASH = "19e9f4d83e464a8c704905c8ee8705e8420950940706b614b1499ab4158f2183";
```

Generate a new one and replace it:

```bash
echo -n "newpassword" | sha256sum
```

Users who've already changed their password from inside the app keep their custom hash (stored under `localStorage` key `project-tracker-pwhash`).

## localStorage keys used

| Key | What |
|---|---|
| `project-tracker-data` | App data (projects, tasks, trash) — kept in sync with `db/data.json` |
| `project-tracker-auth` | `"1"` if password has been entered |
| `project-tracker-pwhash` | Custom password hash (overrides default) |
| `project-tracker-gh-token` | Your GitHub PAT |
| `project-tracker-gh-sha` | Last known SHA of `data.json` (for conflict detection) |
