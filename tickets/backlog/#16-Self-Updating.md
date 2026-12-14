# #16 — Self updating

**Type**: Feature
**Status**: Backlog

## Summary
The app should be able to update from the update menu item - ie if it finds there is an update, there should be an ‘update now’ button to download and install the update.

## Notes
- Check for Updates already compares this binary with the latest GitHub release. The only choice when one exists is View Release, which opens the browser. Nothing is downloaded.
- The release asset is `corkboard-macos.zip`, one ad-hoc signed file named `corkboard`. Update Now should take that asset, check the zip really is that one file, and replace the binary that is running. A normal install is `/usr/local/bin/corkboard`. A copy launched from somewhere else should update that copy, not a hard-coded path.
- Replacing the file leaves the current process on the old image. The app has to start the new binary and quit.
- A downloaded file arrives with the quarantine flag. That flag has to be cleared or the next launch is blocked.
- `/usr/local/bin` may not be writable. If the swap cannot be done, leave the old binary in place and say so.
- `corkboard --update` only prints the result. Keep that as a check. Installing from the terminal wants its own explicit flag so a check does not replace the binary.
- Releases are built on `macos-latest`, which is Apple Silicon. An Intel Mac would be offered a binary it cannot run.
- Sparkle wants an app bundle and an appcast. This ship is a single binary, so a download-and-swap fits the current release better.
