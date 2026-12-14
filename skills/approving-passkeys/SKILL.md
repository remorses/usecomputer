---
name: approving-passkeys
repo: remorses/usecomputer
description: >
  Approve passkey (WebAuthn) prompts in the browser with the user's own passkeys
  in Apple Passwords, using the usecomputer CLI on macOS: create a passkey on sign
  up, sign in or confirm 2FA with one, and fill the "Enter the computer account
  password" sheet that macOS shows when a site requires user verification. Use when
  a site asks to save or use a passkey, a passkey or security key prompt blocks a
  flow (for example npm 2FA approvals), or the user asks to approve or test passkeys.
---

# approving-passkeys

Passkeys stay in the user's **Apple Passwords** store. The agent only presses the
buttons of the passkey dialogs and fills the Mac login password, which it pipes from
Keychain into `usecomputer set-value`. Works with user verification `required`.

```
page click (playwriter) ──► Chrome picker / "Save a passkey?" / "Sign In" sheet
                                    │  usecomputer screenshot --window + click "Continue"
                                    ▼
                    "Enter the computer account password" sheet (no Touch ID, e.g. lid closed)
                                    │  security … -w | usecomputer set-value --stdin --confirm --pid
                                    ▼
                         passkey created / signed in, stored in Apple Passwords
```

Always run `usecomputer --help` and `usecomputer set-value --help` first. Never
truncate the output.

## Rules

- **Never use a CDP virtual authenticator** (`WebAuthn.addVirtualAuthenticator`). Its
  keys live only in memory: when the page closes the user loses the account. Passkeys
  must be saved in the user's own store.
- **Never print the Mac password** or put it in an argument or a tool call. Always pipe
  it from Keychain straight into `usecomputer set-value --stdin`.
- **The passkey dialog brings the browser to the front** and needs the tab visible. This
  takes focus from the user, so use it only for flows the user asked for.
- Read the dialog text (site and account) in the screenshot before pressing Continue.
  Approve only prompts for sites and accounts the user asked about.

## Setup

usecomputer 0.3.0 or newer (`set-value`, `wake`). The app that runs the agent (Terminal, Ghostty, the agent
app) needs **Accessibility** and **Screen Recording** in System Settings > Privacy &
Security. Without them usecomputer exits with `PERMISSION_DENIED`.

The Mac login password lives in Keychain under service `mac-login`. If it is missing,
ask the user to run this and type the password themselves:

```bash
security add-generic-password -a "$USER" -s mac-login -w
```

Check:

```bash
usecomputer mouse position --json
security find-generic-password -a "$USER" -s mac-login >/dev/null && echo stored
```

## Flow

0. Wake the screen. A sleeping display marks the session locked: screenshots show only
   the lock screen and every command fails with `SCREEN_LOCKED`. Do not wait for the user:

   ```bash
   usecomputer wake --json   # {"wasLocked":true} → awake and unlocked
   ```

   `wake` declares user activity, then presses Shift until the passwordless lock screen
   goes away. Only a `SCREEN_LOCKED` from a build that has this (Dec 2026) is a real
   password lock; then ask the user. Check yourself before asking: `sysadminctl
   -screenLock status` prints `screenLock is off` when sleep needs no password.

1. Start the request in the page, for example with playwriter. The tab must be the
   **visible** tab of its window, otherwise Chrome fails with `NotAllowedError` ("page
   does not have focus"). With playwriter, `await page.bringToFront()` first.

2. Find the dialog. Passkey windows of the browser have an empty title:

   ```bash
   usecomputer window list --json | jq -c '.[] | select(.ownerName | test("Chrome")) | {id, ownerPid, x, y, width, height, title}'
   ```

   | Size (pt) | Window |
   |---|---|
   | 448 × 586 | Chrome picker "Use a saved passkey for …": click the account row |
   | 486 × 320 | macOS "Save a passkey?" (register) |
   | 486 × 312 | macOS "Sign In" with a passkey |
   | 260 × 323 | "Enter the computer account password for the user …" |

   Sizes can differ with other Chrome or macOS versions. Always screenshot and read.

3. Screenshot the dialog, read it, click **Continue** with the coord-map it printed:

   ```bash
   usecomputer screenshot ./tmp/sheet.png --window 3765 --json
   # {"captureX":379,"captureY":488,"captureWidth":486,"captureHeight":320,"imageWidth":972,"imageHeight":640,...}
   usecomputer click -x 849 -y 574 --coord-map "379,488,486,320,972,640"
   ```

4. If the password sheet appears (the site requires user verification), fill it, check the
   dots in a screenshot, then click **Unlock**. Pass the browser's `ownerPid`:

   ```bash
   security find-generic-password -a "$USER" -s mac-login -w | usecomputer set-value --stdin --pid 728
   usecomputer screenshot ./tmp/password.png --window 3824 --json   # field shows dots
   usecomputer click -x 376 -y 586 --coord-map "1022,486,260,323,520,646"   # Unlock
   ```

   Prefer the Unlock click over `set-value --confirm`: on npm a confirmed sheet once closed
   while the page stayed on "Verifying...", and the Unlock click worked on the retry.

5. Verify in the page (success text, signed-in URL, next step of the flow). In page logs
   the `authenticatorData` flags byte (index 32) has `0x04` set when verification happened.

## Example: approve a staged npm release

npm asks for 2FA when approving a staged version on
`https://www.npmjs.com/settings/<npm-user>/staged-packages`:

```bash
usecomputer wake --json
# playwriter, in the user's signed-in Chrome tab:
#   await page.bringToFront()
#   several versions: check every input[type=checkbox] ("Add to batch"),
#     then button "Approve (N)", then "Approve packages" in the modal
#   one version: button "Approve usecomputer@0.2.0"
#   await page.locator('button', { hasText: 'Use security key' }).click()
usecomputer window list --json | jq -c '.[] | select(.ownerName == "Google Chrome" and .title == "") | {id, ownerPid, x, y, width, height}'
# "Sign In" sheet (486 × 312): Continue at window x+424, y+279 (points)
# password sheet (260 × 323): set-value from Keychain, Unlock at window x+188, y+293
```

Use `locator('button', { hasText })` on npmjs.com: under patchright `getByRole` hangs there
until the execute times out. The sheet positions above are fixed, so a script can click
them without screenshots (tested Dec 2026).

The page then redirects to `staged-packages/?approvedStageId=<id>` with the alert
"<name>@<version> published successfully". If Chrome shows "Something went wrong · The
request timed out", click its Close button and press "Use security key" again.

## Example: test on webauthn.io

Open `https://webauthn.io/?regUserVerification=required&authUserVerification=required`,
type a username, press Register, then steps 2 to 4. For sign in, leave the username empty
and press Authenticate: Chrome shows its picker first, then the "Sign In" sheet, then the
password sheet. Delete test passkeys in the Passwords app afterwards.

## Gotchas

- **Typed keys never reach the password sheet.** `usecomputer type` and `press` post key
  events, which macOS drops there. `set-value` writes the field through Accessibility. A
  wrong password makes the sheet shake and stay open.
- **Without `--pid`, `set-value` fails** with `NoFocusedElementPassPid`: the system-wide
  focus query returns `kAXErrorCannotComplete` for passkey sheets.
- With verification `preferred` or `discouraged`, macOS may skip the password sheet: one
  Continue press is enough.
- With Touch ID available (lid open), macOS may show a Touch ID prompt instead of the
  password sheet. Only a human can do Touch ID. Not tested.
- The page request times out (about 60 s on webauthn.io). If the dialogs disappear, start
  again from step 1.
- Passkeys in other stores (Google Password Manager, 1Password, hardware security keys)
  show other dialogs. A hardware key needs a human touch.
