# Changelog

## Unreleased

- Floating windows show one set of titlebar buttons again. When the service
  restored saved workspace layouts, it ran Omarchy's layout setup a second
  time, and that setup adds the titlebar buttons. Each floating window then had
  two sets. The service now skips the buttons when it runs that setup.

## 0.4.1

- Super+L reaches scrolling again on newer Omarchy. Omarchy changed its layout
  cycle from tiling, scrolling, floating to tiling, floating, scrolling. The
  plugin had the old last step built in, so it went from floating back to equal
  tiling and skipped scrolling. It now reads the last step from the installed
  Omarchy command, so both orders work.
- Retry the hy3 download when the network is not up yet. After a Hyprland
  update the service rebuilds at login, often before the network is up. The
  download failed and the service stopped until you disabled and enabled the
  plugin. Now it tries again after 5, 10, 30, and then every 60 seconds while
  the plugin is enabled.

## 0.4.0

- Add equal tiling as one more step in Omarchy's workspace layout cycle.
  Super+L and the display key step forward through equal tiling, tiling
  (dwindle), scrolling, and floating. Super+Alt+L steps back. Omarchy's own
  command makes each step between its layouts, so they stay as Omarchy made
  them. Before, the plugin replaced Super+L with a toggle between equal tiling
  and scrolling. Floating was out of reach, and Omarchy's other layout keys
  changed the workspace to dwindle. An Omarchy release without workspace modes
  keeps that toggle.
- Workspaces start with equal tiling when no default layout is saved in
  Omarchy. A default saved under Appearance > Workspace Layout stays in charge.
- On a floating window, Super+Shift+arrows now swap windows, as Omarchy does
  without the plugin. Before, they moved the window in that direction.
- Build on Hyprland 0.57. The builder selects the hy3 source and patch for the
  installed Hyprland release, 0.56.x or 0.57.x, and builds again after an
  upgrade. Other releases stop before any download, with a message that names
  the supported versions. On Hyprland 0.57.2 the layout tests pass in a nested
  compositor. The plugin lifecycle test has not yet run there.
- Fix Super+Alt+P on a special workspace with Hyprland 0.57. These workspaces
  have no numbered id there, so the shortcut counted the windows of all
  workspaces and never made a priority column.
- Super+L does nothing on a named workspace, like Omarchy's own layout toggle.
  It used to save a layout file under the internal id of the workspace. On
  Hyprland 0.57 a named workspace has no such id.
- The session test loads Omarchy's own helper modules in place of a copy of
  one function. It runs again on current Omarchy stable and edge.
- Keep the service running when it receives SIGTERM. A broad `pkill` used to
  stop it, which unloaded hy3 and returned Omarchy's default Super+L. That
  binding could then save the wrong layout for a workspace. A build that the
  signal stops runs again, and its leftover compiler processes stop.
- Add `install.py --check` and automatic checks before fresh builds, with
  missing tools and development libraries listed by their Arch package names.
- Document the dependency setup command and add an equal-tiling preview.
- Replace the README preview with an animated recording of real key presses:
  windows open at equal widths, then stack, move, and use the priority column.

- Build with fixed system tools and a clean environment. Start Python without
  inherited loader settings or Python startup hooks.
- Limit archive downloads to 8 MiB and 120 seconds, with a 15-second connection
  timeout. Require curl 8.4.0 or newer and verify checksums in fixed-size chunks.
- Rebuild native libraries cached before the build environment changes.

## 0.3.1

- Honor Omarchy's single-window aspect ratio and tolerance, including the
  Super+Ctrl+Backspace square-window toggle.
- Keep Super+J available to switch a split between horizontal and vertical.
- Fix native window grouping with Super+G by keeping the layout's target
  references in sync when Hyprland creates or dissolves a group.

## 0.3.0

- Add Super+Alt+P. It gives the middle of three columns half the workspace
  width, and the side columns share the rest. Press it again to make all tiles
  equal.
- Stop resetting sizes when windows open, close, move, or float, and when you
  switch workspaces. hy3 already gives each new tile an equal share. A config
  reload still rebuilds the layout with equal tiles.
- Use Omarchy's default Super+T binding again.

## 0.2.0

- Add an Omarchy service manifest and QML entry point for `omarchy plugin add`.
- Build and load hy3 while enabled without editing Hyprland configuration files.
- Restore saved configuration on disable and removal.
- Handle compositor reload, shell restart, plugin update, and interrupted builds.
- Reject an existing hy3 setup without unloading it.
- Test the actual Omarchy plugin commands in an isolated shell and compositor.

## 0.1.0

- Document the goal of replicating Pop!_OS COSMIC's tiling and window movement.
- Package the existing equal-tiling setup for Omarchy with Hyprland 0.56.2.
- Add directional group movement, automatic equal sizing, and scrolling toggle.
- Build pinned hy3 source with a verified checksum.
- Preview installation, back up changed files, and support rollback.
- Preserve configuration edits made while installation is being prepared.
- Balance tiles after floating and restore layouts from custom state directories.
- Test installation in temporary homes and movement in a nested compositor.
