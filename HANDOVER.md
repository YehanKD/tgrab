# tgrab — handover

Everything a new agent needs to work on this project without re-discovering it.
Written 2026-11-28 by the agent that built it, after a week of real use,
2109 corrupted downloads, two bans-or-not-bans, and several wrong diagnoses
(documented in §7 so they are not repeated).

---

## 1. What it is

A native Telegram media archiver: logs in as a user account, lists a channel's
media, downloads it in parallel to disk, and forwards selected messages to
another chat. Rust + `egui`/`eframe` (immediate-mode GUI), Telegram access via
`grammers` 0.12.

Owner: Yehan (GitHub `YehanKD`). Repo is public, releases carry macOS/Windows/
Linux builds.

Current version: **0.1.4** (tag `v0.1.4`, released). Four commits on `main`
after that tag are **unreleased** — see §12.

---

## 2. Absolute paths

| What | Path |
|---|---|
| Repo | `/home/yehan/Work/tgrab` |
| Installed binary | `/home/yehan/.local/bin/tgrab` |
| Menu launcher wrapper | `/home/yehan/.local/bin/tgrab-run` (redirects output to the log) |
| Desktop entry | `/home/yehan/.local/share/applications/tgrab.desktop` |
| Icons | `/home/yehan/.local/share/icons/hicolor/{256x256,512x512}/apps/tgrab.png` |
| Runtime config | `/home/yehan/.config/tgrab/config.json` |
| Session (SQLite, login) | `/home/yehan/.config/tgrab/session.db` |
| Cached chat list | `/home/yehan/.config/tgrab/chats.txt` |
| Log | `/home/yehan/.cache/tgrab.log` (append-only, **no timestamps**) |
| Downloads | `/home/yehan/Downloads/tgrab/<chat name>/` (~27 GB present) |
| File-name pattern | `<msg_id>__<sanitized name>` e.g. `1049__doc_1049.mp4` |
| Verifier CLI | `/home/yehan/.local/bin/tgrab-verify` → `scripts/verify-downloads.py` |
| Probe CLI | `/home/yehan/Work/tgrab/target/release/probe` (source `src/bin/probe.rs`) |

Config on this machine:

```json
{"api_id":"2040","api_hash":"b18441a1ff607e10a989891a5462e627",
 "phone":"+947****0444","out_dir":"/home/yehan/Downloads/tgrab",
 "parts":6,"concurrent":6}
```

`api_id 2040` is Telegram Desktop's public API id — that is what the official
client uses, and it is what this tool uses. Nothing here is a private app.

---

## 3. Repo layout

```
src/main.rs        ~50 KB  eframe UI: login screen, chat list, media table,
                           queue panel, pause button, throughput readout
src/model.rs       ~2.7 KB Cmd (UI->worker) and Ev (worker->UI) enums,
                           QState, and the global PAUSED AtomicBool
src/tg.rs          ~49 KB  the worker thread: session, login (QR/phone/2FA),
                           dialog listing, media scan, download, forward
src/bin/probe.rs   ~6.5 KB headless diagnostic: opens a COPY of the session and
                           reports exactly what upload.getFile answers
scripts/verify-downloads.py  finds downloads whose chunks are zero-filled
scripts/macos-bundle.sh      builds the .app + .dmg
.github/workflows/linux.yml  AppImage (ubuntu-22.04, appimagetool)
.github/workflows/windows.yml  portable exe
.github/workflows/macos.yml    universal .app/.dmg
```

Threading: the UI thread owns `App`; a dedicated worker thread owns the
`grammers` client and receives `Cmd` over `std::sync::mpsc`; it answers with
`Ev` over another channel and calls `ctx.request_repaint()`. All network work
runs on a tokio runtime created inside that worker thread.

---

## 4. The download pipeline (do not break these invariants)

Constants: `CHUNK = 512 * 1024` (Telegram's maximum for `upload.getFile`).

```
files in parallel (UI "files", default 6, clamp 1..16)
  × parts per file (UI "parts", default 6, clamp 1..16 and ≤ chunk count)
  = simultaneous 512 KiB getFile requests   (6×6 = 36)
```

Each file:

1. **Refresh the reference** — `messages.getMessages(peer, [msg_id])` before
   every attempt. `file_reference` tokens expire (~1 h); the official clients
   re-fetch on every play for this reason. Falls back to the cached media if the
   refresh fails. *(commit 76ecb2c)*
2. **Write to `<name>.part`**, `set_len(size)` on the part file, positioned
   `write_all_at` per chunk. Stale parts are removed first. *(a97c2b7)*
3. **Verify before accepting**: every 512 KiB chunk index must be marked written
   (a per-chunk `AtomicBool` bitmap), the summed byte count must equal the
   expected size, and the on-disk size must match. Only then `rename` to the
   final name. *(ddd4cdf)*
4. **Retry window**: 5 minutes wall-clock from the *first* failure of that file,
   backoff 2/3/5/8/13/21/30/60 s, each sleep clipped to the remaining time.
   `RETRY_WINDOW_SECS = 300`. *(311daf9)*
5. **Permanent failures abort immediately**: auth errors, the CDN panic path,
   and anything starting with `unavailable:`.
6. **Channel-block detection**: 5 `USER_DEACTIVATED_BAN`/`file reference
   rejected` failures with zero successes in the batch ⇒ the rest of that batch
   is failed with `channel blocked by Telegram`. *(adf1ebe)*

Pause: `model::PAUSED` (a process-wide `AtomicBool`). Workers sleep 200 ms
before each chunk while paused; the job runner waits 300 ms before taking a
semaphore permit, so no requests go out. The queue is preserved.
**A retrying file holds its semaphore permit for the whole retry window** — this
is deliberate, and it is *not* a starvation bug (see §7.3).

---

## 5. What works

- QR login, phone+code login, 2FA password, "own API id" override.
- Chat list (42 dialogs), media scan (500 or all), sort, filter (videos only),
  remove duplicates by name.
- Multi-select, "Select all", per-item size, total size on the Download button.
- Download with N files × M parts, progress bar per file, overall throughput.
- Forward selected messages to any chat including Saved Messages, with
  split-in-half retry on failure.
- Pause / Resume, retry counter with countdown in the status bar.
- Verified downloads (`✓ verified`), skip-if-already-on-disk by size.
- Saved Messages labelled `📥 Saved Messages` and sorted to the top (51e0f69).

---

## 6. Bug ledger (symptom → cause → fix)

### 6.1 Zero-filled stubs that looked complete — the 2109-file corruption
**Symptom:** 2109 of 5068 files unplayable; 34.59 GB of zeros; `ffprobe` says
`moov atom not found`; chunk map shows e.g. 123 good chunks then 615 zero
chunks. Log said `skipped 395 already on disk`.
**Cause:** `download_one` called `set_len(size)` on the **final path** before
writing. A dead transfer (banned session, flood wait, app killed) left a
full-size zero file, and `already_complete()` compared **size only**, so every
later run skipped it as done — permanently.
**Fix (a97c2b7, ddd4cdf):** `.part` file + rename on success + chunk bitmap +
byte-count check. `already_complete` now only ever sees files that were verified.
**Repair:** `tgrab-verify --delete DIR…` removes files with zero chunks so a
re-run fetches them.

### 6.2 Retrying permanent failures forever
**Symptom:** retry #9 on the same files, queue crawling.
**Cause:** every error was treated as transient, including "server returned zero
bytes" and channel blocks.
**Fix (3578390, 0b2b2ee, adf1ebe):** zero-byte ⇒ `unavailable: server returned
no data`; the real first read error is preserved and reported; a blocked channel
stops the batch after five files.

### 6.3 "Retries are starved by the parallel slots" — *not a bug*
The user's hypothesis. It is wrong: `_permit = sem.acquire_owned()` is taken
**outside** the retry loop, so a retrying file keeps its slot. It *looked*
starved because those files transferred zero bytes while others streamed.
Do not "fix" this by releasing the permit during backoff unless you intend to
change the scheduling behaviour.

### 6.4 Speed readout blinked
**Cause:** the label was only drawn when the per-frame delta was non-zero; the
delta is zero between chunks (many times a second), so the row appeared and
disappeared and re-laid out.
**Fix (ddd4cdf):** 75/25 EMA, decays to 0 only after 1.2 s idle, always drawn as
two fixed-width monospace labels.

### 6.5 Forwarding killed itself
**Cause:** one unforwardable message failed the whole batch; a banned account
kept retrying.
**Fix (137b249):** split the batch in half and retry, abort on banned accounts.

### 6.6 Saved Messages invisible
**Cause:** the self-chat is a `Peer::User` whose `name()` is empty, so it was
listed as `user <id>` and lost among the chats.
**Fix (51e0f69):** compare the dialog's peer id with `getMe` and label it.

---

## 7. The ban question — read this before touching error handling

There are **three different things** this project has called a "ban". Two of the
agent's diagnoses were wrong. Get this right.

### 7.1 Account-level ban (real, seen once)
An account is dead. Signs: `client.is_authorized()` false, login fails, **every**
method fails, the app falls back to the QR screen on its own.
**Historical fact:** the first account (a spare, phone `+947…0444`) was banned
after **mass-forwarding ~1000 files into a fresh channel in one burst**. That is
the one confirmed ban. It happened on forwarding, not downloading.

### 7.2 Channel-level block (what most of the scary errors actually were)
One chat is deactivated/blocked by Telegram. Signs:

- `upload.getFile` returns `401 USER_DEACTIVATED_BAN`
- `RpcError.caused_by` is **the same id for every file in that chat**, across
  different uploaders and different documents
- the **same account and session** download normally from another chat
  (verified: RED APPLE OK, FilterSEC 100 % failing, same minute)
- the chat still lists media and message history — Telegram keeps the list but
  refuses the bytes

Proof from the probe:

```
RED APPLE   msg 1186  OK 524288B
FilterSEC   msg 11221 ERR 401 USER_DEACTIVATED_BAN caused_by 3193124286
            msg 10632 ERR 401 USER_DEACTIVATED_BAN caused_by 3193124286
            msg  8888 ERR 401 USER_DEACTIVATED_BAN caused_by 3193124286
```

**The second account ("Ruwan Chamara") was never banned.** It was working the
whole time; the 401s were FilterSEC being blocked. The agent told the user it had
been banned and had to retract it. Do not repeat that: check whether other chats
work before claiming an account ban.

### 7.3 File-reference rejection (also not a ban)
`file_reference` is a time-limited token attached to each document. Using a
stale one yields `USER_DEACTIVATED_BAN` or `MEDIA_FILE_INVALID` even for a
perfectly healthy file. Fix: refresh the message before every attempt (76ecb2c).
The media list is built at scan time and a long queue outlives the references.

### 7.4 Forwarding does NOT rescue a blocked file — tested
```
forwarding 11221 "The.Mosquito.Bowl.2026..." → Saved Messages
forwarded ok, new id 11469
SAVED COPY: ERR 401 USER_DEACTIVATED_BAN (caused_by 3193124286)
```
Forwarding copies a pointer, not the bytes; the storage belongs to the dead
account. Do not offer "forward it to Saved Messages" as a workaround.

### 7.5 Practical risk rules
- **Forwarding in bulk is the documented ban risk.** Forward tens, not
  thousands; do not aim a burst at a channel created five minutes earlier.
- Downloading 17 GB did **not** ban an account.
- Creating a replacement account on the same device/IP minutes after a ban is an
  untested risk — treat it as likely watched.

---

## 8. Known limitations / not implemented

- **Paid (Stars) media is impossible here.** No API-level bypass exists: the
  file reference is withheld until the payment is recorded. `grammers` 0.12's TL
  layer has no `MessageExtendedMedia` at all, so those posts do not even appear
  in the media list. Upgrading grammers to a newer TL layer would be needed just
  to *show* them as locked.
- **Blocked channels cannot be recovered** (§7.2, §7.4).
- **Retry restarts a file from zero** — no resume-from-part. On a flaky link a
  large file can burn the whole 5-minute window re-fetching. Implementing resume
  means scanning the `.part` for the first unwritten chunk and starting the
  iterator there (`skip_chunks(first_missing)`).
- **One account per install** — switching accounts is a new QR login.
- **Files > 2 GB untested** — the only >2 GB attempt hit a blocked channel, so
  large-file handling has not been proven end to end.
- No cross-chat duplicate search (proposed, not built).
- Idle CPU ~10 % (egui repaint loop).

---

## 9. Build, install, run

```bash
cd ~/Work/tgrab
cargo build --release            # ~1-2 min, target/release/tgrab
cargo test --release             # 12 tests, must stay green
install -m 0755 target/release/tgrab ~/.local/bin/tgrab   # does NOT affect a running instance
gtk-launch tgrab                 # launch through the desktop entry (menu path)
```

**Critical:** replacing the binary does **not** touch a running process — it
keeps executing the deleted inode. After installing, restart the app or the old
code keeps running. Verify with:

```bash
for p in $(pgrep -f '^/home/yehan/.local/bin/tgrab'); do readlink /proc/$p/exe; done
# "/home/yehan/.local/bin/tgrab (deleted)" ⇒ the running app is stale
```

The app opens on the second monitor (x ≈ 2883 in Hyprland coordinates). Input
automation needs `ydotoold` running and `YDOTOOL_SOCKET=$XDG_RUNTIME_DIR/.ydotool_socket`;
device coordinates are 2× window coordinates (HiDPI).

---

## 10. Diagnostics

### probe — what does Telegram actually answer?
```bash
cd ~/Work/tgrab
./target/release/probe "FilterSEC" 11221          # one message
./target/release/probe "FilterSEC" 0              # survey: first 5 media
./target/release/probe "FilterSEC" 11221 forward  # forward to Saved Messages and fetch the copy
```
It copies `session.db` first, so it can run while the app is open. Prints
`authorized`, `home dc`, the chat, the media, and the exact `upload.getFile`
result including `caused_by`.

### verify-downloads — find silently corrupt files
```bash
tgrab-verify --quiet "/home/yehan/Downloads/tgrab/RED APPLE🍎"   # dry run
tgrab-verify --delete DIR…                                        # remove
```
Reads every 512 KiB block and reports files containing all-zero chunks. This is
the only reliable check: the file size lies, because the stubs were preallocated.

### log
`~/.cache/tgrab.log`, append-only, no timestamps. Useful lines:
`[dl] <chat>:<id> first chunk …`, `[dl] … read failed at idx a/b: …`,
`[dl] … attempt N failed: …`, `[qr] AUTHORIZED as …`, `[chats] …`.

---

## 11. Release process

```bash
cd ~/Work/tgrab
sed -i 's/^version = "0.1.4"/version = "0.1.5"/' Cargo.toml
cargo build --release          # updates Cargo.lock (CI uses --locked)
git add -A && git commit -m "chore: bump to 0.1.5"
git push origin main
git tag -a v0.1.5 -m "…" && git push origin v0.1.5     # tag push triggers 3 workflows
gh run list --limit 3
gh run download <run-id> -D dist-linux                  # per workflow
gh release create v0.1.5 dist/tgrab-0.1.5-macos.dmg \
  dist/tgrab-0.1.5-windows-x64.exe dist/tgrab-0.1.5-x86_64.AppImage \
  --title "…" --notes "…"
```

Runs take ~5 minutes. Linux builds on ubuntu-22.04 for glibc 2.35; the AppImage
is packaged with `appimagetool --appimage-extract-and-run` (no FUSE needed).
Verify an AppImage without installing: `./x.AppImage --appimage-extract` then
check `squashfs-root/{AppRun,tgrab.desktop,tgrab.png,usr/bin/tgrab}` and
`strings squashfs-root/usr/bin/tgrab | grep <a new message>`.

**`gh` auth on this machine is fragile.** Tokens landed in the keyring and went
invalid twice; re-login with `gh auth login --web --insecure-storage` so the
token is written to `~/.config/gh/hosts.yml`, then
`git config --global --add credential.helper '!gh auth git-credential'`
(`gh auth setup-git` did not set it here).

Release notes with backticks: write them from a file (`--notes-file`) — inline
shell notes mangled a line once.

---

## 12. Current state (2026-11-28)

- `v0.1.4` released with macOS `.dmg`, Windows `.exe`, Linux `.AppImage`.
- `main` is 4 commits ahead of the tag, **unreleased**:
  - `0b2b2ee` clearer "unavailable" reason
  - `76ecb2c` refresh file reference before every attempt
  - `adf1ebe` channel-block detection + `src/bin/probe.rs`
  - `51e0f69` Saved Messages in the chat list
- The binary installed at `~/.local/bin/tgrab` includes all four.
- Next release should be **v0.1.5** with those commits.

Open items, in the order I would do them:

1. Cut v0.1.5 with the four commits above.
2. Resume-from-part (see §8) so a 5-minute retry window is actually useful.
3. Cross-chat duplicate search — type a title, find the same filename across all
   chats. This is the real answer to blocked channels: the content is reposted
   somewhere alive.
4. Optionally upgrade grammers to a TL layer with `MessageExtendedMedia` so
   paid posts can at least be listed as locked.

---

## 13. Operational gotchas

- **Do not run a second instance against the same `session.db`.** SQLite locks;
  `probe` copies the file for exactly this reason.
- The app holds `session.db`; deleting `~/.config/tgrab` logs it out.
- `~/.cache/tgrab.log` grows without rotation — truncate it when debugging.
- `alacritty --command` dies when the launching tool-call ends; launch the GUI
  through `gtk-launch` / `setsid` from a background call, never in the foreground.
- AppImage tests: `--appimage-extract-and-run` avoids FUSE and the mount-lifetime
  problems of the AppImage runtime in short-lived shells.
- The downloads folder is a **shared, user-visible** archive: never delete
  anything there without an explicit instruction, and prefer `tgrab-verify
  --delete` over manual `rm` because it only touches provably zero-filled files.
