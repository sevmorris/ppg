# Changelog

All notable changes to Perfect Passwords Grabber are documented here. Every released version has a matching `v*` git tag. The entries start at 1.7, the first version with curated release notes; for anything older, read the commits between its tags.

Write a version's entry before releasing it, and put the same prose in `release-notes/v<version>.md`: `release.sh` publishes that file as the release's notes, and stops when it is missing.

## [Unreleased]

**Developer**
- `release.sh` no longer waits for CI. It stops only when the commit's CI run has failed, or a job in an unfinished run has, and warns when CI has no result yet. It still runs the test suite itself before it builds.
- CI's Mac tests run only when they are started by hand, with `gh workflow run ci.yml`. `release.sh` still runs the full suite before it builds.
- The shared-files check compares against Downlord too, the tenth app that carries them.

## [1.11] — 2026-12-23

Perfect Passwords Grabber can update itself when it is kept on another drive. This takes effect from the update after this one, because the version you have now installs this one.

**Fixed**
- **Perfect Passwords Grabber can update itself when it is kept on another drive.** macOS can report 0 free space there however much is free, and the updater then said there wasn't enough disk space to install the new version. It now goes by the plain free-space figure when that happens.

**Developer**
- `SelfUpdater.swift`, shared verbatim with the sibling apps, falls back to `volumeAvailableCapacity` when `volumeAvailableCapacityForImportantUsage` is 0. All ten copies changed together.
- The shared updater also finishes its relaunch when an open sheet makes macOS refuse to quit the old copy.
- CI tests with Xcode 27.3, the version releases are built with, in place of 27.0.
- `release.sh` refuses to release a commit unless GitHub's CI run for it finished green; `--allow-red-ci` overrides it.
- `release.sh` re-checks that nothing else has moved the clone's `HEAD` before each commit and the push, and commits only the release's own files.
- The self-updater's disk image tests skip when hdiutil cannot mount the image, as they already did when it could not build one.

## [1.10] — 2026-11-13

Updating is sturdier. Most of this takes effect from the update after this one, because the version you have now installs this one.

**Changed**
- **Cancel stops an update at once.** While Perfect Passwords Grabber was checking a download, Cancel waited for the check to finish.
- **A download that stalls is given up.** An update stops waiting when the download makes no progress for 30 seconds, or runs past 15 minutes, and offers the download instead. A slow connection could leave it waiting indefinitely.
- **An update stops early when the disk can't hold it.** It checks the free space as the download starts and again before the new version is unpacked, rather than failing partway.
- **A copy that can't update itself where it is says so up front.** On a drive that can't swap an app in one step, such as an exFAT or network drive, the prompt explains and offers **Download**. It used to download everything first and then fail.

**Developer**
- `SelfUpdater.swift`, shared verbatim with the sibling apps, runs hdiutil and ditto with a deadline and real cancellation, and limits downloads by stall time, size and free space. All ten copies changed together.
- `release.sh` prunes no release pages unless the list of releases it must keep proves itself, and the shared-files check compares against Transcoder, the newest sibling app.

## [1.9] — 2026-11-01

**Added**
- **Perfect Passwords Grabber updates itself.** The update prompt now offers **Update and Relaunch**. Perfect Passwords Grabber downloads the new version, checks that it's a signed release, replaces itself and reopens, with no disk image to open or app to drag. This starts with the update after this one: to get this version, download it as usual.

**Changed**
- **If Perfect Passwords Grabber can't update itself, it says why.** A copy running from the disk image, or one you don't have permission to change, still offers **Download**, with the reason. So does any update that fails, and the installed app is left as it was.

**Developer**
- `SelfUpdater.swift` is shared verbatim with the sibling apps and needs no update feed or new key: it relies on the Developer ID signature that release DMGs and apps already carry.

## [1.8] — 2026-10-05

**Changed**
- **A new icon.** Perfect Passwords Grabber now looks like the other apps it sits beside: an orange asterisk, the character a password field shows in place of each letter, on the same blue as WaxOnWaxOff, ClipHack, FilmStrip and KeyVault. It is also drawn to Apple's icon grid, so it no longer looks larger than the icons around it in the Dock.

There are no changes to how passwords are fetched, displayed or copied.

**Developer**
- `tools/icon/make-appicon.py` generates `assets/AppIcon.icns` (Pillow and `iconutil`), and its output is the same from run to run. `assets/icon-source.png`, the old artwork, is gone.
- `release.sh` no longer prunes the newest release for an older minimum macOS, since that is the last version those Macs can run.

## [1.7] — 2026-10-04

**Changed**
- **Perfect Passwords Grabber now requires macOS 15 (Sequoia) or later.** It ran on macOS 13 and 14 until now. GitHub no longer offers macOS 14 to test on, so nothing could check the app there any more.
- **Check for Updates won't offer a version this Mac can't run.** From this release on, every release says which macOS it needs, and the update check reads it. When a newer version needs a newer macOS than this Mac has, Check for Updates… says which macOS that is instead of offering the download, and the check at launch says nothing.

There are no changes to how passwords are fetched, displayed or copied.

**Developer**
- `Package.swift` declares `.macOS("15.0")` (`.v15` would need swift-tools-version 6.0 and Swift 6 language mode), and the app's `NSApp.activate()` calls lose their macOS 13 fallback.
- CI tests on `macos-26` and GitHub's `xcode-27` runner (macOS 27, Xcode 27.0) as well as `macos-15`.
