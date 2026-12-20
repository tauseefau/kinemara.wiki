# Install and update

## Download

Get the latest files from the [Releases page](https://github.com/tauseefau/kinemara/releases/latest):

| Platform | File | Notes |
| --- | --- | --- |
| Windows x64 | `kinemara-<version>-windows-x64-setup.exe` | Recommended. Per-user installer, no admin rights. |
| Windows x64 | `kinemara-<version>-windows-x64-portable.zip` | Unzip anywhere and run `kinemara.exe`. |
| Linux x64 | `kinemara-<version>-linux-x64` | Needs `ffmpeg` and `ffprobe` on `PATH`. |

`SHA256SUMS.txt` on the same page lists the checksums.

## First run (Windows)

1. Run the installer, then start **Kinemara** from the Start Menu or Desktop. For the portable zip, run `kinemara.exe`.
2. Your browser opens `http://127.0.0.1:3001`. Keep the console window open while you use Kinemara; close it (or press Ctrl+C) to quit.
3. The build is not code-signed, so SmartScreen may warn you the first time. Check that the file came from the Releases page above, then choose **More info → Run anyway**.

`ffmpeg.exe` and `ffprobe.exe` sit next to `kinemara.exe`; keep them together.

## Updating

Kinemara checks GitHub at most once a day and shows a banner when a newer version exists.

1. Close Kinemara, including any console window left open.
2. Download and run the new installer. It updates in place.

You don't need to uninstall first, and you can skip versions. Your recordings and settings are kept.

## Where your data lives

| System | Folder |
| --- | --- |
| Windows | `%LOCALAPPDATA%\Kinemara` (older installs keep `%LOCALAPPDATA%\Clip`) |
| macOS | `~/Library/Application Support/Kinemara` |
| Linux | `$XDG_DATA_HOME/kinemara` or `~/.local/share/kinemara` |

Change it with `--data <DIR>` or `KINEMARA_DATA`. Uninstalling does not delete your recordings.

## Command line options

```
kinemara [OPTIONS]

  --port <PORT>     Port to listen on (default: 3001; uses the next free port if busy)
  --data <DIR>      Folder for recordings, brand assets and the database
  --token <TOKEN>   Require a token to open the app (env: KINEMARA_TOKEN)
  --no-open         Do not open the browser automatically
  --ffmpeg <PATH>   Use a specific ffmpeg executable
  --ffprobe <PATH>  Use a specific ffprobe executable
  -h, --help        Show help
  -V, --version     Show the version
```

Set `KINEMARA_NO_UPDATE_CHECK=1` to turn off the update check.

## Build from source

See the [README](https://github.com/tauseefau/kinemara#build-from-source): Rust stable, then `./scripts/build-linux.sh`, or `./scripts/build-windows.sh` to cross-compile the Windows build.
