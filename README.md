# ProjectTracker

A lightweight project & task tracker (single-page React app, all client-side, data in `localStorage`).

Live: https://jiahui-peng.github.io/ProjectTracker/

## Access

The site is gated by a client-side password screen.

- Default password: **`dudu2026`**
- Once unlocked, the app remembers the session in `localStorage` (no need to re-enter on next visit, even after closing the browser).
- Use the **⏻** button (top-right) to log out.
- Use the **🔑** button (top-right) to change the password from inside the app.

> **Security note:** the password is enforced entirely in the browser. The SHA-256 hash is embedded in `index.html`, so anyone with access to the source can read it. This is **obfuscation**, not real security — do not store sensitive data here.

## Data

All app data is stored in the browser under the `localStorage` key `project-tracker-data`. This is forward/backward compatible with the original `project-tracker-app.html` and `project-tracker-v2.html` standalone files.

### Rotating the *initial* default password

The committed default hash lives near the top of `index.html`:

```js
const PT_DEFAULT_HASH = "19e9f4d83e464a8c704905c8ee8705e8420950940706b614b1499ab4158f2183";
```

To change it, generate a new hash and replace the constant:

```bash
echo -n "newpassword" | sha256sum
```

Users who have already changed the password from inside the app will keep their custom hash (stored under `localStorage` key `project-tracker-pwhash`) — the default only applies to new visitors or after `localStorage` is cleared.
