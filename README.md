# Media Intelligence Subtitle Extractor & Formatting Pipeline

This repository contains an automated, bot-resilient pipeline designed for AI agents to ingest, transcribe, and clean YouTube video subtitles. The cleaned transcripts are output as readable Markdown files, making them perfect for Retrieval-Augmented Generation (RAG) stores, Obsidian second brains, or NotebookLM sources.

---

## 🏗️ How It Works

YouTube heavily restricts programmatic access to subtitles, especially from datacenter/cloud IP ranges, using bot challenges (e.g., *“Sign in to confirm you’re not a bot”*) and blocking standard scraper HTTP requests. 

This pipeline bypasses these limitations using a hybrid approach:
1. **Cookie Harvesting via Playwright**: Launches a headed browser session using the host's active **Microsoft Edge user profile**. Since the user is logged into YouTube in their daily browser, the session is authenticated and operates from the host's residential/office IP.
2. **Token Injection**: Playwright extracts the active session cookies and writes them to a Netscape format `cookies.txt` file.
3. **Subsequent API Ingestion**: Calls `yt-dlp` via Python subprocess, feeding it the active cookie file. The download includes the `--ignore-no-formats-error` flag to ignore the lack of video format streams, since we only need the subtitle files.
4. **Deduplication Parser**: Raw YouTube WebVTT (`.vtt`) files contain heavy word-by-word duplications as sentences are built incrementally. The pipeline parses the VTT, removes XML tags and timestamps, and deduplicates the text to reconstruct clean natural paragraphs.

---

## 🛠️ Prerequisites

Ensure the following dependencies are installed:

```bash
pip install playwright yt-dlp youtube-transcript-api
playwright install chromium
```

*(Note: The script is pre-configured to use Microsoft Edge located at `C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe` on Windows. Adjust paths if running on macOS or Linux.)*

---

## 🚀 Step-by-Step Setup & Execution

### 1. Configure Target Video URLs
Create a file named `video_urls.md` in the root of the repository, placing each YouTube video URL on a new line. For example:
```text
https://www.youtube.com/watch?v=wrSYyOxf7n4
https://www.youtube.com/watch?v=0IKrl7nNIM0
```

### 2. Run the Ingestion Pipeline
Execute the main pipeline script:
```bash
python download_all_subtitles.py
```

The script will:
- Open Edge briefly to extract YouTube session cookies.
- Save cookies to `temp_cookies.txt`.
- Download the subtitles for all URLs.
- Output cleaned, formatted Markdown files to `subtitles/` named after the video titles.
- Clean up any raw temporary VTT files and the temporary cookies file.

---

## 📂 Code Architecture

### `download_all_subtitles.py`
The pipeline is structured as follows:

*   `extract_cookies(cookies_file)`: Launches a persistent context in Playwright using Microsoft Edge's user profile, visits YouTube, extracts cookies, and saves them in Netscape format.
*   `process_video(...)`: Calls `yt-dlp` to fetch the video's subtitle file (`.vtt`) and metadata (`.info.json`). Naming is keyed by the video ID to prevent filename encoding/symbol errors on Windows.
*   `clean_vtt(vtt_path)`: Cleans raw WebVTT content:
    *   Removes VTT headers and metadata.
    *   Strips out timestamps (`-->`) and XML formatting tags (e.g. `<c>`, `</c>`).
    *   Deduplicates incremental sentence construction.
*   `main()`: Coordinates folder setup, URL reading, batch looping, and final cleanup.

---

## ⚠️ Troubleshooting for Agents

- **Profile Lock Error**: If Microsoft Edge is currently open on the host machine, Playwright may complain about the profile database being locked. The script has a fallback to reuse `temp_cookies.txt` if it already exists, or you may ask the host to close Edge temporarily.
- **Bot Warning**: If YouTube still blocks the request, verify that the host is logged into their YouTube account in Microsoft Edge. The cookies extracted must be associated with an active, human session.
- **Empty Subtitles**: If a video outputs `*No subtitles available for this video.*`, it indicates the video does not have any manual or auto-generated subtitles uploaded to YouTube.
