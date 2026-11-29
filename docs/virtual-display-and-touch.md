# Using the iPhone screen in a window (no VNC needed)

Before this change, the VM ran with no window, and the only way to see the
iPhone was VNC. Now `vphone-aio.sh` opens a window with the iPhone screen,
and you control it with the mouse. VNC and SSH still work as before.

## How to use it

| Mouse | iPhone |
| --- | --- |
| Click | Tap |
| Click and drag | Swipe |
| Drag up from the bottom edge | Go home |
| Right-click | Two-finger touch |

## What was wrong, and the fix

There were three problems. All three fixes are in
[`patches/virtual-display-touch.patch`](../patches/virtual-display-touch.patch).

1. **No window.** `boot.sh` started the VM with `--no-graphics`.
   **Fix:** remove that flag from `boot.sh`.

2. **The window ignored the mouse.** vphone-cli started as a command-line
   program and never ran the macOS event loop (`NSApp.run()`). The VM drew
   the screen into the window, but clicks were never delivered to it.
   **Fix:** start the event loop after the window opens
   (`Sources/vphone-cli/VPhoneCLI.swift`). It runs inside the main run loop
   that is already going, so the program still exits when the iPhone shuts down.

3. **Clicks did not become touches.** The iPhone has a touch screen, not a
   mouse, so each click has to be sent as a touch. vphone-cli has a view that
   does this (`VPhoneVMView`), but on macOS 16 and later (that includes
   macOS 26) it used Apple's plain view instead, which does not send touches
   to this VM. The touch view also passed every click on to Apple's view,
   which grabbed the mouse.
   **Fix:** always use the touch view, and stop passing a click on once it has
   been sent as a touch (`Sources/vphone-cli/VPhoneVMWindow.swift`). The
   current [vphone-cli](https://github.com/Lakr233/vphone-cli) handles clicks
   the same way.

The first time you click, the terminal prints one line such as
`[vphone] touch: first touch sent (...)`. If the mouse does nothing, that line
tells you which step failed.

## How the patch is applied

`vphone-aio.sh` applies every file in `patches/` after it extracts
`vphone-cli/`, and skips a patch that is already applied. Running the script
again is safe.

To apply it by hand:

```sh
patch -d vphone-cli -p1 < patches/virtual-display-touch.patch
```

To undo it:

```sh
patch -d vphone-cli -p1 -R < patches/virtual-display-touch.patch
```

`boot.sh` rebuilds vphone-cli every time it starts, so the change takes effect
on the next start.

## Stopping the VM cleanly

Ctrl+C ends the VM at once, like pulling the power. To shut iOS down
properly first, run this over SSH:

```sh
ssh -p 22222 root@127.0.0.1      # password: alpine
/var/jb/sbin/shutdown -h now
```

The window closes and vphone-cli exits on its own once iOS is off.

## Tested on

An Apple M4 Max running macOS 26.5.2, with the iOS 26.1 VM from this
repository. Clicks in the window were sent to the VM as touches.
