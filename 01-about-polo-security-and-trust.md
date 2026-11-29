Polo is the compositor, window manager, and the session manager of a MATE session, all in one process. Whatever it gets wrong, every program in the session gets wrong. This document covers what Polo protects, how, and what has to be tested before a change goes in.

What Polo protects:

- **Clients from each other.** A Wayland client sees only its own windows, pixels and input. The few protocols that cross that line are given only to programs Polo trusts.
- **The locked screen.** Nothing but the screen locker is shown or gets input while the session is locked, whatever happens to the locker, the monitors or the X server.
- **The compositor from its clients.** A client cannot crash Polo or exhaust its memory with malformed requests, X properties or floods of objects.

What Polo does not protect against:

- Programs running as the same user outside the session. They can `ptrace` the session's processes once they are running, read the user's files and change the user's settings. Polo's checks make sure a trusted component was started from what root installed and is still that program, but they cannot stop the same user from tampering with a running process.
- **X clients spying on each other.** Every X client can read every other X client's windows and input. 
- What a trusted program does with the protocols it is given.

## Trust model

Polo runs on a multi-user Unix system, so the rule behind everything below is simple. **What gets privileges is decided by what runs: a program root installed, never a user's own code.** Picture a family computer where only one person knows the root password. Everyone can install, run and autostart their own programs in their home, and they run like any other application. Everyone can also autostart a program root installed (conky, a wallpaper daemon) and give it the session's protocols by listing it. A conky built in someone's home folder never gets them.

A client may see a privileged global only if one of these holds:

1. **Polo started it as trusted.** This covers:
   - the session's required components, and autostart entries for a program on `org.mate.polo.session trusted-components` (by default mate-panel, caja, mate-screensaver, mate-settings-daemon, mate-clipboard, rojo (if it exists), xdg-desktop-portal-wlr, polkit-mate-authentication-agent-1, ibus-daemon and fcitx5), **as long as the program is one root installed** (see [Autostart](#autostart) below);
   - our beloved Polo Shell (polo-shell-ui);
   - the locker from `locker-command`, when its program is a root-owned file run directly, without an `env` wrapper (the command is a user setting, so it cannot set variables such as `LD_PRELOAD` for a trusted program);
   - everything given with `--exec` on Polo's own command line. This is meant for session runners and for testing (a nested Polo with a panel from a build tree, for example). **Don't pass ordinary or untrusted applications with `--exec`:** they get every privileged global. Start those normally once Polo is running.
2. **It is Polo itself.** These are Polo's own internal clients (cursor, pixel buffers).
3. **Its executable is on `trusted-executables`, and both the program and everything loaded into it are owned by root.** This is for programs that D-Bus starts rather than Polo, such as the portal backend `xdg-desktop-portal-wlr`, caja, the notification daemon and the MATE preferences tools (the default list holds their usual paths). When such a client first asks for a privileged global, Polo checks:
   - that `/proc/<pid>/exe` (the pid comes from the socket's credentials) is exactly a path on the list, and that the file is a root-owned regular file nobody else can write;
   - that every piece of executable code mapped into the process is a root-owned file nobody else can write. A system binary started with `LD_PRELOAD` or `LD_LIBRARY_PATH` pointing at a user's own library is not trusted, while system-wide preloads (root-owned) still pass. Polo looks at the mapped files themselves through `/proc/<pid>/map_files`, so a library replaced or deleted on disk does not slip through.

   These do not qualify: a file owned by a user, a file a group or others can write, a path that only starts like a listed one, a file deleted after the process started. The key applies as soon as it changes.

A client that came through a security context (Flatpak, Snap (booo)) is **never** trusted, whatever its executable is. No privileged global is advertised to it.

Nothing is trusted because of what a client calls itself. App ids, window titles and desktop file names a user can write play no part in the decision.

### Autostart

Autostart entries come from two kinds of places:
- **system entries**, installed by root for every user: `/etc/xdg/autostart`, `$XDG_DATA_DIRS/mate/autostart`, and for required components the `applications` directories under `/usr/share`. A system entry is a desktop file owned by root that nobody else can write, outside the user's home, in a directory only root can write;
- **the user's own entries** in `~/.config/autostart` (and `~/.local/share/applications`), which hide a system entry of the same file name.

Either kind can start a trusted program. What matters is the program:
- **it must be a file root installed.** The program on the `Exec=` line, looked up in `PATH`, must be a root-owned file nobody else can write. Polo then starts that absolute path, so a `~/bin/mate-panel` early in `PATH` cannot stand in for the system's own (it would be found first, and then it is not root-owned, so it runs untrusted);
- **it must be listed.** Its program name is on `trusted-components`, or the entry is a required component.

A user's own entry has three more limits, because the user wrote it:
- its desktop file name doesn't count, only the program does. A `conky.desktop` that runs `python3 ~/script.py` is not conky;
- it may not wrap its program in `env VAR=value`, so it cannot set `LD_PRELOAD` and the like for a trusted program;
- before the program gets its first privileged protocol, Polo checks that every piece of code loaded into it is owned by root. `conky -c ~/.conkyrc` is fine, `caja --gtk-module=~/evil.so` is not.

So a user who wants conky or a wallpaper daemon in their session adds an autostart entry for the program root installed and puts its name on `trusted-components` (or its path on `trusted-executables`). The same entry pointing at a copy in their home runs as an ordinary application.

A system entry may also match by its desktop id and may use an `env` wrapper, since root wrote it. **MATE's Startup Applications** (`mate-session-properties`) copies a system entry into `~/.config/autostart` just to switch it off and on or to set a delay. Such a copy is judged as the system entry of the same name when that entry is a system file and the two `Exec=` lines are exactly the same. The command then comes from the system file, and only the switches (enabled, hidden, delay) come from the user's copy. If the `Exec=` line was changed, the copy is the user's own entry and follows the rules above.

Listing an interpreter (`bash`, `python3`) on `trusted-components` would trust whatever script it runs, so don't.

### Trust follows the program

A program Polo started as trusted keeps its trust only while it is still that program. Every time its connection asks for a privileged global, Polo checks that the process it started still runs the program it started, or a root-owned program (a root-owned wrapper script that `exec`s the real binary is fine). A trusted program that turns into anything else, or whose process is gone, is refused.

### To trust another program

- **If Polo starts it** (autostart), it must be a program root installed. Add its program name to `trusted-components`, and autostart it from a system entry or from your own `~/.config/autostart`. A program in a user's home cannot become trusted.
- **If something else starts it**, install it system-wide and add its absolute path to `trusted-executables`.

The decision is made in Vala (`src/core/trust.vala`, with the file and process checks in `src/policy/trust-rules.vala` and the autostart rules in `src/session/phases.vala`). The C side only asks, through libwayland's global filter (`lib/backend/server.c`), and reads the process details (`lib/backend/client.c`).

<img width="200" height="170" alt="file_0000000059bc81fb8617e059e0b8830d" src="https://github.com/user-attachments/assets/335cd78f-cd46-4c0a-ad20-6a4f1b0f51f9" />

### Trusted socketpair

Polo can tell which connection belongs to a program it started because the program never connects through the public socket:
- for a trusted launch, Polo creates a `socketpair`, turns one end into a Wayland client and marks that client trusted before the program exists;
- the other end is passed to the child as `WAYLAND_SOCKET` (`src/core/spawn.vala`);
- libwayland in the child consumes `WAYLAND_SOCKET` when it connects.

The child's environment still has `WAYLAND_DISPLAY`, so programs it starts in turn connect to the public socket like anyone else and are not trusted. Trust is never inherited by child processes. The X server gets the same kind of socketpair. These will be handled much in detail when the XWayland wiki is done.

## Privileged globals

| Global | What it allows | Normally given to |
|---|---|---|
| `zwlr_layer_shell_v1` | panels, docks, wallpapers, lock curtains; reserves screen edges | the panel and desktop |
| `zwlr_foreign_toplevel_manager_v1` | lists, activates, closes and moves other clients' windows | the panel's window list |
| `xfce_foreign_toplevel_manager_private_v1` | the same, with extra window state | the panel (libxfce4windowing) |
| `ext_foreign_toplevel_list_v1` | lists other clients' windows | the screen-share chooser, the portal |
| `ext_workspace_manager_v1` | lists and switches workspaces | the panel's pager |
| `ext_session_lock_manager_v1` | locks the screen | the screen locker only |
| `ext_idle_notifier_v1` | learns when the user is idle | the screensaver, the session |
| `zwlr_output_manager_v1` | configures screens | display settings tools |
| `xfce_output_manager_private_v1` | configures screens | display settings tools |
| `mate_output_manager_v1` | monitor identity, primary monitor, MATE display settings | display and appearance preferences, caja's desktop, the panel |
| `mate_input_device_manager_v1` | lists the input devices and what they can do | the mouse and keyboard preferences |
| `mate_appmenu_manager_v1` | follows the active window: its app id, title and where its menu is on D-Bus | the panel's global menu |
| `zwlr_data_control_manager_v1`, `ext_data_control_manager_v1` | reads and sets the clipboard without focus | the clipboard manager |
| `zwlr_gamma_control_manager_v1` | changes screen colour curves | the night light (rojo) |
| `ext_image_copy_capture_manager_v1` | reads screen and window pixels | the portal, the screenshot helper |
| `ext_output_image_capture_source_manager_v1` | picks a screen to capture | the portal, the screenshot helper |
| `ext_foreign_toplevel_image_capture_source_manager_v1` | picks a window to capture | the portal |
| `zwp_input_method_manager_v2` | sees keystrokes for input methods | ibus, fcitx5 |
| `zwp_virtual_keyboard_manager_v1` | injects key presses | on-screen keyboards, input methods |
| `wp_security_context_manager_v1` | creates sandboxed connections | the sandbox launcher |
| `polo_test_v1`, `weston_capture_v1`, `weston_debug_v1` | test and debugging hooks | tests only; see tests |

Three globals follow their own rules, which come before everything above:

| Global | Who sees it |
|---|---|
| `polo_shell_ui_v1` | only the one polo-shell-ui connection Polo started, not other trusted clients |
| `zwp_xwayland_keyboard_grab_manager_v1` | only the X server |
| `xwayland_shell_v1` | anyone can see it, but binding it from any client other than the X server is a protocol error (the vendored XWM) |

Everything not in these tables (`wl_compositor`, `xdg_wm_base`, `wl_seat`, `wl_output`, `xdg_activation_v1`, the text-input, inhibitor, decoration and other ordinary protocols) is available to every client. That includes `org_kde_kwin_appmenu_manager`, through which applications say where their menu is: every application may describe its own menu, only the panel may follow everyone's.

### What a denied client sees

The global is missing from its registry, as if Polo did not implement it. Polo logs why, once per client, so a tool that stopped working shows up in the log:

| Log line | Meaning |
|---|---|
| `denied privileged <global> to untrusted client pid N (<exe>)` | the client is not trusted by any of the rules |
| `only trusted lockers may lock` | a locker that was not started as trusted tried to lock |
| `not trusting <entry>: the user's own entry wraps its program in env` | a user's autostart entry for a listed program used an `env` wrapper |
| `denied privileged <global> to pid N: it has code loaded that root does not own` | a program a user's entry started has a user-owned library loaded |
| `not trusting <entry>: <program> is not a program owned by root` | a system entry, or `locker-command`, runs a program that is not a root-owned file |
| `denied privileged <global> to pid N: it no longer runs the program Polo started as trusted` | a trusted program turned into a different, user-owned one |

### Test mode

`--test-mode` keeps the old allow-all behaviour so the protocol tests can bind what they test.
`POLO_TEST_TRUST=deny` turns the real policy back on. In test mode, `polo_test_v1` and `weston_capture_v1` are visible to every client that is not sandboxed. Sandboxed clients and the three special globals keep their rules in test mode too.

## XWayland

X11 has no isolation between its clients: any X client can read any other X client's window contents, keystrokes and selections. Polo cannot change that, so its isolation stops at the X server. All X programs together count as one Wayland client, and none of them is trusted. Native Wayland programs are preferred for anything sensitive.

What Polo does:


- **One trusted channel to the X server.** Polo starts Xwayland itself with two socketpairs:
  - a Wayland connection (`WAYLAND_SOCKET`, with `WAYLAND_DISPLAY` removed);
  - the window-manager connection (`-wm`).

  That Wayland client is marked as the X server. It alone may bind `xwayland_shell_v1` and `zwp_xwayland_keyboard_grab_manager_v1`. It is not trusted with any privileged global. 
- **Authenticated X connections.** Each X server start writes a fresh `MIT-MAGIC-COOKIE-1` to
  an `-auth` file:
  - the cookie comes from `getrandom`, 16 bytes;
  - the file is created with `mkstemp` and mode 0600;
  - the file is removed when the X server stops.

  The listening sockets (abstract and `/tmp/.X11-unix`) are passed with `-listenfd`, so X clients still need the cookie.
- **X windows are hidden while locked.** Override-redirect windows are hidden too, and no X window gets keys or buttons while locked.
- **Hostile X clients are expected.** Every property the XWM reads is checked for type, format and length before use:
  - list reads are capped (2 Mi values, 256 atoms);
  - size hints are held to 0..32767;
  - struts beyond 2^20 or with end < begin are dropped;
  - icons above 1024 × 1024 are refused;
  - transient-for references are cleared when a window is destroyed.
- **The X server is exempt from resource limits,** because it holds every X client's objects.
  An X client that floods the X server is the X server's problem; Polo's limits apply to our native clients.



