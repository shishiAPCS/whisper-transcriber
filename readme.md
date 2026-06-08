# Whisper Transcriber

A browser-based English speech-to-text tool powered by Whisper.cpp WebAssembly.

This project is designed for classroom use. Students can open the webpage, load a Whisper model file locally, upload an audio recording, and transcribe the audio directly in the browser.

No student audio is uploaded to a server.

## Live Demo

After GitHub Pages is enabled, the tool should be available at:

```text
https://shishiapcs.github.io/whisper-transcriber/
```

## Main Features

* **Runs locally in the browser**
  Audio files are processed on the user’s own device.

* **No server upload**
  Student recordings stay in the browser.

* **Whisper.cpp WebAssembly backend**
  The page uses a local `.bin` Whisper model file and runs transcription through WASM.

* **Manual model download and import**
  Students download a model file first, then import it from their local device.

* **Mainland China-friendly model links**
  Model download links use a fast source accessible from mainland China.

* **Multiple English models**

  * `tiny.en` — fastest, smallest, recommended for students
  * `base.en` — better accuracy, slower
  * `small.en` — larger and slower, for stronger devices

* **Audio file upload**
  Supports common audio formats depending on the browser’s built-in decoder, including MP3, WAV, M4A/AAC, OGG, and WebM.

* **Audio preview**
  After selecting an audio file, users can preview it before transcription.

* **Transcript export**
  Users can download the transcript as a `.txt` file.

* **Copy transcript**
  Users can copy the transcript as one clean paragraph without timestamps.

## Recommended Workflow

### Step 1: Download a Whisper model

For most students, use:

```text
tiny.en
```

It is the fastest and smallest model.

Students only need to download the model once.

### Step 2: Import the model

Click the model file chooser in the **Model Setup** section and select the downloaded `.bin` file.

Example:

```text
ggml-tiny.en.bin
```

### Step 3: Choose an audio file

Upload a student recording in the **Audio Input** section.

The audio will be previewed locally in the browser.

### Step 4: Start transcription

Click:

```text
Start transcribing
```

Wait until the terminal output stops updating.

### Step 5: Export or copy the transcript

Use:

```text
Download text file
```

or

```text
Copy text
```

## Browser Recommendation

Use the latest version of:

* Chrome
* Microsoft Edge

Safari/iOS may work for some files, but audio format support depends on the browser’s built-in audio decoder.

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
coi-serviceworker.js
README.md
```

Do not commit student audio files or model `.bin` files to the repository.

## Privacy Note

This tool runs transcription locally in the browser. Audio files are not uploaded to a server by this webpage.

Model files are manually downloaded by the user and loaded from the local device.
