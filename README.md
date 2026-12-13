<p align="center">
  <img src="depiction/icon.png" width="160" alt="LockScreenRestore">
</p>

<h1 align="center">LockScreenRestore</h1>

> [!WARNING]
> **No longer maintained.** LockScreenRestore is stable and 1.9.8 is the final version. I'm focusing on legacy jailbreak projects now and don't have the time to keep working on it, so there won't be further updates or issue fixes.

Brings the iOS 15 lock screen back to iOS 16: clock, notifications, music player, unlock animation and wallpapers. Every part has its own switch.

<p align="center">
  <img src="screenshots/lockscreen.png" width="200" alt="Lock screen with the iOS 15 clock, padlock and Focus pill">
  &nbsp;
  <img src="screenshots/notifications.png" width="200" alt="iOS 15 notification cards listed under the clock">
  &nbsp;
  <img src="screenshots/music.png" width="200" alt="iOS 15 music player with large artwork">
</p>

## Installation

Add `https://aronsz26.github.io/` in Sileo or Zebra, or download the `.deb` from the [latest release](../../releases/latest). Rootless jailbreaks on iOS 16 only. iPhones with Dynamic Island are not adjusted.

If your iPhone lands in Safe Mode, turn that part off in **Settings → Tweaks → LockScreenRestore** or uninstall the package.

## Building

```bash
export THEOS=~/theos
make package FINALPACKAGE=1
```

Needs [Theos](https://theos.dev) and the iOS 16.5 SDK.

## Thanks

Thanks to everyone who tested LockScreenRestore and reported issues. Special thanks to @DasherLV for all the testing and feedback, and to @QazarXD, @GrooveMusic10, @Mortyick, @ddqdb, @0xl0cal, @rpocpab-spec and @j8t12 for their reports. Thanks to @yaowell for the roothide and rootless builds, and to [SniperGER](https://github.com/SniperGER/iOS-Wallpapers) for the wallpaper archive.

## License

[MIT](LICENSE). Feel free to fork it.
