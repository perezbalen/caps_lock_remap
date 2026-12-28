# Known limitations

- **Not yet validated for daily use.** The automated checks cover state transitions, not actual Windows input delivery.
- Sleep/resume and lock/unlock reset handling is implemented, but repeated lid, power, and session transitions still need testing on real hardware.
- Windows can silently remove a keyboard hook. Automatic detection of that condition is not implemented; the tray may still appear enabled. Use **Retry input handling** if mapping stops working.
- The app cannot remap keys while its process is stopped. Unexpected termination may leave injected modifier state behind.
- Automatic crash recovery and diagnostic logging remain planned work. Startup registration, UAC cancellation, and actual sign-in behavior still require interactive validation.
- A second launch reports that an instance is already running rather than opening its Settings window.
- Remote Desktop, virtual machines, games, and ARM64 are outside the initial supported scope.

See the [design and acceptance checklist](docs/design.md) for implementation status, reliability boundaries, and planned work.


## Published output:

```text
artifacts/win-x64/CapsLockRemap.exe
```

The Portable profile targets Windows x64, embeds debug symbols, and excludes the .NET runtime. Build artifacts are ignored by Git. Publishing does not launch the app or configure startup.

Ten transition checks and one startup task-definition check currently cover repeat suppression, tap behavior, physical modifier overlap, reset behavior, and input-injection failure. Manual Windows integration testing remains necessary.

## Contributing

Read [docs/design.md](docs/design.md) before changing behavior. Keep its implementation status and acceptance checklist current, and include relevant build and validation results with changes.

When reporting an input problem, include your Windows version, whether the app was elevated, your hold/tap settings, any other keyboard remappers in use, and steps to reproduce. Do not include sensitive text or personal shortcut contents.
