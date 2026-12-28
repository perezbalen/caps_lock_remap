# Caps Lock Remap

<p align="center">
  <img src="icons/icon.png" alt="Caps Lock Remap icon" width="128">
</p>

Use Caps Lock to make keyboard shortcuts easier to press. By default, holding **Caps Lock** is like holding **Ctrl + Alt + Shift** together. You can also give a quick tap a separate job, like pressing **Esc**.

**[Download Caps Lock Remap for Windows 11 x64](https://github.com/perezbalen/caps_lock_remap/releases/download/v0.1.0-alpha.1/CapsLockRemap.exe)** · [Alpha v0.1.0-alpha.1](https://github.com/perezbalen/caps_lock_remap/releases/tag/v0.1.0-alpha.1)

This is an early test version. You can turn it off at any time to get normal Caps Lock behavior back.

## Install and start

1. If you don’t already have it, install the [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/10.0). Under **.NET Desktop Runtime**, choose **Windows x64**.
2. Download **CapsLockRemap.exe** above and save it in a folder where you want to keep it. The app needs no separate installer.
3. Close any other app or script that changes what Caps Lock does.
4. Double-click **CapsLockRemap.exe**. Settings opens the first time you run it.

## Try a shortcut

For a quick test, select **Ctrl** only under **Hold Caps Lock to press**, then click **Save**. Open Notepad, type a few words, and press **Caps Lock + A**. All your text should be selected, just as if you’d pressed **Ctrl + A**.

To change your setup, double-click the app icon near the Windows clock. If you don’t see it, click the **↑** arrow to show hidden icons.

- **Hold** — Choose any combination of Ctrl, Alt, Shift, and Windows. With the default settings, **Caps Lock + S** sends **Ctrl + Alt + Shift + S**. What happens depends on the shortcut you’ve set up in your app or PowerToys.
- **Tap** — A quick tap does nothing by default. Choose a tap action such as **Escape** to use Caps Lock as a second Esc key. Pressing another key while holding Caps Lock cancels the tap.

Click **Save** after making changes. Closing Settings leaves the app running.

## Pause, start automatically, or quit

Right-click the app icon near the clock.

- Uncheck **Enabled** to use Caps Lock for capital letters again. Check it to turn your shortcuts back on.
- Select **Start with Windows** to run the app when you sign in. Windows may ask for administrator approval.
- Choose **Exit** to quit the app.

If shortcuts stop working, check that **Enabled** is on, then choose **Retry input handling**. See [known limitations](docs/known_limitations.md) for more details.

## Remove the app

Uncheck **Start with Windows** if you turned it on, choose **Exit**, then delete **CapsLockRemap.exe**.
