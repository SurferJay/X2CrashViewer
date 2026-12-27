# XCOM 2 Crash Viewer - A debugging tool for X2

This is a tool that can inspect XCOM 2 crash minidump (`.dmp`) files. It shows the UnrealScript stack with its variables, the engine stack, the game log, and lets you search every object in the dump.

<p align="center">
  <a href="Preview1.jpg"><img src="Preview1.jpg" width="20%" alt="Preview 1"></a>
  <a href="Preview2.jpg"><img src="Preview2.jpg" width="20%" alt="Preview 2"></a>
  <a href="Preview3.jpg"><img src="Preview3.jpg" width="20%" alt="Preview 3"></a>
  <br>
  <a href="Preview4.jpg"><img src="Preview4.jpg" width="20%" alt="Preview 4"></a>
  <a href="Preview5.jpg"><img src="Preview5.jpg" width="20%" alt="Preview 5"></a>
  <a href="Preview6.jpg"><img src="Preview6.jpg" width="20%" alt="Preview 6"></a>
</p>

<details>
<summary>Show the previews larger</summary>

<img src="Preview1.jpg" width="100%" alt="Preview 1">

<img src="Preview2.jpg" width="100%" alt="Preview 2">

<img src="Preview3.jpg" width="100%" alt="Preview 3">

<img src="Preview4.jpg" width="100%" alt="Preview 4">

<img src="Preview5.jpg" width="100%" alt="Preview 5">

<img src="Preview6.jpg" width="100%" alt="Preview 6">

</details>

## How to use

1. Download the html file.
2. Put it in your `my games\XCOM2 War of the Chosen\XComGame\Logs\` directory.
3. Open it in Chrome or Edge and follow its instructions.

## Notes

- War of the Chosen only (build 469133).
- Runs offline. The HTML file is the whole program, in readable text.
- **Copy report** redacts your PC, Windows and Steam names. The `.dmp` and log files themselves aren't redacted, so be careful sharing those.
- Only tested on a crash I forced so far. If it chokes on yours, [let me know](https://github.com/SurferJay/X2CrashViewer/issues).
