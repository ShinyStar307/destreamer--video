# Destreamer

Save Microsoft Stream videos for offline enjoyment.

**Version:** 2.1.0

**Description**

- Destreamer lets you download videos from Microsoft Stream by performing an authenticated session and using FFmpeg to capture HLS streams.

**Features**

- Login through a Chromium instance (puppeteer) and cache tokens
- Download video + optional closed captions
- Re-encode or pass-through audio/video tracks using FFmpeg
- Output filename templating and per-video output directories
- Simulate mode for printing metadata without downloading

**Requirements**

- Node.js (12+ recommended)
- npm/yarn
- FFmpeg available on PATH (used to download and mux HLS streams)
- (Puppeteer will download a compatible Chromium binary automatically)

**Quick install (from source)**

```bash
git clone https://github.com/snobu/destreamer.git
cd destreamer
npm install
npm run build
# run directly
node build/src/destreamer.js [options]
```

You can also use the provided platform scripts (`destreamer.sh`, `destreamer.ps1`, `destreamer.cmd`) to run the built script.

**Basic usage**

- Download a single video by URL:

```bash
node build/src/destreamer.js -i https://web.microsoftstream.com/video/<GUID>
```

- Download multiple videos (space separated list):

```bash
node build/src/destreamer.js -i <url1> <url2> <url3>
```

- Use an input text file (one URL per line, optionally followed by an output directory):

```bash
node build/src/destreamer.js -f urls.txt
```

**Common options**

- `-u`, `--username` : Prefill the login email address for the interactive login.
- `-i`, `--videoUrls` : List of video/group URLs.
- `-f`, `--inputFile` : Path to a `.txt` file with URLs (optionally with per-line output dir).
- `-o`, `--outputDirectory` : Directory where downloads are saved (default: `videos`).
- `-t`, `--outputTemplate` : Template for output filename (default: `{title} - {publishDate} {uniqueId}`).
- `-k`, `--keepLoginCookies` : Let Chromium persist identity cookies for future runs.
- `-x`, `--noExperiments` : Disable rendering thumbnails in the console.
- `-s`, `--simulate` : Print metadata without downloading video.
- `-v`, `--verbose` : Enable verbose logging.
- `-cc`, `--closedCaptions` : Check for closed captions and prompt which to download.
- `--vcodec` : Re-encode video track (FFmpeg codec) or `none` to disable video (default: `copy`).
- `--acodec` : Re-encode audio track (FFmpeg codec) or `none` to disable audio (default: `copy`).
- `--format` : Output container format (e.g. `mkv`, `mp4`) (default: `mkv`).
- `--skip` : Skip download if output file already exists.
- `--nc`, `--noCleanup` : Do not delete partial output on FFmpeg error.

**Output template elements**

The `--outputTemplate` option supports the following template elements:

- `title`
- `duration`
- `publishDate`
- `publishTime`
- `author`
- `authorEmail`
- `uniqueId`

Example template:

```bash
node build/src/destreamer.js -i <url> -t "{title} - {publishDate} {uniqueId}"
```

**Input file format**

The input `.txt` file accepts one URL per line. Optionally, you can append an output directory after the URL separated by whitespace to override the global output directory for that specific URL.

Example `urls.txt`:

```
https://web.microsoftstream.com/video/<GUID1>
https://web.microsoftstream.com/video/<GUID2> custom-output-dir
```

**Notes & Troubleshooting**

- Ensure `ffmpeg` is installed and in your `PATH` otherwise downloads/muxing will fail.
- If running on Windows, prefer PowerShell or `cmd.exe` to avoid terminal limitations that affect the progress bar.
- Use `--simulate` to validate inputs and templates without invoking FFmpeg.

**Development**

- Build: `npm run build`
- Test: `npm test` (after build)
- Lint: `npm run lint`

**Contributing**

Contributions are welcome. Open issues or PRs on the upstream repository at https://github.com/snobu/destreamer.

**License**

This project is licensed under the MIT License. See the `LICENSE` file for details.
