## Download everything at once

One command downloads every episode into a tidy folder, with one subfolder per subject, and puts the English subtitles inside each video. Run the same command again later and it only downloads the episodes you don't have yet. Everything takes about 3.6 GB of space right now.

### Windows

1. Press the **Windows key**, type `PowerShell` and open **Windows PowerShell**.
2. Copy the line below, paste it into the blue window (**Ctrl+V** or right-click) and press **Enter**:

   ```powershell
   irm https://raw.githubusercontent.com/peterish8/AI-ML-CSE/main/tools/download.ps1 | iex
   ```

3. Leave the window open until it says **Done**. Your videos are in your **Videos** folder, inside **AI-ML-CSE**.

To save them somewhere else, for example your D: drive, use this line instead and change the folder inside the quotes:

```powershell
$env:CSE_VIDEOS_DIR = "D:\AI-ML-CSE"; irm https://raw.githubusercontent.com/peterish8/AI-ML-CSE/main/tools/download.ps1 | iex
```

### Mac

1. Press **Cmd+Space**, type `Terminal` and press **Enter**.
2. Copy the line below, paste it in (**Cmd+V**) and press **Enter**:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/peterish8/AI-ML-CSE/main/tools/download.sh | bash
   ```

3. Leave Terminal open until it says **Done**. Your videos are in your **Movies** folder, inside **AI-ML-CSE**.

To save them somewhere else, put the folder in quotes at the end, like this:

```bash
curl -fsSL https://raw.githubusercontent.com/peterish8/AI-ML-CSE/main/tools/download.sh | bash -s -- "$HOME/Desktop/AI-ML-CSE"
```

### Linux

Open a terminal and run the same line as on a Mac. Your videos go to `~/Videos/AI-ML-CSE`, and you can pick another folder the same way.

### Subtitles need ffmpeg

ffmpeg is a free tool that puts the subtitles inside each video. If you don't have it, the command tells you and still downloads everything, with each subtitle saved as a `.srt` file next to its video (VLC picks those up by itself). To get it:

- **Windows:** run `winget install --id Gyan.FFmpeg -e` in PowerShell, then close PowerShell and open it again.
- **Mac:** run `brew install ffmpeg` in Terminal. If it says `brew` isn't found, install Homebrew first from [brew.sh](https://brew.sh).
- **Linux:** run `sudo apt install ffmpeg` (Ubuntu or Debian) or `sudo dnf install ffmpeg` (Fedora).

Once ffmpeg is in, run the download command again. It moves the subtitles inside the videos you already have, without downloading them again.

### Getting new episodes later

Run the exact same command again whenever you like. It checks what's already in your folder, downloads only the new episodes (plus any that were re-uploaded with a fix) and leaves everything else alone. If you picked your own folder the first time, use the same folder again.

If the download stops halfway, because the internet dropped or you closed the window, just run it again. Half-finished files are thrown away and redone, and finished ones are kept.

### Turning on subtitles

- **VLC (any computer):** while the video plays, open **Subtitle > Sub Track** and choose **English**.
- **VLC on a phone:** tap the speech bubble icon and choose **English**.
- **Windows Media Player:** click the **CC** button at the bottom.
- **QuickTime on a Mac:** open **View > Subtitles** and choose **English**.

### Good to know

- Your folder ends up like this:

  ```
  AI-ML-CSE/
  └── Semester 3/
      ├── AI Applications and GenAI/
      │   ├── ep01-ai-from-zero.mp4
      │   └── ... (13 episodes)
      ├── Data Science/
      │   ├── ep01-what-data-science-really-is.mp4
      │   └── ... (24 episodes)
      ├── Full Stack/
      │   ├── ep01-react-catch-up-from-zero.mp4
      │   └── ... (22 episodes)
      └── Maths for AI ML II/
          ├── ep01-distributions-in-real-data.mp4
          └── ... (15 episodes)
  ```

- To download one subject only, set `CSE_ONLY` first. On Windows: `$env:CSE_ONLY = "Data-Science"; irm https://raw.githubusercontent.com/peterish8/AI-ML-CSE/main/tools/download.ps1 | iex`. On Mac or Linux: `curl -fsSL https://raw.githubusercontent.com/peterish8/AI-ML-CSE/main/tools/download.sh | CSE_ONLY=Data-Science bash`.
- If it says GitHub's **rate limit** is used up, GitHub only allows 60 checks an hour from one internet connection (a busy college Wi-Fi can use that up). Wait a while and run it again.
- The command only downloads from this repo and only writes inside the folder it shows you. You can read exactly what it does in [`tools/download.ps1`](tools/download.ps1) and [`tools/download.sh`](tools/download.sh).
