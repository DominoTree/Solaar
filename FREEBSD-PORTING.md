# Solaar on FreeBSD

Working notes for the FreeBSD port of Solaar. The work spans two repositories:

- **`~/Projects/solaar`** (fork `DominoTree/Solaar`, upstream `pwr-Solaar/Solaar`) — the
  source fixes that make Solaar run on FreeBSD at all.
- **`~/Projects/freebsd-ports`** (fork `DominoTree/freebsd-ports`) — `sysutils/solaar`
  and `devel/py-evdev`.

The guiding principle: **do the platform lifting in Solaar itself, keep the port thin.**
The port carries the source fixes as patches only until they land upstream.

## Branches

| Repo | Branch | Contents |
|---|---|---|
| solaar | `freebsd-support` | All 6 source commits. **The port's patches are generated from this.** |
| solaar | `dbus-fixes` | The 2 platform-independent dbus bugs, cherry-picked onto upstream/master, ready to submit on their own merits. |
| freebsd-ports | `nick-dev` | `sysutils/solaar` 1.1.20 rewrite + `devel/py-evdev` fix. |

No PRs are open. The upstream plan is to send `dbus-fixes` separately from the FreeBSD
enablement, so the genuine bugs can land even if the platform question stalls.

## The core problem

Solaar repeatedly assumed **"not macOS and not Windows" means Linux**. On FreeBSD
`platform.system()` returns `"FreeBSD"`, so it fell into every Linux branch. Three of
these were hard crashes at import time.

The backend *selection* logic was already correct — `base.py` tests
`platform.system() == "Linux"` and sends everything else to `hidapi_impl`. The bugs were
all in the other direction.

## The six source fixes

1. **`hidapi_impl.py`** — `_library_paths` didn't include the unsuffixed `libhidapi.so`.
   FreeBSD's `comms/hidapi` installs exactly `libhidapi.so` / `libhidapi.so.0`. With no
   match, the module raises `ImportError` at import. Solaar could not start, and the test
   suite could not even *collect*.
2. **`diversion.py`** — `import evdev` was unconditional off-Linux. Made it
   `try/except ImportError`, because evdev is genuinely *optional* (setup.py only installs
   it on Linux). Also: `click_uinput()` dereferenced `evdev.ecodes` before calling
   `simulate_uinput()`, so it raised `AttributeError` instead of degrading, and `click()`
   has no handler — that escaped to the caller. `simulate_scroll()` was safe only by
   accident, because `setup_uinput()`'s blanket `except` swallowed the error.
3. **`diversion.py`** — `gnome_dbus_interface_setup()` imports dbus inside `try` but
   caught `dbus.exceptions.DBusException`. If the *import* fails, the name is unbound and
   merely evaluating the except clause raises `NameError`.
4. **`dbus.py`** — operator precedence bug:
   `if bus is not None and on_resume is not None or on_suspend is not None`
   parses as `(bus and on_resume) or on_suspend`, so passing `on_suspend_callback` entered
   the body with `bus = None` → `AttributeError` on `None.add_signal_receiver`. `gtk.py`
   passes *both* callbacks under `--restart-on-wake-up`, so that flag crashed on any system
   with no system dbus. **Platform-independent bug.**
5. **`listener.py`** — `getfacl -p` is a Linux extension; FreeBSD's `getfacl` rejects it,
   so the EACCES permission diagnostic was silently swallowed.
6. **`gtk.py` / `setup.py`** — pyudev was demanded on every non-mac/non-Windows OS and had
   no environment marker, even though only the Linux backend imports it. Gated on Linux;
   also stopped installing udev rules on platforms with no udev.

## Non-obvious platform facts (the things that cost time)

### hidapi uses **libusb**, not hidraw

FreeBSD's `comms/hidapi` is built against libusb (`ldd` shows `libusb.so.3`). It opens
`/dev/ugenX.Y`, **not `/dev/hidraw*`**. Solaar works with the `hidraw` module completely
unloaded. This is the single most important fact for the permission model — a rule
granting access to `/dev/hidraw*` does nothing.

### The permission target is the USB node

`/dev/ugen2.2` → `/dev/usb/2.2.0`, created `root:operator` mode `0600`. Only the *mode*
needs relaxing; the group is already `operator`. Users go in the `operator` group.

### devd can match on USB vendor

This lets us grant raw access to **Logitech hardware only** — every other USB/HID device
on the system keeps its default `0600`. That is tighter than a blanket devfs rule.
Base does the same thing in `/etc/devd/iwmbtfw.conf`.

Two rules are needed, and they cover different paths:
- `notify` on `USB`/`DEVICE`/`ATTACH` → device plug-in and boot enumeration.
- `attach` on `usbhid[0-9]+` using `$ugen` → the HID interfaces re-attach on resume or a
  hub power cycle *without* the device being re-enumerated, which does not raise the
  notify.

devd does **not** miss boot-time events: the kernel buffers them
(`hw.bus.devctl_queue`, default 1000) until devd connects.

### Gdk is imported even for the CLI

`logitech_receiver.diversion` does a top-level `import gi` + `gi.require_version("Gdk")`,
and the CLI imports it. So **gtk3 and py-pygobject are hard dependencies** — the port's old
`GUI` option was illusory; with it off, even `solaar show` would crash. Upstream wart, but
the port must reflect it.

### `find_paired_node*` are stubs in the hidapi backend

They `return None`. On Linux each receiver-paired device gets its own `/dev/hidrawN` (a
`hid-logitech-dj` behaviour); FreeBSD multiplexes through the receiver, so `None` is
correct here and Solaar falls back to the receiver's handle. Not a bug — but worth knowing
before someone "fixes" it.

## The py-evdev bug (separate port, real blocker)

`import evdev` raised `KeyError: 'UI_FF'` on FreeBSD — **not** an `ImportError`, so
Solaar's `try/except ImportError` guard would not have caught it.

Cause: `ecodes.py` builds reverse maps for a hardcoded prefix list that includes `UI_FF`,
then does an unguarded `g['UI_FF']` lookup. `UI_FF_UPLOAD`/`UI_FF_ERASE` live in
`uinput.h`, and `devel/py-evdev` passed only `input.h` and `input-event-codes.h` to
`build_ecodes` — while upstream's own `setup.py` scans all three. `devel/evdev-proto`
already installs `linux/uinput.h`; the port just wasn't pointing at it.

Fix is one line in `devel/py-evdev/Makefile`.

## The port

`sysutils/solaar` was on **1.0.1** and could not run at all. Rewritten for 1.1.20:

- Dropped the orphaned `files/hidapi.py` and the `devd-solaar.awk` generator. The awk
  parsed the udev rules assuming every `ATTRS` line carried an `idProduct`; 1.1.19 replaced
  the per-product list with a blanket `idVendor` match, so it emitted
  `match "product" "0x"` — **a rule that can never fire** — for Logitech, the very vendor
  it existed to cover. The devd rules are now shipped directly as `files/solaar.conf`.
- `DBUS` and `EVDEV` options for the parts that are genuinely optional (both degrade
  cleanly — note that fix #4 above is what *makes* the DBUS option safe).
- Everything else is a hard dependency.

## Verification

On FreeBSD 16.0-CURRENT with a Logi Bolt receiver (`046d:c548`):

- Full test suite: **791 passed** (needs `DISPLAY`; 3 GTK icon-theme tests fail headless —
  run `Xvfb :99` first. Also `PYTHONPATH=lib`, or an installed solaar shadows the tree).
- `solaar show` / `solaar probe` — full HID++ register dump, unprivileged.
- `evdev` UInput create + write — input simulation works unprivileged.
- Port: `portlint` clean, `check-plist` clean, `stage-qa` clean.

With the MX Master 3S awake, `solaar show` enumerates it fully over HID++ 4.5 — firmware
versions, unit ID, 36 HID++ 2.0 features. Note `Device path : None`: that is the
`find_paired_node` stub, and the device works fully through the receiver anyway, which
confirms the stub is correct rather than a defect.

## Building in the scratch jail

This is the fast clean-room loop — binary dependencies from `pkg`, no poudriere source
builds. The jail already nullfs-mounts `/usr/ports`, `/usr/src` and `~/Projects`.

    doas jexec scratch make -C /usr/ports/sysutils/solaar BATCH=yes \
        WRKDIRPREFIX=/tmp/pb clean install

`WRKDIRPREFIX=/tmp/pb` matters: `/usr/ports` is a *read-write nullfs of the host tree*, so
without it the jail's work directories land in the host's ports tree.

**Do not use `make install-missing-packages` here.** It resolves the whole recursive
*build*-dep closure — 506 packages, including rust, pandas, django and sphinx — none of
which Solaar needs when the deps are installed as binaries. Install the port's direct
`RUN_DEPENDS`/`BUILD_DEPENDS` instead; that was 5 packages. (The target also uses
`xargs -o`, which needs a `/dev/tty` that `jexec` does not provide.)

The jail's *userland* is 15.0-RELEASE while the kernel is the host's 16.0-CURRENT. That is
a better port target than CURRENT — ports must build on RELEASE — but `uname -r` reported
the host kernel, so `bsd.port.mk` refused to build ("UNAME_r and OSVERSION do not agree").
Fixed permanently in `scratch.conf`:

    osrelease = "15.0-RELEASE-p11";
    osreldate = 1500068;

**The clean jail earned its keep**: it caught a missing `py-typing-extensions` RUN_DEPENDS
that the host masked (the module was already installed there for other reasons), and it
exercised the no-dbus path — Solaar logs `failed to set up dbus` and carries on, which is
the guard fix working.

## Gotchas for future sessions

- **The environment reports Linux.** `uname` says `Linux 5.15.0` — it is lying. This is
  FreeBSD 16.0-CURRENT. Check `sysctl kern.ostype`.
- **`/usr/ports` is a second, independent clone** of freebsd-ports, also on `nick-dev` and
  tracking `origin/nick-dev`. `~/Projects/freebsd-ports` is where work happens;
  `/usr/ports` is what the system installs from, and is brought forward with `git pull`.
- **poudriere's `devports` tree now points at `~/Projects/freebsd-ports`** (it pointed at
  `~/Work/freebsd-ports`, which no longer exists). Its jail is `150amd64` (15.0-RELEASE)
  while the host is 16.0-CURRENT; a `poudriere jail -c -m src=/usr/src` jail would track
  the host exactly.
- Ports built with `doas` leave a root-owned `work-py312/`; clean it with `doas`.
