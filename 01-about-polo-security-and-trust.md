Polo is the compositor, window manager, and the session manager of a MATE session, all in one process. Whatever it gets wrong, every program in the session gets wrong. This document covers what Polo protects, how, and what has to be tested before a change goes in.

What Polo protects:

- **Clients from each other.** A Wayland client sees only its own windows, pixels and input. The few protocols that cross that line are given only to programs Polo trusts.
- **The locked screen.** Nothing but the screen locker is shown or gets input while the session is locked, whatever happens to the locker, the monitors or the X server.
- **The compositor from its clients.** A client cannot crash Polo or exhaust its memory with malformed requests, X properties or floods of objects.

What Polo does not protect against:

- Programs running as the same user outside the session. They can `ptrace` the session's processes, read its files and change its settings.
- **X clients spying on each other.** Every X client can read every other X client's windows and input. 
- What a trusted program does with the protocols it is given.

## Trust model

A client may see a privileged global only if one of these holds:

1. **Polo started it as trusted**. This covers:
   - the session's required components;
   - the programs in `org.mate.polo.session trusted-components` (by default mate-panel, caja, mate-screensaver, mate-settings-daemon, mate-clipboard, rojo(if exists), xdg-desktop-portal-wlr, polkit-mate-authentication-agent-1, ibus-daemon and fcitx5);
   - Our beloved Polo Shell (polo-shell-ui);
   - the locker from `locker-command`;
   - everything given with `--exec`.
2. **It is Polo itself.** These are Polo's own internal clients (cursor, pixel buffers).
3. **Its executable is on `trusted-executables`, and the file is a root-owned regular file that nobody else can write.** This is for programs that D-Bus starts rather than Polo, such as the portal backend `xdg-desktop-portal-wlr` (the default list holds its three usual paths).
   Polo takes the connecting process's pid from the socket credentials and reads
   `/proc/<pid>/exe` when the client asks for the global. These files do not qualify:
   - a file owned by a user;
   - a file a group or others can write;
   - a file deleted after the process started.
   The key applies as soon as it changes.
4. **It descends from a screenshot helper Polo started.** When a keybinding runs `polo-screenshot`, the programs it starts (grim, wl-copy) are trusted while the helper runs, and only if their own executable is root-owned and unwritable. Running grim from a terminal does not qualify.

A client that came through a security context (Flatpak, Snap(booo)) is **never** trusted, whatever its executable is. No privileged global is advertised to it.

To trust another program:
- if Polo starts it, add its desktop id or program name to `trusted-components`;
- if something else starts it, add its absolute path to `trusted-executables`.

The decision is made in Vala (`src/core/trust.vala`, with the file and process checks in `src/policy/trust-rules.vala`). The C side only asks, through libwayland's global filter (`lib/backend/server.c`).

### Trusted socketpair

Polo can tell which connection belongs to a program it started because the program never connects through the public socket:
- for a trusted launch, Polo creates a `socketpair`, turns one end into a Wayland client and marks that client trusted before the program exists;
- the other end is passed to the child as `WAYLAND_SOCKET` (`src/core/spawn.vala`);
- libwayland in the child consumes `WAYLAND_SOCKET` when it connects.

The child's environment still has `WAYLAND_DISPLAY`, so programs it starts in turn connect to the public socket like anyone else and are not trusted. Trust is never inherited by child processes, except for the screenshot helper's children under rule 4. The X server gets the same kind of socketpair. These will be handled much in detail when xwayland wiki is done.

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

Everything not in these tables (`wl_compositor`, `xdg_wm_base`, `wl_seat`, `wl_output`,`xdg_activation_v1`, the text-input, inhibitor, decoration and other ordinary protocols) is available to every client.

### What a denied client sees

The global is missing from its registry, as if Polo did not implement it. Polo logs `denied privileged <global> to untrusted client pid N (<exe>)` once per client and global, so a tool that stopped working shows up in the log. A locker that is turned away is logged as `only trusted lockers may lock`.

<img width="200" height="170" alt="file_0000000059bc81fb8617e059e0b8830d" src="https://github.com/user-attachments/assets/335cd78f-cd46-4c0a-ad20-6a4f1b0f51f9" />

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



