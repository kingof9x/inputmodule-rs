# Pull requests for FrameworkComputer/inputmodule-rs

Ready-to-send pull requests for [Framework's inputmodule-rs](https://github.com/FrameworkComputer/inputmodule-rs).
Each one is an `upstream/...` branch in this fork, based on Framework's latest `main`
(`883911a`, 2026-11-26). Every branch merges cleanly into it, and on every branch the
LED Matrix firmware builds, `inputmodule-control` passes `cargo clippy -D warnings`,
`cargo fmt --check` passes and the Python code compiles (checked 2026-12-24).

Nothing has been sent to Framework yet. The developer sends them after the hardware tests below.

## How to send one

1. Finish the hardware tests for that pull request (see *Before sending*).
2. Open its **Open pull request** link below. It compares Framework's `main` with the branch and
   fills in the title.
3. Paste the text from its *Description* box, tick what was tested, and click **Create pull request**.
4. Framework asks first-time contributors to sign a CLA if their CLA check runs; follow the bot's link.

## Order

| # | Branch | What | Depends on |
|---|--------|------|-----------|
| 1 | `upstream/2-gui-fixes` | GUI: Enter Bootloader and bundled update on Windows | nothing |
| 2 | `upstream/5-faster-frames` | Draw a greyscale frame once instead of 10 times | nothing (overlaps Framework's open #147) |
| 3 | `upstream/8-watchdog` | Restart by itself if the firmware gets stuck | nothing |
| 4 | `upstream/7-led-current-dimming` | Dim by LED current, no redraw of a still picture, 1 s sleep fade | nothing (overlaps open #135) |
| 5 | `upstream/3-startup-animation` | Choose the startup animation, saved in flash | nothing |
| 6 | `upstream/4-game-of-life` | 14 new Game of Life patterns | 5 |
| 7 | `upstream/6-more-startup-animations` | 12 new startup animations | 6 |
| 8 | `upstream/9-gui-firmware-status` | GUI: Installed Firmware box, "in use by another program" | 7 |

1 to 5 are independent and can be sent the same day. 6 to 8 build on each other: GitHub can't
stack pull requests across forks, so send each one after the one before it is merged (until then
its pull request would also show the earlier commits). 4 and 7 add lines next to each other in
`commands.md` and `control.rs`; whichever is merged second needs a small rebase.

Not sent upstream (fork only): the release workflow and download links, building the firmware on
v0.2.0, the White Rabbit build number in the Version command, and this fork's README and CLAUDE.md.

## Test firmware

A `.uf2` for each firmware branch, built on Framework's latest code, is in the Task List project
files under `framework-led-upstream/`:

- `ledmatrix-framework-main-unchanged.uf2`: Framework's `main` with nothing added. Flash this
  first and run a system monitor app: if it flickers, the flicker comes from Framework's newer
  code, not from these changes (worth a separate issue to Framework).
- `ledmatrix-all-upstream-prs.uf2`: all branches together. If this passes the tests below, every
  pull request is covered.
- `ledmatrix-3-startup-animation.uf2` ... `ledmatrix-8-watchdog.uf2`: one per branch, to find
  which one is at fault if the combined build misbehaves.

Flash with *Enter Bootloader* and copy the file onto the `RPI-RP2` drive, as in the README.
Go back to this fork's own `ledmatrix.uf2` afterwards.

## Before sending

The fork's firmware is built on v0.2.0, so tests done with it don't fully cover these branches,
which sit on Framework's newer USB and LED libraries. With `ledmatrix-all-upstream-prs.uf2`:

- [ ] Panel shows up on USB and the GUI connects
- [ ] Greyscale pictures from a system monitor app look right and keep up (PR 2)
- [ ] Sleep and wake (lid close/open): fade takes about a second each way (PR 4)
- [ ] `GlobalCurrent` dims the panel and keeps every shade (PR 4)
- [ ] Scrolling (`--animate`), games and startup animations still move; a still picture stays put (PR 4)
- [ ] Enter Bootloader still works, so the watchdog doesn't reboot out of the bootloader (PR 3)
- [ ] Startup animation: fixed, random set, random and none, kept after a full shutdown (PR 5)
- [ ] New Game of Life patterns play from the GUI, CLI and as startup animations (PR 6)
- [ ] New startup animations play, and *Random* still only picks the original 8 (PR 7)
- [ ] GUI on Windows: Enter Bootloader, bundled update, Installed Firmware box, "in use by another program" (PR 1, 8)

---

## PR 1: GUI fixes for Windows

[Open pull request](https://github.com/FrameworkComputer/inputmodule-rs/compare/main...kingof9x:inputmodule-rs:upstream/2-gui-fixes?expand=1&title=gui%3A%20Fix%20Enter%20Bootloader%20and%20bundled%20firmware%20update%20on%20Windows)

**Title:** gui: Fix Enter Bootloader and bundled firmware update on Windows

**Description:**

```markdown
Two fixes in the Python GUI (`ledmatrixgui`), found on Windows 11:

- **Enter Bootloader did nothing.** The button unselected all devices before sending the command, so the command went to no device. It now sends the command first.
- **The bundled firmware update failed on newer Windows.** Finding the `RPI-RP2` drive used `wmic`, which recent Windows versions no longer include. `uf2conv.py` now checks the drive letters directly (looking for `INFO_UF2.TXT`), and `flash_firmware` calls `get_drives` instead of `list_drives`, which only printed the drives and returned nothing.

Testing (Framework Laptop 16, Windows 11, two LED Matrix modules):
- [ ] Enter Bootloader puts the selected modules into the bootloader
- [ ] A bundled firmware update flashes and the module restarts
```

---

## PR 2: Faster greyscale frames

[Open pull request](https://github.com/FrameworkComputer/inputmodule-rs/compare/main...kingof9x:inputmodule-rs:upstream/5-faster-frames?expand=1&title=ledmatrix%3A%20Redraw%20the%20LEDs%20once%20per%20greyscale%20frame%2C%20not%2010%20times)

**Title:** ledmatrix: Redraw the LEDs once per greyscale frame, not 10 times

**Description:**

```markdown
The firmware refreshes all LEDs over I2C after every command. A greyscale frame is 9 `StageGreyCol` (0x07) commands and one `DrawGreyColBuffer` (0x08), but staging a column doesn't change what's shown, so 9 of those 10 refreshes are wasted. Apps that stream frames (system monitors, games) fall behind the computer.

This skips the refresh after `StageGreyCol`. It's a 7-line change in `ledmatrix/src/main.rs`.

#147 tackles the same problem more broadly (tracking a dirty flag for every command). This one is the smallest fix for the greyscale path; happy to close it if you'd rather take #147.

Testing (Framework Laptop 16, Windows 11):
- [ ] A system monitor app streaming greyscale frames keeps up and looks the same
- [ ] Single pixel/column commands and patterns still show up immediately
```

---

## PR 3: Watchdog

[Open pull request](https://github.com/FrameworkComputer/inputmodule-rs/compare/main...kingof9x:inputmodule-rs:upstream/8-watchdog?expand=1&title=ledmatrix%3A%20Restart%20by%20itself%20if%20the%20firmware%20gets%20stuck%20%28watchdog%29)

**Title:** ledmatrix: Restart by itself if the firmware gets stuck (watchdog)

**Description:**

```markdown
If the LED Matrix firmware ever stops responding (LED controller or USB stuck), the module stays dark and Windows shows it as "not functioning" until the laptop restarts.

This starts the RP2040 watchdog with an 8 second timeout before the main loop and feeds it every time round. If the loop ever stops, the module restarts and shows up on USB again, so the app on the computer can reconnect. The slowest step in the loop is the sleep fade (up to about 5 s at full brightness), inside the 8 seconds.

The watchdog is disabled before jumping to the bootloader, so firmware updates aren't interrupted.

Testing (Framework Laptop 16, Windows 11):
- [ ] Normal use, sleep and wake: no unexpected restarts
- [ ] Enter Bootloader and flashing a UF2 still work
```

---

## PR 4: Dimming by LED current, no redraw of a still picture, 1 s sleep fade

[Open pull request](https://github.com/FrameworkComputer/inputmodule-rs/compare/main...kingof9x:inputmodule-rs:upstream/7-led-current-dimming?expand=1&title=ledmatrix%3A%20Dim%20by%20LED%20current%2C%20no%20redraw%20of%20a%20still%20picture%2C%201%20s%20sleep%20fade)

**Title:** ledmatrix: Dim by LED current, no redraw of a still picture, 1 s sleep fade

**Description:**

```markdown
Three related changes to how the LED Matrix drives the LEDs:

- **New `GlobalCurrent` command (0x30).** Dims the panel by lowering the LED current (IS31FL3741 scaling) instead of the pixel values. `Brightness` (0x00) scales every pixel value down, so at low brightness many grey levels end up the same; with `GlobalCurrent` the pixels keep all 256 levels. 0-255, where 255 (the default) is the most the firmware already allows for the board, and it never goes above that. Without a parameter it returns the current setting. Not saved. Documented in `commands.md`.
- **No redraw of a still picture.** The timer sent the whole picture to the LED controller 32 times a second even when nothing changed. Now it only does that while an animation, scrolling or a game is running; commands still redraw the LEDs themselves. (#135 proposes a similar check.)
- **Sleep and wake fade in about a second at any brightness.** The fade used fixed steps of 5, so at full brightness it took about 5 seconds. It now takes 10 steps of 100 ms.

Testing (Framework Laptop 16, Windows 11):
- [ ] `GlobalCurrent` 255 / 128 / 32 dims the panel and greyscale pictures keep their shades
- [ ] Scrolling, games and startup animations still move; a still picture stays shown
- [ ] Sleep and wake fade in about a second at full and at low brightness
```

---

## PR 5: Choose the startup animation

[Open pull request](https://github.com/FrameworkComputer/inputmodule-rs/compare/main...kingof9x:inputmodule-rs:upstream/3-startup-animation?expand=1&title=ledmatrix%3A%20Choose%20the%20startup%20animation%20%28saved%20in%20flash%29)

**Title:** ledmatrix: Choose the startup animation (saved in flash)

**Description:**

```markdown
The LED Matrix always shows a random animation on power on. This adds a setting for it:

- **Random** (default, same as today), **always the same animation**, **random out of a chosen set**, or **none**.
- New `StartupAnimation` command (0x21), documented in `commands.md`. After saving, the chosen animation plays once so you can see it. Without parameters it returns the current setting.
- Stored in its own 4K flash sector below the serial number (`flash_layout.md`), with a magic number, version and checksum, so it survives firmware updates and a missing or invalid record falls back to the default. Uses `rp2040-flash`.
- `inputmodule-control led-matrix --startup-animation [NAME|random|none]` and `--startup-animation-set a,b,c`.
- Python library, `ledmatrixctl` and a *Startup Animation* box on the GUI's Home tab.

Firmware without the command simply doesn't answer, and the tools say it needs a firmware update.

Related: #72 (persistent configuration) is a more general settings store; this keeps to one setting in its own sector.

Testing (Framework Laptop 16, Windows 11, two LED Matrix modules):
- [ ] Fixed, random set, random and none all work over several restarts
- [ ] The setting survives a full shutdown and a firmware update
- [ ] CLI and GUI read and save the setting
```

---

## PR 6: New Game of Life patterns

Send after PR 5 is merged.

[Open pull request](https://github.com/FrameworkComputer/inputmodule-rs/compare/main...kingof9x:inputmodule-rs:upstream/4-game-of-life?expand=1&title=ledmatrix%3A%20Add%2014%20Game%20of%20Life%20patterns)

**Title:** ledmatrix: Add 14 Game of Life patterns

**Description:**

```markdown
Builds on #<PR 5 number>.

- 10 classic patterns, rotated to use the long side of the matrix and chosen so they still work on the 9-wide matrix, which wraps around: R-pentomino, Acorn, Diehard, lightweight, middleweight and heavyweight spaceships, a fleet of all three, Octagon, Tumbler and Caterer.
- Pattern 2 to Pattern 5: like Pattern 1 they fill the whole matrix with a dotted texture from a simple formula, then break into chaos and settle after 200-300 generations.
- All of them can be started as a game (`--start-game game-of-life --game-param ...`, GUI Games tab) and chosen as startup animations. That needs more than 8 bits for the set, so `StartupAnimation` now also takes the set as 3 bytes; the 1-byte form and settings saved in the old format still work.
- *Random* at startup keeps picking from the original 8 animations, so the default look doesn't change.

Testing (Framework Laptop 16, Windows 11):
- [ ] Each new pattern plays from the CLI and the GUI Games tab
- [ ] Each one works as a fixed startup animation
- [ ] *Random* still only shows the original 8
```

---

## PR 7: More startup animations

Send after PR 6 is merged.

[Open pull request](https://github.com/FrameworkComputer/inputmodule-rs/compare/main...kingof9x:inputmodule-rs:upstream/6-more-startup-animations?expand=1&title=ledmatrix%3A%20Add%2012%20startup%20animations)

**Title:** ledmatrix: Add 12 startup animations

**Description:**

```markdown
Builds on #<PR 6 number>.

Twelve new startup animations (0x16-0x21), each 4-6 seconds, whole-number maths only, ending on a dark panel. They live in a new `fl16-inputmodules/src/boot.rs`:

Rabbit hole, Digital rain, Hourglass, Warp speed, Power on (an old TV switching on), Campfire, Pixel rain, Pixel drop, Pixel swirl, Code wall, Warp rings and Rabbit hole rain.

With 34 animations the set no longer fits in 32 bits, so `StartupAnimation` accepts the set as 1, 3, 4 or 5 bytes and the query answers with 5. The flash record goes to version 4; versions 1-3 are still read. `inputmodule-control` and the Python library only send the longer set when it's needed, so they keep working with older firmware. `commands.md` lists every animation.

*Random* still picks from the original 8.

Testing (Framework Laptop 16, Windows 11):
- [ ] Each new animation plays as a fixed startup animation
- [ ] A random set including old and new animations works
- [ ] A setting saved by older firmware is still read
```

---

## PR 8: GUI firmware status

Send after PR 7 is merged.

[Open pull request](https://github.com/FrameworkComputer/inputmodule-rs/compare/main...kingof9x:inputmodule-rs:upstream/9-gui-firmware-status?expand=1&title=gui%3A%20Show%20installed%20firmware%20and%20when%20another%20program%20is%20using%20a%20module)

**Title:** gui: Show installed firmware and when another program is using a module

**Description:**

```markdown
Builds on #<PR 7 number>.

- **Installed Firmware box** on the Firmware Update tab: each module's firmware version and whether it supports the startup animation setting. The setting is only queried once per device, because older firmware doesn't answer and the query waits for a timeout.
- **"In use by another program".** On Windows only one program can open a serial port. When a system monitor app had the port, reading the setting failed and the GUI said the module needed a firmware update. It now says the module is in use, checks again every 3 seconds, and picks the module up as soon as the other program lets go, without restarting the GUI.
- The query waits up to 2 s for an answer (a sleeping module fades back in first) and clears leftover input before asking.

Testing (Framework Laptop 16, Windows 11, two LED Matrix modules):
- [ ] Installed Firmware shows the right version and "supported" / "not supported"
- [ ] With a system monitor running, the GUI says "in use by another program" and picks the module up within a few seconds of closing it
- [ ] With Framework's official firmware, the Startup Animation box says it needs a firmware update
```
