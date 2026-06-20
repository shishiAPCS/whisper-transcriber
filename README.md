# Whisper Transcriber

A browser-based English speech-to-text and transcript playback tool powered by Whisper.cpp WebAssembly.

This project is designed for classroom use. Students can open the webpage, load a Whisper model locally, upload an audio recording, transcribe it directly in the browser, and review the result with a synchronized transcript player.

No student audio is uploaded to a server.

## Live Demo

After GitHub Pages is enabled, the tool should be available at:

```text
https://shishiapcs.github.io/whisper-transcriber/
```

## Main Features

* **Runs locally in the browser**
  Audio files are processed on the user's own device.

* **No server upload**
  Student recordings stay in the browser.

* **Whisper.cpp WebAssembly backend**
  The page uses a local `.bin` Whisper model file and runs transcription through WASM.

* **Manual model download and import**
  Students download a model file first, then import it from their local device.

* **Cached manual model restore**
  After a model is imported once, the browser saves it in IndexedDB. On later visits or page refreshes, the cached model can be restored automatically without choosing the `.bin` file again.

* **Mainland China-friendly model links**
  Model download links use a source that is more accessible from mainland China.

* **Multiple English models**

  * `tiny.en` — fastest, smallest, recommended for students
  * `base.en` — better accuracy, slower
  * `small.en` — larger and slower, for stronger devices

* **Audio file upload**
  Supports common audio formats depending on the browser's built-in decoder, including MP3, WAV, M4A/AAC, OGG, and WebM.

* **Audio preview**
  After selecting an audio file, users can preview it before transcription.

* **Transcript Playback**
  The transcript playback panel shows timestamped transcript lines beside the audio player.

* **Synchronized transcript highlighting**
  While the audio plays, the current transcript line is highlighted automatically.

* **Click-to-seek transcript lines**
  Users can click a transcript line to jump to that moment in the audio.

* **Transcript search**
  Users can search inside the transcript and still click matching lines to jump to the audio.

* **Selectable transcript text**
  Users can select and copy words or sentences directly from the synced transcript.

* **Debug terminal / raw output**
  The raw Whisper output is still available in a collapsible debug terminal.

* **Transcription status button**
  The main transcription button changes state during processing:

  * `Start transcribing` — ready
  * `Transcribing... please wait` — processing
  * `All done` — finished
  * `Transcription failed` — error

* **Copy polish prompt**
  Users can copy a ready-to-paste AI speaking-coach prompt together with the cleaned transcript. The copied text can be pasted into ChatGPT, DeepSeek, Kimi, or another AI assistant for basic spoken-English correction. This feature is local-only and does not send any text automatically.

* **Copy transcript**
  Users can copy the transcript as one clean paragraph without timestamps.

## Recommended Workflow

### Step 1: Download a Whisper model

For most students, use:

```text
tiny.en
```

It is the fastest and smallest model.

Students only need to download the model file once.

### Step 2: Import the model

Click the model file chooser in the **Model Setup** section and select the downloaded `.bin` file.

Example:

```text
ggml-tiny.en.bin
```

After the first successful import, the model is saved in the browser cache. On future page refreshes, the app should restore the cached model automatically.

If you choose a different `.bin` model later, the new model replaces the old cached model.

### Step 3: Choose an audio file

Upload a student recording in the **Audio Input** section.

The audio player will appear in the **Transcript Playback** section.

### Step 4: Start transcription

Click:

```text
Start transcribing
```

The button will change to:

```text
Transcribing... please wait
```

When transcription is finished, it will change to:

```text
All done
```

### Step 5: Review with Transcript Playback

Use the **Transcript Playback** section to:

* play or pause the audio
* follow the highlighted transcript line
* click a line to jump to that moment
* search transcript text
* select and copy words or sentences

### Step 6: Copy the transcript or AI polish prompt

Use:

```text
Copy text
```

to copy the transcript as one clean paragraph.

Use:

```text
Copy polish prompt
```

to copy a ready-to-paste AI correction prompt together with the cleaned transcript.

The app does not send the transcript to any AI service automatically. After copying, paste it into the AI assistant of your choice.

## Browser Recommendation

Use the latest version of:

* Chrome
* Microsoft Edge

Safari/iOS may work for some files, but audio format support depends on the browser's built-in audio decoder.

## Audio Format Notes

Browser support varies.

Recommended formats:

* MP3
* WAV
* M4A/AAC

If an audio file can play on macOS but fails in the browser, convert it to MP3 or WAV and try again.

Example with FFmpeg:

```bash
ffmpeg -i input.m4a -ac 1 -ar 16000 output.wav
```

## Local Testing

From the project folder:

```bash
python3 -m http.server 8013
```

Then open:

```text
http://localhost:8013/
```

Do not double-click `index.html` directly. Use a local server.

## Required Files

The project should include:

```text
index.html
helpers.js
main.js
libmain.js
coi-serviceworker.js
README.md
```

Do not commit student audio files or model `.bin` files to the repository.

## Privacy Note

This tool runs transcription locally in the browser. Audio files are not uploaded to a server by this webpage.

Model files are manually downloaded by the user and loaded from the local device. When model caching is available, the imported model is stored in the browser's IndexedDB storage for the same site origin.

Browser storage is origin-specific. For example, these are separate storage areas:

```text
http://localhost:8013/
https://shishiapcs.github.io/whisper-transcriber/
```

If browser site data is cleared, the cached model will also be removed.

The **Copy polish prompt** feature only copies text to the clipboard. It does not call ChatGPT, DeepSeek, Kimi, or any other API. If users paste the copied prompt into a third-party AI service, that service’s own privacy policy applies.

## Version Changes

### 2026-06-20 Update: AI Polish Prompt Copy

This update replaces the visible **Download text file** button with a new **Copy polish prompt** button.

The new button copies a fixed spoken-English correction prompt together with the cleaned transcript. The transcript is copied as one clean paragraph without timestamps or debug logs.

The copied prompt asks an AI assistant to correct grammar, word choice, and sentence structure while keeping the speaker's original meaning. It also asks the AI to list the main changes in Simplified Chinese.

This is a frontend-only feature. It does not use an API, does not require a backend, and does not send any transcript text automatically. Users can paste the copied prompt into ChatGPT, DeepSeek, Kimi, or another AI assistant manually.

The old transcript download function remains in the source code for possible future restoration, but the visible UI now prioritizes the AI polish prompt workflow.

### 2026-06-13 Update: Transcript Playback and Cached Model Restore

This update turns the tool from a simple transcriber with a raw output terminal into a more practical classroom transcript player.

#### 1. New Transcript Playback section

The lower part of the page was redesigned around a new **Transcript Playback** workflow.

The section now includes:

* selected audio player
* transcript search box
* synchronized transcript list
* collapsible debug terminal
* transcript copy controls

This keeps audio playback and transcript reading in one place, so users do not need to jump between the top and bottom of the page.

#### 2. Synchronized transcript highlighting

Timestamped Whisper output lines are now parsed into structured transcript segments:

```js
{
  start: number,
  end: number,
  text: string
}
```

During audio playback, the current transcript segment is highlighted automatically.

#### 3. Click-to-seek transcript lines

Each transcript line is clickable.

Clicking a line jumps the audio player to that segment's start time and starts playback.

#### 4. Transcript search

A search box was added above the synced transcript.

Users can search for words or phrases inside the transcript. Matching lines remain clickable, so users can search and immediately jump to the relevant audio moment.

#### 5. Selectable transcript text

Transcript lines were built to keep text selectable.

Users can highlight and copy individual words, phrases, or sentences from the synced transcript, which is useful for vocabulary checking and teacher feedback.

#### 6. Raw terminal changed to debug output

The raw Whisper terminal is still kept, but it is now treated as **Debug terminal / raw output**.

It is collapsed by default, so students see the cleaner transcript player first. Teachers can still expand the debug terminal when checking logs.

#### 7. Layout changed to a vertical workflow

The page now uses a clearer top-to-bottom workflow:

```text
1. Model Setup
2. Audio Input
3. Transcribe
4. Transcript Playback
```

The old side-by-side layout was removed because the audio player moved into Transcript Playback, leaving the Audio Input section too empty.

#### 8. Caption layout fixed

The synced transcript uses a two-column layout for timestamp and transcript text.

This prevents the timestamp from overlapping the first words of the transcript line.

#### 9. Manual model caching added

After a user imports a `.bin` model file, the app saves it in IndexedDB.

On refresh, the app can restore the cached model automatically after the WebAssembly file system is ready.

This means users usually do not need to choose the model file again every time they refresh the page.

If a new model file is imported, it overwrites the previous cached model.

#### 10. Transcription status button added

The main transcription button now shows the current transcription status:

```text
Start transcribing          ready
Transcribing... please wait processing
All done                    finished
Transcription failed        error
```

The finished state is triggered by the final Whisper timing log instead of the early return value from the WASM call. This prevents the button from showing `All done` too early.

#### 11. Copy behavior improved

The current visible UI supports:

* `Copy text`
* `Copy polish prompt`
* `Clear terminal`

`Clear terminal` only clears the raw debug terminal. It does not remove the synced transcript.

If the raw terminal is cleared, both copy actions can still fall back to the synced transcript segments. The old `downloadTranscript()` function remains in source code for possible future restoration, but it has no visible button.

#### 12. Conservative file changes

The upgrade keeps the project simple and GitHub Pages-friendly:

* no React
* no Vue
* no build tools
* no server
* no upload backend
* plain HTML, CSS, and JavaScript

`main.js`, `libmain.js`, and `coi-serviceworker.js` remain generated/runtime files and should not be edited unless necessary.

### 2026-06-08 Update: Independent Project and Pixel UI

This update organized the original Whisper speech-to-text tool into a standalone project called **Whisper Transcriber**.

Main goals:

1. Make model download more reliable for users in mainland China.
2. Make the UI clearer for students.
3. Prevent old and new transcript results from mixing together.

Major changes:

* The tool was separated into its own GitHub project.
* The interface was redesigned with a pixel/RPG style.
* The page was organized into clear steps:

  ```text
  Model Setup
  Audio Input
  Transcribe
  Transcript Terminal
  ```

* Model loading changed from online Hugging Face fetching to manual download + local `.bin` import.
* Mainland China-friendly model links were added.
* Three English model choices were provided:

  * `tiny.en`
  * `base.en`
  * `small.en`

* The microphone recording entry was removed.
* The tool focused on uploading student audio files.
* Audio preview was added.
* `Copy text` was added.
* Copied transcript output was cleaned to remove timestamps.
* Starting a new transcription cleared old terminal output to prevent mixed results.
* `Clear terminal` was added.
* Audio decoding failure messages were made clearer.

### 2025-08-14 Earlier Version

The earlier version supported local browser transcription with Whisper.cpp WebAssembly.

Features included:

* local browser processing
* iPhone/iPad support in some cases
* multiple English models
* file upload
* microphone recording with a short time limit
* a transcript download control in the earlier version
* browser IndexedDB caching for online model fetching

Known limitation at that time:

* audio format support depended heavily on browser decoding support, especially on iOS/Safari.
