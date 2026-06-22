# Whisper Transcriber

A browser-based English speech-to-text and transcript playback tool powered by Whisper.cpp WebAssembly.

It is designed for classroom use. Students can load a local Whisper model, upload an audio recording, transcribe it in the browser, review the result with a synchronized transcript player, and copy an AI polish prompt for spoken-English correction.

Student audio is processed locally in the browser and is not uploaded by this webpage.

## Live Demo

After GitHub Pages is enabled, the tool should be available at:

```text
https://shishiapcs.github.io/whisper-transcriber/
```

## Latest Updates

### 2026-06-22 Update: Transcript Playback Keyboard Shortcuts

This update adds keyboard shortcuts for faster transcript review. After loading an audio file and generating a transcript, you can control playback and move between transcript lines directly from the keyboard.

**Shortcuts**

| Key     | Action                               |
| ------- | ------------------------------------ |
| `Space` | Play / pause the selected audio      |
| `←`     | Jump to the previous transcript line |
| `→`     | Jump to the next transcript line     |

The shortcuts are designed not to interfere with normal page interaction. They are ignored while typing in the transcript search box, editing text, or using buttons, links, and other interactive controls.


### 2026-06-20 Update: AI Polish Prompt and Chatbot Shortcuts

This update refines the Transcript Playback footer for classroom feedback.

Changes:

* Replaced the visible `Download text file` button with `Copy polish prompt`.
* `Copy polish prompt` copies a fixed spoken-English correction prompt together with the cleaned transcript.
* The copied transcript is formatted as one clean paragraph without timestamps or debug logs.
* The prompt asks an AI assistant to fix grammar, word choice, and sentence structure while keeping the original meaning, and to list the main changes in Simplified Chinese.
* Added visible success / no-transcript alerts so users can clearly see whether copying worked.
* Added shortcut links to common AI chatbot websites: Doubao, DeepSeek, Kimi, Yuanbao, Qwen, Wenxin, and Qingyan.
* The chatbot links only open the websites. They do not auto-send or auto-paste any transcript.
* This feature is frontend-only. It does not use an API, does not require a backend, and does not send transcript text automatically.
* The old `downloadTranscript()` function remains in the source code for possible future restoration, but it is no longer shown as a default UI button.

### 2026-06-13 Update: Transcript Playback and Cached Model Restore

This update added the Transcript Playback workflow: an audio player, synchronized timestamped lines, search, click-to-seek, selectable text, and a collapsible debug terminal. It also added model caching in IndexedDB, clearer transcription button states, and a simple vertical page layout.

### 2026-06-08 Update: Independent Project and Pixel UI

The tool was separated into its own project and given a pixel/RPG-style interface. Model loading changed to manual local `.bin` import, mainland China-friendly model links were added, and the page focused on uploaded student audio with preview and clean transcript copying.

### 2025-08-14 Earlier Version

The earlier version introduced local browser transcription with Whisper.cpp WebAssembly, browser model caching, audio upload, and limited mobile support. Audio format support has always depended on the browser decoder.

## Main Features

* **Local browser transcription**
  Whisper.cpp WebAssembly runs with a local `.bin` model in the browser.

* **No server upload**
  Audio stays on the user's device while this webpage transcribes it.

* **Manual model download and import**
  Users download and choose a local Whisper model file. `tiny.en`, `base.en`, and `small.en` are available for English transcription.

* **Cached model restore**
  Imported models can be stored in IndexedDB and restored on later visits.

* **Audio upload and preview**
  Users can choose an audio file and preview it before transcription.

* **Transcript Playback**
  The player shows synchronized timestamped transcript lines with current-line highlighting.

* **Click-to-seek, search, and selectable text**
  Users can jump to a transcript line, search the transcript, or select text for review.

* **Debug terminal and transcription status**
  Raw Whisper output is available in a collapsible terminal, and the transcription button shows its current state.

* **Copy polish prompt**
  Copies a ready-to-paste AI speaking-coach prompt together with the cleaned transcript. Users can paste it into ChatGPT, DeepSeek, Kimi, Doubao, or another AI assistant.

* **AI chatbot shortcuts**
  Provides quick links to Doubao, DeepSeek, Kimi, Yuanbao, Qwen, Wenxin, and Qingyan.

* **Copy transcript support in source**
  The original clean transcript copy function remains in the source code, but the visible UI now focuses on the AI polish workflow.

## Privacy Note

This webpage does not upload audio for transcription. Whisper transcription runs locally in the browser.

The `Copy polish prompt` button only copies text to the clipboard. It does not call ChatGPT, DeepSeek, Kimi, Doubao, or any other API.

If a user manually pastes the copied prompt into a third-party AI service, that third-party service's own privacy policy applies.

Model files are loaded from the local device. When caching is available, the imported model is stored in browser IndexedDB for the same site origin. Clearing browser site data removes the cached model.

## How to Use

### Step 1: Download a Whisper model

For most students, start with:

```text
tiny.en
```

It is the smallest and fastest English model. Downloading a model is usually a one-time step.

### Step 2: Import the model

In **Model Setup**, choose the downloaded `.bin` file, for example:

```text
ggml-tiny.en.bin
```

After a successful import, the browser can cache the model for later visits.

### Step 3: Choose an audio file

In **Audio Input**, select a student recording. The audio preview will appear in **Transcript Playback**.

### Step 4: Start transcription

Click `Start transcribing`. It changes to `Transcribing... please wait` while processing, then to `All done` when transcription finishes.

### Step 5: Review with Transcript Playback

Use the player to listen, follow the highlighted line, click a line to seek, search for words or phrases, and select text for review.

### Step 6: Copy the polish prompt

Click `Copy polish prompt`.

The app copies a ready-to-paste prompt and the cleaned transcript as one paragraph.

The copied content can be pasted into an AI assistant for basic spoken-English correction.

### Step 7: Paste into an AI assistant

Use one of the shortcut links, or open your preferred AI assistant manually.

Paste the copied prompt into the AI assistant and send it.

The app does not send the transcript automatically.

## Browser and Audio Format Notes

Use the latest version of Chrome or Microsoft Edge when possible. Safari and iOS may work, but audio support depends on the browser's built-in decoder.

Recommended formats:

* MP3
* WAV
* M4A/AAC

If an audio file plays on macOS but fails in the browser, convert it to MP3 or WAV and try again. For example:

```bash
ffmpeg -i input.m4a -ac 1 -ar 16000 output.wav
```

## Local Testing

From the project folder, run:

```bash
python3 -m http.server 8013
```

Then open:

```text
http://localhost:8013/
```

Do not double-click `index.html` directly; use a local server.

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

## Development Notes

`main.js`, `libmain.js`, and `coi-serviceworker.js` are runtime/generated files and should not be edited unless necessary.

The main editable files are usually:

* `index.html`
* `helpers.js`
* `README.md`
