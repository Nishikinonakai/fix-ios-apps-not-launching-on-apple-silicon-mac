# Fix: iOS apps won't launch (click does nothing) on Apple Silicon Macs

**English** | [简体中文](README.zh-Hans.md) | [繁體中文](README.zh-Hant.md)

> **TL;DR** — A corrupt machine-level FairPlay keybag database
> (`/private/var/db/fpsd/SC Info/SC Info.sidb`) silently kills **every** iOS app at
> launch, and macOS's own auto-repair can never heal it because it keeps rewriting
> the same corrupt file. The fix: move that folder aside, reboot, launch the app
> **twice**. No reinstall, no SIP changes, no data loss, fully reversible.

```bash
sudo mv "/private/var/db/fpsd/SC Info" "/private/var/db/fpsd/SC Info.bak-$(date +%Y%m%d)"
# reboot, then launch your iOS app twice (first attempt still fails — that's expected)
```

This bug haunted my M1 MacBook Pro for **21 months** (late 2024 → mid 2026),
survived a macOS 13 → 15 major upgrade, and matched dozens of unresolved forum
threads in multiple languages. If you found this page from one of those threads:
this is very likely your fix, and you can verify it *before* touching anything —
see [Confirm you have this exact problem](#confirm-you-have-this-exact-problem).

---

## Symptoms

- You click an iOS/iPadOS app (installed from the Mac App Store) and **nothing
  happens**. The icon may bounce once; no window, no error dialog, nothing.
- **Every** iOS app on the machine is affected. Regular Mac apps are fine.
- Downloading iOS apps from the App Store still **works** — they just won't launch.
- None of the usual advice helps: reinstalling the app, rebooting, signing out/in
  of the App Store, Safe Mode, creating a new user, or even **upgrading macOS to a
  new major version**.
- Apple Music / Apple TV+ DRM playback still works fine (it uses a different
  FairPlay path).
- In Terminal, `open /Applications/YouriOSApp.app` prints:

  ```
  _LSOpenURLsWithCompletionHandler() failed with error -10671.
  ```

  (`-10671` is a private LaunchServices error code — it does not exist in the
  public headers, which is why searching for it finds nothing useful.)

## Confirm you have this exact problem

Run this in Terminal (no sudo needed for most setups), then click your iOS app once:

```bash
/usr/bin/log stream --predicate 'eventMessage CONTAINS "FAIRPLAY" OR eventMessage CONTAINS "fairplayOpen" OR eventMessage CONTAINS "set_code_unprotect"'
```

> **Note the full path `/usr/bin/log`** — in zsh (the default macOS shell), plain
> `log` hits a zsh *builtin* and fails with `too many arguments`, which makes it
> look like logging itself is broken. It isn't.

If you see lines like these the moment the app dies, you have this problem:

```
kernel: (IOTextEncryptionFamily) AppleFairplayTextCrypterSession::fairplayOpen() failed, error -42005
kernel: set_code_unprotect: unable to create decrypter com.apple.unfree, kr=-536870207
kernel: proc 34844: set_code_unprotect() error 10 for file "YourApp"
launchd: ... xpcproxy exited due to EXEC_EXIT_REASON_FAIRPLAY_DECRYPT
```

Translation: the kernel spawned your app, tried to open a FairPlay (App Store DRM)
decryption session for its encrypted executable, failed (`kr=-536870207` =
`kIOReturnNotPrivileged`), and killed the process ~36 ms after birth. That's why
it *looks* like "nothing happens".

## The fix

Three steps. Reversible. Verified on macOS 15 Sequoia (Apple Silicon).

**1. Move the corrupt keybag database aside** (admin password required):

```bash
sudo mv "/private/var/db/fpsd/SC Info" "/private/var/db/fpsd/SC Info.bak-$(date +%Y%m%d)"
```

**2. Reboot.**

**3. Launch your iOS app — twice.**

- The **first** launch after reboot still fails. This is expected: the failure
  triggers macOS's keybag repair, which now — with the corrupt file out of the
  way — rebuilds a *fresh* keybag from Apple's servers (takes ~10–30 s; needs
  internet and an App Store login).
- The **second** launch works. 🎉

All iOS apps on the machine are fixed at once — the keybag is machine-wide.
If a particular app still doesn't open, wait 30 seconds and launch it once more
(each app's keys are added on first use), and make sure you're signed into the
App Store.

### Rollback (if you ever want it)

```bash
sudo rm -rf "/private/var/db/fpsd/SC Info"        # remove the newly rebuilt one
sudo mv "/private/var/db/fpsd/SC Info.bak-YYYYMMDD" "/private/var/db/fpsd/SC Info"
```

Once everything works you can delete the `.bak` folder — it's ~2 KB.

## Why this happens (the deep dive)

Every iOS app from the App Store ships FairPlay-encrypted (the `SC_Info/*.sinf`
files inside the bundle). On Apple Silicon Macs the kernel decrypts the app's
executable at `exec` time using keys from a machine-level keybag database:

```
/private/var/db/fpsd/
├── SC Info/SC Info.sidb   ← iOS-app keybag (THE culprit)
├── adi/                   ← media DRM (Apple Music/TV+) — separate path
├── dvp/                   ← device provisioning (a kernel data vault;
│                            not even root can touch it — you don't need to)
└── Library/Preferences/
```

When `SC Info.sidb` is corrupt:

1. Kernel can't create the decrypter → kills the app in ~36 ms
   (`EXEC_EXIT_REASON_FAIRPLAY_DECRYPT`).
2. The failure notifies `appstoreagent`, which runs a keybag repair:
   `[Repair] FairPlay sync keybag notification → Keybag refresh complete`.
3. The repair **rewrites the same corrupt database** (you can watch the file's
   mtime change on every launch attempt) — but it never becomes valid.
4. Loop forever. The system *thinks* it repaired itself; every launch dies.

This architecture also explains why nothing else works:

| What people try | Why it can't work |
|---|---|
| Reinstalling the app | Touches the app bundle, not the machine keybag |
| App Store sign-out/in | Account layer is healthy — corruption is below it |
| New macOS user | Keybag is machine-wide, not per-user |
| Safe Mode | Doesn't rebuild `/private/var/db` |
| **macOS major upgrade** | Replaces the *system* volume; `/private/var/db` lives on the *data* volume and is preserved |
| Erase & restore from backup | A full-volume restore can carry the corrupt file right back |
| Erase & clean install | **Does** work — which is why forums sometimes report it — but it's a nuke for what is actually a 2 KB file |

After the fix, you can see the difference in the logs: the first post-fix launch
fails with `-42004` instead of `-42005` and survives ~1.5 s instead of 36 ms
(the rebuild is happening), and the second launch just… runs.

What corrupted it in the first place? Unknown — on my machine the surrounding
timestamps pointed to a single moment in late September 2024 (possibly an
interrupted write during an update or power event). If you know a reproducible
cause, please open an issue.

## FAQ

**Is this safe?**
Yes. You're renaming a machine-local *cache of DRM keys* that macOS rebuilds on
demand from Apple's servers. No personal data, no app data, no account state is
touched. The command is a rename, not a delete, so it's fully reversible.

**Do I need to disable SIP?**
No. `SC Info` is the one child of `fpsd` that root *can* move. (The `fpsd` root
and `dvp` are kernel-protected data vaults — attempts to move them fail with
`Operation not permitted` even as root. You don't need them.)

**Will this deauthorize Apple Music / TV+?**
No. Media DRM uses the separate `adi` path, which this fix doesn't touch.
(On my machine, media DRM worked fine throughout while every iOS app was dead —
that contrast is itself a diagnostic hint.)

**Which macOS versions?**
Root-caused and verified on macOS 15 Sequoia (15.7.7) on an M1 Pro. The same
store and mechanism exist on macOS 12–15+; the bug on this machine originated
under macOS 13 Ventura and survived to 15 unchanged, so the fix should apply
across versions. Reports welcome.

**My logs show a different FairPlay error / this didn't fix it.**
Then your keybag is probably fine and you have a different problem (e.g., actual
account issues, MDM restrictions, or a non-App-Store app). The diagnosis section
above is the gate: only apply the fix if you see `EXEC_EXIT_REASON_FAIRPLAY_DECRYPT`.

## Backstory

iOS apps on my M1 MacBook Pro silently stopped launching around October 2024.
I only realized the scale of it a year later when I tried to install a new app
and it wouldn't open — then discovered *no* iOS app would. Forums in English,
Chinese and Japanese described the identical symptom for years; the only
"solution" anyone reported was a full erase-and-install without restoring from
backup. The actual cause turned out to be one 2 KB corrupt database file.

The diagnosis was done in one evening session with
[Claude Code](https://claude.com/claude-code) (Claude Fable 5) driving: from
`open`'s useless private error code, through unified-log forensics to the kernel
kill reason, ruling out the proxy / account / SIP / iOSSupport-runtime theories
one by one, and finally cornering the corrupt file by its timestamps. These docs
were co-written with Claude.

## Search keywords

<sub>So people can actually find this page:</sub>

```
iOS apps won't open on Mac · iOS app does nothing when clicked macOS · iPhone app
not launching on Apple Silicon M1 M2 M3 M4 · _LSOpenURLsWithCompletionHandler()
failed with error -10671 · EXEC_EXIT_REASON_FAIRPLAY_DECRYPT ·
AppleFairplayTextCrypterSession::fairplayOpen() failed, error -42005 · -42004 ·
set_code_unprotect: unable to create decrypter com.apple.unfree ·
kr=-536870207 · SC Info.sidb · fpsd · iOS App 在 Mac 上无法打开 点击没反应 ·
Mac 打不开 iOS 应用 · iOSアプリ Macで起動しない
```

## License

[CC BY 4.0](LICENSE) — share and adapt freely, with attribution.
