# Convert for DaVinci Resolve — Right-Click Converter

A Windows File Manager right-click tool that converts a video into DaVinci Resolve-friendly files: an **AAC audio file** and a **replacement video**. Instead of manually digging through FFmpeg commands or forums, right-click the video and choose **Convert for DaVinci Resolve**.

This is meant as a simple one-click workaround for the common problem: *“How do I bring audio into DaVinci Resolve?”*

> Windows only. Not affiliated with Blackmagic Design.

## What it does

For a video like:

```text
my-video.mp4
```

the tool creates Resolve-friendly output such as:

```text
my-video.resolve.m4a   # AAC audio
my-video.resolve.mp4   # replacement video
```

You can then import the generated files into DaVinci Resolve. If Resolve still does not pick up the audio automatically, import the AAC audio file separately and link it to the replacement video.

## Features

- Adds a **right-click context-menu option** in Windows File Manager/Explorer
- Creates an **AAC audio file** for import into DaVinci Resolve
- Creates a **replacement video file** for a smoother import workflow
- Runs locally with FFmpeg — no uploads, no telemetry
- Simple `.bat`-based installer
- Easy uninstall script

## Requirements

- Windows 10 or Windows 11
- [FFmpeg](https://ffmpeg.org/) — either bundled in `bin/` or available on `PATH`
- Administrator rights **once**, to install the File Manager context menu
- DaVinci Resolve

## Installation

1. Download or clone this repository.
2. Review the `.bat` scripts before running them as Administrator.
3. Right-click the installer `.bat` file and choose **Run as administrator**.
4. The installer adds the File Manager right-click menu entry.

After installation, right-click a supported video file and choose:

```text
Convert for DaVinci Resolve
```
<img width="712" height="830" alt="image" src="https://github.com/user-attachments/assets/9464e46e-5cf7-425b-9fbc-9a678cc11bb2" />

## Usage

1. In Windows File Manager, right-click a video file.
2. Choose **Convert for DaVinci Resolve**.
3. Wait for FFmpeg to finish.
4. Import the generated audio and/or replacement video into DaVinci Resolve.

If DaVinci Resolve does not automatically link the audio, import the generated `.m4a`/AAC file separately and link it manually.

## Uninstall

Run the included uninstall `.bat` file as Administrator to remove the File Manager context-menu entry.

## How it works

- The installer `.bat` adds a Windows Explorer context-menu entry.
- The converter calls FFmpeg to generate:
  - an AAC audio file
  - a replacement video file
- Output is written locally next to the source file or into a `Resolve_Output` folder, depending on your script configuration.

No files are uploaded anywhere.

## Troubleshooting

### The right-click menu does not appear

- Make sure you ran the installer `.bat` **as Administrator**.
- Restart Windows Explorer or reboot.
- Confirm the registry entry was added.
- Check that you are right-clicking a supported video file type.

### FFmpeg is not found

- Place `ffmpeg.exe` in the `bin/` folder, or
- Add FFmpeg to your system `PATH`.

### Conversion fails

- Try a file path without special characters or very long folder names.
- Run the converter from Command Prompt to see the full error message.
- Confirm the source video is not corrupted or locked by another program.

### DaVinci Resolve still does not see the audio

- Import the generated AAC `.m4a` file manually.
- Some Resolve builds/platforms are pickier about AAC. If AAC still fails, consider adding a WAV/PCM output option as a fallback.
- Try importing the replacement video and audio into a new timeline.

## Notes and limitations

- This tool is Windows-only.
- Always test on copies of important media.
- AAC compatibility can vary by DaVinci Resolve version and platform.
- This project is not affiliated with Blackmagic Design.
- License: [choose a license, e.g. MIT]

## Development

Main files:

```text
install.bat      # adds the File Manager right-click entry; run as Administrator
uninstall.bat    # removes the context-menu entry; run as Administrator
convert.bat      # runs the FFmpeg conversion
bin/ffmpeg.exe   # optional bundled FFmpeg
```

## License

[MIT / GPL / other — replace with your chosen license]
