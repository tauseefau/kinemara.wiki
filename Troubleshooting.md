# Troubleshooting

**Port in use?** Kinemara tries the next free port automatically. Use the address printed in the console window.

**Windows SmartScreen warning?** The build is not code-signed. Check the file came from the [Releases page](https://github.com/tauseefau/kinemara/releases/latest) before choosing **More info → Run anyway**. If you're unsure, compare its checksum with `SHA256SUMS.txt`.

**No sound in the recording?** Check the microphone under **Devices**. To record a tab's sound, tick "Share tab audio" when the browser asks what to share.

**No Pop out button?** Pop out needs Chrome or Edge.

**Import or render fails?** `ffmpeg` and `ffprobe` are missing. On Windows keep them next to `kinemara.exe`; on Linux install them on `PATH`.

**Create says HyperFrames is not ready?** Install Node.js, restart Kinemara and stay online.

**Auto captions or voiceover fail?** Open the AI page and use **Test speech**. Ollama can't do speech; choose VoiceStudio or another speech API.

**Installing an update?** Close Kinemara first, including any console window left open, then run the installer. Your recordings and settings are kept.

Still stuck? [[Report a bug]].
