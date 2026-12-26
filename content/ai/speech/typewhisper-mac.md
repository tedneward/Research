title=typewhisper-mac
tags=ai, speech, macos
summary=Local speech-to-text for macOS on-device AI, fully private, optional cloud.
~~~~~~

[Source](https://github.com/TypeWhisper/typewhisper-mac)

Speech-to-text and AI text processing for macOS. Transcribe audio using on-device AI models or cloud APIs (Groq, OpenAI, xAI/Grok), then transform the result with reusable workflows. Your voice data stays on your Mac with local models - or use cloud APIs for faster processing.

## Install

### Homebrew

`brew install --cask typewhisper/tap/typewhisper`

## Features

### Transcription

-   **Local and cloud engines** - Choose from WhisperKit, Parakeet (Ultra, TDT v3 and v2, Fluid Speech Mini, and Nemotron 3.5 ASR Streaming, which shows text while you speak), Apple SpeechAnalyzer, Granite Speech, Qwen3 ASR, Voxtral, Cohere Transcribe, GigaAM (v3 for Russian, v4 for Russian and English, Multilingual v2 for 21 languages), Groq Whisper, OpenAI Whisper, Soniox, Smallest Pulse, xAI/Grok STT, OpenAI Compatible, and additional bundled or community providers
-   **On-device or cloud** - Keep audio on your Mac with a local engine, or explicitly configure a cloud API for faster processing and additional model choices
-   **Streaming preview** - See partial transcription in real-time while speaking (WhisperKit)
-   **Short-clip handling** - Better retention of brief utterances and fewer false no-speech discards
-   **File transcription** - Batch-process multiple audio/video files with drag & drop, or start from Finder
-   **Custom local models** - Import compatible speech models from a Hugging Face repository or a local folder in the settings of local plugins
-   **Subtitle export** - Export transcriptions as SRT or WebVTT with timestamps

### Dictation

-   **System-wide** - Push-to-talk, toggle, or hybrid mode via global hotkey, auto-pastes into any app
-   **Modifier-key hotkeys** - Use a single modifier key (Command, Shift, Option, Control) as your hotkey
-   **Last-transcription actions** - Copy or paste your latest transcription with configurable global hotkeys
-   **Undo and raw restore** - Undo Last Dictation removes the last inserted dictation, and Restore Raw Transcript replaces it with the unprocessed text, without touching the clipboard
-   **Dictation Recovery** - Keeps failed recordings and the last three successful dictations for up to 24 hours so they can be retried
-   **Cancellation** - Cancel with double Escape, single Escape, or immediately, or turn cancellation off
-   **Visual shortcut editor** - Set shortcuts on a Mac keyboard that follows the active input source and shows conflicts and unavailable keys
-   **Indicator styles** - Choose Notch, Overlay, or Minimal in Classic, Glass, or Light, with optional live transcript preview where supported
-   **Sound feedback** - Audio cues for recording start, transcription success, and errors
-   **Microphone selection** - Choose a specific input device with live preview and improved recovery after route changes

### AI Processing

-   **Workflows** - Build reusable transformations for translation, rewriting, extraction, formatting, and app-specific automation. Workflows can run automatically by app, website, or app + website combinations, from a dedicated hotkey, as a global fallback, or manually from the Workflow Palette. Hotkey workflows can either start dictation or process the current selection/clipboard directly.
-   **LLM provider fallbacks** - Order Apple Intelligence (macOS 26+), Groq, OpenAI / ChatGPT, xAI/Grok, Gemini, OpenAI Compatible, and local providers in one global provider/model list. Prompts and workflows inherit that order by default; a workflow with an explicit provider stays on that single provider
-   **Speech providers** - System voices, xAI/Grok TTS, and experimental local Supertonic TTS can provide spoken feedback and readback
-   **Local prompt processing** - The Local LLM (MLX) plugin runs on-device on Apple Silicon. It recommends the Gemma 4 E2B/E4B 4-bit models and offers Qwen3.5 2B, Qwen3.5 0.8B and LFM2.5 2.6B as experimental lighter models
-   **Translation** - Translate transcriptions on-device using Apple Translate

### Personalization

-   **Workflow triggers** - Per-app, per-website, combined app + website, hotkey, global fallback, and manual palette-only triggers for language, task, engine, prompt, and auto-submit behavior. Website matching supports subdomains
-   **Dictionary** - Terms improve cloud recognition accuracy. Corrections fix common transcription mistakes automatically. Auto-learns high-confidence local single-word manual corrections, while broader rewrites and deletions are skipped. Includes importable term packs and vocabulary import from Wispr Flow, Handy, and compatible CSV files
-   **Localized term packs** - Built-in term pack names and descriptions are localized in English and German
-   **Snippets** - Text shortcuts with trigger/replacement. Supports placeholders like `{{DATE}}`, `{{TIME}}`, and `{{CLIPBOARD}}`
-   **History** - Searchable transcription history with inline editing, correction detection, app context tracking, timeline grouping, device grouping, filters, bulk delete, multi-select export, auto-retention, and a standalone window accessible from the tray menu. Transcripts of Recorder recordings are saved to History too

### Premium

-   **Meeting automation** - Connect selected calendars for local reminders, start and stop countdowns, optional automatic Recorder sessions, and structured transcript output for supported meeting providers
-   **Correction learning** - Learn deliberate manual corrections in supported target apps using conservative local matching and dictionary integration
-   **iCloud sync** - Sync History and Inbox between your Macs automatically through TypeWhisper's private iCloud container
-   **Cloud Folder Sync** - Sync Dictionary and Snippets data through a user-selected iCloud Drive, Dropbox, OneDrive, Syncthing, or custom folder
-   **Clear entitlement states** - The Premium hub shows account access and the exact availability of each feature for the current license or signed-in Premium account

### Integration & Extensibility

-   **Plugin system** - Extend TypeWhisper with custom LLM providers, transcription engines, TTS providers, post-processors, memory providers, and action plugins. Bundled and registry integrations include local engines, major cloud providers, MCP Client, Obsidian, Linear, Script Runner, Webhook Notifications, and additional automation tools. See the [plugin catalog](https://github.com/TypeWhisper/typewhisper-mac/blob/main/TypeWhisperPluginSDK/Plugins/README.md)
-   **Local model download controls** - Bundled Qwen3, Granite, Voxtral, and Supertonic plugins support an optional HuggingFace token for higher rate limits and clearer download errors. Supertonic requires explicit OpenRAIL-M model-license acceptance before model assets download.
-   **HTTP API** - Local REST API for integration with external tools and scripts
-   **CLI tool** - Shell-friendly transcription and settings backup via the command line
-   **Discord claim service** - Optional external service for Polar supporter and GitHub Sponsors Discord role claims

### General

-   **Home dashboard** - Usage statistics, activity chart, and onboarding tutorial
-   **Statistics and backups** - Inspect local aggregate usage and export or restore supported settings and user data without uploading them to TypeWhisper
-   **Your data** - Export all app data as a ZIP or delete it in Advanced settings
-   **Auto-update** - Built-in updates via Sparkle with stable, release-candidate, and daily channels
-   **Universal binary** - Runs natively on Apple Silicon and Intel Macs
-   **Widgets** - Desktop widgets for usage stats, last transcription, activity chart, and transcription history
-   **Multilingual UI** - English, German, Japanese, Simplified Chinese, Spanish, and Russian
-   **Launch at Login** - Start automatically with macOS

