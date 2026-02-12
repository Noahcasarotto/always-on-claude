# Always-On Claude Voice Assistant -- iOS App Design Document

**Version:** 0.1 (Draft)
**Date:** 2026-02-11
**Author:** Noah Casarotto-Dinning
**Status:** Pre-development

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Technical Stack](#technical-stack)
4. [iOS Background Audio Strategy](#ios-background-audio-strategy)
5. [Context Management](#context-management)
6. [Wake Word Detection](#wake-word-detection)
7. [Action System](#action-system)
8. [Audio Routing](#audio-routing)
9. [Cost Estimates](#cost-estimates)
10. [Data Model](#data-model)
11. [MVP Scope (v0.1)](#mvp-scope-v01)
12. [Future Features](#future-features)

---

## Project Overview

### What It Is

An iOS app that runs a persistent, always-listening audio session on an iPhone. It continuously transcribes ambient audio, builds a running context of the user's day, and responds to voice commands triggered by a wake word ("Hey Claude"). Responses come back through text-to-speech over the phone speaker or AirPods.

Think of it as a personal AI assistant that is always present, always listening, and always aware of what has been discussed throughout the day. It is not a chat app you open and close. It is a background process that turns the iPhone into a persistent Claude terminal.

### Core Concept

The phone mic (or AirPods mic) captures audio continuously. That audio streams to a real-time transcription service. The transcript accumulates locally on-device as a running log of the day. When the user says "Hey Claude," the app activates, takes the user's query, packages it with relevant context from the day's transcript, sends it to the Claude API, and plays back the response via TTS.

The key differentiator from existing voice assistants: **full-day context**. Claude does not start from scratch on each interaction. It knows what you discussed in a meeting two hours ago, what you said to your coworker about the project, what reminder you set this morning. The transcript is the memory.

### Why It Exists

Siri has no real intelligence. ChatGPT voice mode requires you to open the app and hold a conversation. Neither passively listens and builds context throughout the day. This app fills the gap: a truly ambient, context-aware AI assistant that lives on your phone and knows what is happening around you.

Personal use case: hands-free, always-available Claude access for a developer who wants to think out loud, dictate notes, trigger code execution on their Mac, and have an AI that understands the full arc of their day without needing to re-explain anything.

---

## Architecture

### System Diagram

```mermaid
graph TB
    subgraph iOS_App["iOS App Layer"]
        direction TB
        AVSession["AVAudioSession<br/>(.playAndRecord, .allowBluetooth)"]
        AudioEngine["AVAudioEngine<br/>Tap on Input Node"]
        AudioBuffer["Audio Buffer<br/>Ring Buffer (PCM 16kHz)"]
        AudioRouter["Audio Route Manager<br/>Speaker / AirPods Detection"]
    end

    subgraph Transcription["Transcription Pipeline"]
        direction TB
        ChunkSplitter["Audio Chunk Splitter<br/>(100ms frames)"]
        WSClient["WebSocket Client<br/>(Deepgram Streaming)"]
        TranscriptAccumulator["Transcript Accumulator<br/>Appends partial + final results"]
    end

    subgraph WakeWord["Wake Word Detection"]
        direction TB
        KeywordSpotter["Keyword Spotter<br/>(On-device, Apple Speech<br/>or custom model)"]
        ActivationManager["Activation State Manager<br/>IDLE → LISTENING → PROCESSING → SPEAKING"]
    end

    subgraph ClaudeIntegration["Claude API Integration"]
        direction TB
        ContextBuilder["Context Builder<br/>Selects relevant transcript segments"]
        ContextCompressor["Context Compressor<br/>Summarizes old segments"]
        ClaudeClient["Claude API Client<br/>(Streaming response)"]
        ConversationStore["Conversation History<br/>Query/Response pairs"]
    end

    subgraph TTS["TTS Response Pipeline"]
        direction TB
        TTSClient["TTS API Client<br/>(ElevenLabs / OpenAI)"]
        AudioPlayer["AVAudioPlayer<br/>Plays TTS audio"]
    end

    subgraph Actions["Action Execution Layer"]
        direction TB
        ActionParser["Action Parser<br/>(Tool use from Claude response)"]
        ActionRegistry["Action Registry<br/>Email, Reminder, Note, SSH"]
        MacBridge["Mac Bridge<br/>(SSH / Local API)"]
    end

    subgraph Storage["Local Storage"]
        direction TB
        TranscriptDB["Transcript Store<br/>(SQLite / Files)"]
        PrefsStore["User Preferences"]
        ActionLog["Action Log"]
    end

    %% Data Flow
    AVSession --> AudioEngine
    AudioEngine --> AudioBuffer
    AudioBuffer --> ChunkSplitter
    ChunkSplitter --> WSClient
    WSClient --> TranscriptAccumulator
    TranscriptAccumulator --> TranscriptDB
    TranscriptAccumulator --> KeywordSpotter
    KeywordSpotter --> ActivationManager

    ActivationManager -->|"Wake word detected"| ContextBuilder
    ContextBuilder --> ContextCompressor
    ContextBuilder --> ClaudeClient
    ContextCompressor --> ClaudeClient
    ClaudeClient --> ConversationStore
    ConversationStore --> Storage

    ClaudeClient -->|"Text response"| TTSClient
    ClaudeClient -->|"Tool use"| ActionParser
    TTSClient --> AudioPlayer
    AudioPlayer --> AVSession

    ActionParser --> ActionRegistry
    ActionRegistry --> MacBridge

    AudioRouter --> AVSession
```

### Data Flow (Detailed)

```mermaid
sequenceDiagram
    participant Mic as iPhone Mic / AirPods
    participant Engine as AVAudioEngine
    participant DG as Deepgram (WebSocket)
    participant WW as Wake Word Detector
    participant CB as Context Builder
    participant Claude as Claude API
    participant TTS as ElevenLabs TTS
    participant Speaker as Speaker / AirPods

    Note over Mic,Speaker: Continuous Background Loop
    loop Every 100ms
        Mic->>Engine: Raw PCM audio
        Engine->>DG: Audio chunk via WebSocket
        DG-->>WW: Transcribed text (streaming)
        WW->>WW: Check for "Hey Claude"
    end

    Note over Mic,Speaker: Wake Word Triggered
    WW->>WW: "Hey Claude" detected
    WW->>Engine: Begin capturing query audio
    Mic->>Engine: User speaks query
    Engine->>DG: Query audio
    DG-->>CB: Final transcript of query

    Note over CB,Claude: Context Assembly
    CB->>CB: Pull last N minutes of transcript
    CB->>CB: Pull today's summary
    CB->>CB: Pull recent Claude conversations
    CB->>Claude: System prompt + context + query

    Claude-->>TTS: Response text (streamed)
    TTS-->>Speaker: Audio response (streamed)

    Note over Mic,Speaker: Resume passive listening
```

### State Machine

```mermaid
stateDiagram-v2
    [*] --> IDLE: App launched

    IDLE --> PASSIVE_LISTENING: Audio session started
    PASSIVE_LISTENING --> WAKE_DETECTED: "Hey Claude" heard
    WAKE_DETECTED --> ACTIVE_LISTENING: Chime played, ready for query
    ACTIVE_LISTENING --> PROCESSING: Silence detected (end of query)
    ACTIVE_LISTENING --> PASSIVE_LISTENING: Timeout (no query spoken)
    PROCESSING --> SPEAKING: Claude response received, TTS playing
    PROCESSING --> ACTION_EXECUTING: Claude returned tool use
    ACTION_EXECUTING --> SPEAKING: Action complete, confirmation via TTS
    SPEAKING --> ACTIVE_LISTENING: User says follow-up
    SPEAKING --> PASSIVE_LISTENING: Silence after response
    PASSIVE_LISTENING --> IDLE: User stops session

    IDLE --> [*]: App terminated
```

---

## Technical Stack

| Layer | Technology | Notes |
|-------|-----------|-------|
| **Language** | Swift 5.9+ | Strict concurrency, async/await throughout |
| **UI Framework** | SwiftUI | Minimal UI -- this is mostly a background app |
| **Audio Capture** | AVFoundation, AVAudioEngine | Tap on input node for raw PCM |
| **Audio Session** | AVAudioSession | `.playAndRecord` category, `.allowBluetooth` option |
| **Background Modes** | `audio` UIBackgroundMode | Declared in Info.plist |
| **Transcription** | Deepgram Streaming API | WebSocket, Nova-2 model, real-time |
| **Wake Word** | Apple Speech / Porcupine (Picovoice) | On-device, low latency |
| **LLM** | Anthropic Claude API (claude-sonnet-4-20250514) | Streaming, tool use enabled |
| **TTS** | ElevenLabs Streaming API or OpenAI TTS | WebSocket for low-latency streaming |
| **Local Storage** | SQLite via GRDB.swift | Lightweight, no CoreData overhead |
| **Networking** | URLSession WebSocket / Starscream | Native WebSocket for Deepgram |
| **Mac Bridge** | SSH (libssh2) or local HTTP API | For triggering Claude Code on Mac |
| **Package Manager** | Swift Package Manager | No CocoaPods |

### Key Dependencies

```
// Package.swift or Xcode SPM
- GRDB.swift (SQLite ORM)
- Starscream (WebSocket, if URLSession WebSocket is insufficient)
- KeychainAccess (secure credential storage)
```

---

## iOS Background Audio Strategy

This is the most critical technical challenge. iOS aggressively kills background apps. The strategy here mirrors what ChatGPT's voice mode and VoIP apps do: maintain an active audio session so iOS treats the app like a phone call.

### Background Mode Declaration

In `Info.plist`:

```xml
<key>UIBackgroundModes</key>
<array>
    <string>audio</string>
</array>
```

This tells iOS the app plays or records audio in the background and should not be suspended.

### AVAudioSession Configuration

```swift
import AVFoundation

func configureAudioSession() throws {
    let session = AVAudioSession.sharedInstance()

    try session.setCategory(
        .playAndRecord,
        mode: .voiceChat,
        options: [
            .allowBluetooth,
            .allowBluetoothA2DP,
            .defaultToSpeaker,
            .mixWithOthers
        ]
    )

    try session.setPreferredSampleRate(16_000) // Deepgram expects 16kHz
    try session.setPreferredIOBufferDuration(0.01) // 10ms buffer for low latency
    try session.setActive(true, options: .notifyOthersOnDeactivation)
}
```

### Why iOS Will Not Kill the App

iOS uses a simple heuristic: if an app has an active `AVAudioSession` that is recording or playing audio, it is treated as an ongoing audio activity (equivalent to a music player or phone call). The system will not suspend or terminate it.

The requirements:

1. **The audio session must be active.** Call `setActive(true)` and never deactivate it while you want background execution.
2. **Audio must actually be flowing.** iOS can detect if you activate a session but never install a tap or play audio. You need an `AVAudioEngine` with an active input tap. The tap does not need to do anything expensive with the audio; it just needs to exist.
3. **The `audio` background mode must be declared.** Without this, iOS will suspend the app regardless of audio session state.

This is exactly how ChatGPT voice mode persists: it keeps an active `.playAndRecord` session running. The user sees the green microphone indicator in the status bar and Dynamic Island. This is expected and acceptable for this use case.

### Maintaining the Audio Session

```swift
class AudioSessionManager: ObservableObject {
    private let engine = AVAudioEngine()
    private var isRunning = false

    func start() throws {
        let inputNode = engine.inputNode
        let format = inputNode.outputFormat(forBus: 0)

        // Install tap -- this is what keeps iOS from killing us
        inputNode.installTap(
            onBus: 0,
            bufferSize: 1600, // 100ms at 16kHz
            format: format
        ) { [weak self] buffer, time in
            self?.processAudioBuffer(buffer, at: time)
        }

        engine.prepare()
        try engine.start()
        isRunning = true
    }

    private func processAudioBuffer(_ buffer: AVAudioPCMBuffer, at time: AVAudioTime) {
        // Convert to PCM16 and send to Deepgram WebSocket
        // Also feed to wake word detector
    }
}
```

### Battery Optimization

Always-on audio is expensive. Strategies to mitigate:

1. **Low sample rate.** 16kHz is sufficient for speech. Do not use 44.1kHz or 48kHz.
2. **Small buffer sizes with efficient processing.** 100ms chunks. Do not accumulate large buffers.
3. **Conditional transcription.** Use a lightweight Voice Activity Detection (VAD) model on-device. Only send audio to Deepgram when someone is actually speaking. Silence costs nothing if you do not transmit it.
4. **Active hours.** Let the user configure hours (e.g., 8am-10pm). Outside those hours, deactivate the session.
5. **Mute mode.** A quick toggle in the UI or via AirPods gesture to pause transcription without killing the audio session (keep the session alive with a silent tap to maintain background execution, but stop sending data to Deepgram).

Expected battery impact: approximately 10-15% additional drain over a full day. Comparable to having Spotify playing in the background, since the audio session infrastructure is the same.

### Interruption Handling

```swift
NotificationCenter.default.addObserver(
    forName: AVAudioSession.interruptionNotification,
    object: nil,
    queue: .main
) { notification in
    guard let info = notification.userInfo,
          let typeValue = info[AVAudioSessionInterruptionTypeKey] as? UInt,
          let type = AVAudioSession.InterruptionType(rawValue: typeValue)
    else { return }

    switch type {
    case .began:
        // Phone call started, pause transcription
        // Audio session is deactivated by iOS
        break
    case .ended:
        // Phone call ended, reactivate
        guard let optionsValue = info[AVAudioSessionInterruptionOptionKey] as? UInt else { return }
        let options = AVAudioSession.InterruptionOptions(rawValue: optionsValue)
        if options.contains(.shouldResume) {
            try? self.configureAudioSession()
            try? self.audioEngine.start()
        }
    @unknown default:
        break
    }
}
```

---

## Context Management

Context is the core value proposition. Every other voice assistant starts from zero on each interaction. This one carries the full day.

### Transcript Architecture

The day's audio is continuously transcribed and stored locally in segments:

```
[09:14:32] "yeah so the main issue with the deployment pipeline is that..."
[09:14:38] "the Docker build step takes 14 minutes and we can't"
[09:14:41] "parallelize it because of the shared volume mount"
[09:15:02] "what if we split the monolith into two containers"
...
```

Each segment is a row in SQLite with a timestamp, the transcribed text, and metadata (confidence score, whether it was a Claude interaction, etc.).

### What Gets Sent to Claude on Each Interaction

When the user says "Hey Claude, what was that Docker issue we discussed this morning?", the context builder assembles the following payload:

```
1. System prompt (app identity, available tools, behavior instructions)
2. Today's transcript summary (compressed by Claude in a previous pass)
3. Last 15 minutes of raw transcript (full detail, recent context)
4. Last 3 Claude conversation turns (continuity)
5. The current user query
```

### Context Compression Strategy

Claude's context window (200K tokens for claude-sonnet-4-20250514) is large but not infinite. A full day of transcription at ~150 words/minute of active speech produces roughly 70K-80K words (~90K-100K tokens) over 8 hours of continuous speech. In practice, most people speak 2-4 hours in a day, so 30K-50K tokens of raw transcript.

The compression pipeline:

```mermaid
graph LR
    Raw["Raw Transcript<br/>(last 15 min)"] --> Current["Current Context<br/>(sent verbatim)"]
    Older["Older Transcript<br/>(15 min - 2 hrs ago)"] --> Summarize1["Summarize via Claude<br/>(every 30 min)"]
    Summarize1 --> MidContext["Mid-Range Summary<br/>(~500 tokens per 30 min block)"]
    Ancient["Old Transcript<br/>(2+ hrs ago)"] --> Summarize2["Summarize Summaries<br/>(every 2 hrs)"]
    Summarize2 --> DaySummary["Day Summary<br/>(~200 tokens per 2 hr block)"]

    Current --> ContextWindow["Final Context Window<br/>System + DaySummary + MidContext + Current + ConvoHistory + Query"]
    MidContext --> ContextWindow
    DaySummary --> ContextWindow
```

**Summarization runs locally.** Every 30 minutes, a background task sends the last 30 minutes of transcript to Claude with a prompt: "Summarize the key topics, decisions, names, and facts from this transcript in under 500 tokens." The summary replaces the raw transcript in the context assembly.

This keeps the total context payload under 10K-15K tokens for most interactions, well within limits and cost-effective.

### Privacy Model

All transcript data is stored on-device only. Nothing is uploaded to any server except:

1. Audio chunks sent to Deepgram for transcription (Deepgram does not store audio by default on their streaming API).
2. Context sent to Claude API for each interaction (Anthropic's API does not train on API inputs by default).
3. Text sent to ElevenLabs/OpenAI for TTS.

The user has full control:

- **Delete transcript** at any time (button in settings).
- **Pause transcription** without stopping the audio session.
- **Exclude time ranges** (e.g., "don't record during this meeting").
- **View the full transcript** in a simple scrollable UI.
- **Export transcript** as plain text for personal records.

No data leaves the device in a form that persists on third-party servers beyond the immediate API call. This should be clearly communicated in the app's UI.

---

## Wake Word Detection

### Approach: Dual-Layer Detection

**Layer 1: Lightweight keyword spotter (always running)**

Use Picovoice Porcupine or a custom CoreML keyword spotting model. This runs on every audio frame and detects "Hey Claude" with very low latency (<200ms) and low CPU usage. Porcupine supports custom wake words and runs entirely on-device.

Alternatively, use a simple energy + phonetic heuristic: detect when someone says something that sounds like "hey claude" by looking for the phonetic pattern in the Deepgram transcript stream. Since Deepgram is already running continuously, the transcript output can be scanned for the wake phrase.

**Layer 2: Confirmation via transcript (reduces false positives)**

When Layer 1 triggers, check the last 2 seconds of Deepgram transcript for a match to "hey claude" or close variants. If both layers agree, activate. This eliminates false triggers from ambient noise or similar-sounding phrases.

### Activation/Deactivation Flow

```swift
enum AssistantState {
    case idle              // App not running audio
    case passiveListening  // Transcribing, waiting for wake word
    case wakeDetected      // Wake word heard, playing activation chime
    case activeListening   // Capturing user query
    case processing        // Sending to Claude, waiting for response
    case speaking          // Playing TTS response
    case actionExecuting   // Running a triggered action
}
```

**Activation:**
1. Wake word detected.
2. Play a short chime (50ms, distinct tone) to confirm activation.
3. Transition to `activeListening`.
4. Capture audio until 1.5 seconds of silence detected (end of utterance).
5. Send the captured query segment to Claude with context.

**Deactivation:**
1. After Claude's TTS response finishes playing, wait 3 seconds.
2. If user speaks again within 3 seconds, treat as follow-up (stay in `activeListening`).
3. If silence, transition back to `passiveListening`.

**Explicit deactivation:** User says "Thanks, Claude" or "That's all" to immediately return to passive mode.

### Distinguishing User-to-Claude vs. Ambient Conversation

This is a hard problem. The wake word solves the primary case: you only respond when explicitly addressed. For the passive transcript, everything is captured regardless of who is speaking or whether it is directed at Claude. This is by design -- the transcript builds context from all ambient audio.

For active interactions, the wake word is the gate. No wake word, no Claude response, no matter what is said.

---

## Action System

Claude is not just a voice Q&A bot. It can execute actions through tool use. The app defines a set of tools that Claude can call in its response.

### Available Actions (v0.1)

| Action | Description | Implementation |
|--------|------------|----------------|
| `take_note` | Save a note with title and body | Write to local SQLite |
| `set_reminder` | Schedule a local notification | UNUserNotificationCenter |
| `send_imessage` | Send a text via iMessage | URL scheme: `sms:` or Shortcuts |
| `search_transcript` | Search today's transcript for a keyword | Local SQLite FTS query |
| `run_on_mac` | Execute a command on the user's Mac | SSH or local HTTP bridge |
| `read_clipboard` | Read current clipboard contents | UIPasteboard |
| `open_url` | Open a URL in Safari | UIApplication.open |

### Claude Tool Definitions

```json
{
  "tools": [
    {
      "name": "take_note",
      "description": "Save a note for the user. Use when they say 'note that' or 'remember this'.",
      "input_schema": {
        "type": "object",
        "properties": {
          "title": { "type": "string" },
          "body": { "type": "string" }
        },
        "required": ["body"]
      }
    },
    {
      "name": "set_reminder",
      "description": "Set a reminder notification. Parse the time from the user's request.",
      "input_schema": {
        "type": "object",
        "properties": {
          "message": { "type": "string" },
          "trigger_time": { "type": "string", "description": "ISO 8601 datetime" }
        },
        "required": ["message", "trigger_time"]
      }
    },
    {
      "name": "run_on_mac",
      "description": "Run a shell command on the user's Mac. Use for Claude Code tasks, file operations, git commands.",
      "input_schema": {
        "type": "object",
        "properties": {
          "command": { "type": "string" },
          "working_directory": { "type": "string" }
        },
        "required": ["command"]
      }
    },
    {
      "name": "search_transcript",
      "description": "Search today's transcript for mentions of a topic, person, or keyword.",
      "input_schema": {
        "type": "object",
        "properties": {
          "query": { "type": "string" },
          "time_range_minutes": { "type": "integer", "description": "How far back to search, in minutes. Default: entire day." }
        },
        "required": ["query"]
      }
    }
  ]
}
```

### Mac Bridge (Claude Code Integration)

The user wants to trigger Claude Code on their Mac from their phone. Architecture:

**Option A: SSH Tunnel**

The iPhone SSHs into the Mac over the local network (or via Tailscale for remote access). It executes commands in a shell where Claude Code is available.

```swift
class MacBridge {
    let host: String  // Mac's IP or Tailscale hostname
    let port: Int = 22
    let username: String
    let privateKey: String  // Stored in iOS Keychain

    func execute(_ command: String) async throws -> String {
        // Use NMSSH or libssh2 wrapper
        // Connect, authenticate with key, run command, return output
    }
}
```

**Option B: Lightweight HTTP Server on Mac**

Run a small HTTP server on the Mac (a simple Swift or Python script) that accepts commands and returns results. The iPhone calls it over the local network.

```python
# mac_bridge_server.py (runs on Mac)
from flask import Flask, request, jsonify
import subprocess

app = Flask(__name__)

@app.route('/exec', methods=['POST'])
def execute():
    cmd = request.json['command']
    cwd = request.json.get('cwd', '~')
    result = subprocess.run(cmd, shell=True, capture_output=True, text=True, cwd=cwd)
    return jsonify({
        'stdout': result.stdout,
        'stderr': result.stderr,
        'returncode': result.returncode
    })

# Secured via: local network only + bearer token + Tailscale ACLs
```

**Option A (SSH) is recommended for v0.1** because it requires no additional software on the Mac. The user just needs SSH enabled (System Preferences > Sharing > Remote Login) and an SSH key pair.

### Action Execution Flow

```mermaid
sequenceDiagram
    participant User
    participant Claude as Claude API
    participant Parser as Action Parser
    participant Registry as Action Registry
    participant Mac as Mac (SSH)

    User->>Claude: "Hey Claude, run the tests in my project"
    Claude-->>Parser: Tool use: run_on_mac("cd ~/project && swift test")
    Parser->>Registry: Lookup run_on_mac handler
    Registry->>Mac: SSH: "cd ~/project && swift test"
    Mac-->>Registry: stdout: "All tests passed (14 tests)"
    Registry-->>Claude: Tool result: "All tests passed (14 tests)"
    Claude-->>User: TTS: "All 14 tests passed in your project."
```

---

## Audio Routing

### Route Detection and Management

```swift
class AudioRouteManager: ObservableObject {
    @Published var currentRoute: AudioRoute = .builtInSpeaker

    enum AudioRoute {
        case builtInSpeaker    // Phone mic + speaker
        case airPods           // AirPods mic + AirPods speaker
        case bluetooth         // Other Bluetooth device
        case wired             // Wired headphones
    }

    init() {
        NotificationCenter.default.addObserver(
            forName: AVAudioSession.routeChangeNotification,
            object: nil,
            queue: .main
        ) { [weak self] notification in
            self?.handleRouteChange(notification)
        }
    }

    private func handleRouteChange(_ notification: Notification) {
        guard let info = notification.userInfo,
              let reasonValue = info[AVAudioSessionRouteChangeReasonKey] as? UInt,
              let reason = AVAudioSession.RouteChangeReason(rawValue: reasonValue)
        else { return }

        let session = AVAudioSession.sharedInstance()
        let outputs = session.currentRoute.outputs

        if outputs.contains(where: { $0.portType == .bluetoothA2DP || $0.portType == .bluetoothLE }) {
            currentRoute = .airPods
        } else if outputs.contains(where: { $0.portType == .headphones }) {
            currentRoute = .wired
        } else {
            currentRoute = .builtInSpeaker
        }

        // Reconfigure audio engine if needed
        // AirPods use a different sample rate than built-in mic
    }
}
```

### AirPods Mode (Hands-Free)

When AirPods are connected:

- Input comes from the AirPods mic.
- Output goes to the AirPods speakers.
- The user can interact without touching the phone.
- Bluetooth audio uses the HFP (Hands-Free Profile) codec at 16kHz, which matches the Deepgram input requirement.

### Phone Speaker Mode (Walkie-Talkie Style)

When no AirPods are connected:

- Input comes from the bottom mic.
- Output goes to the phone speaker (not the earpiece -- use `.defaultToSpeaker` option).
- The TTS response plays at a reasonable volume, like a speakerphone call.

### AirPods Battery Management

AirPods have approximately 5-6 hours of battery life for audio playback, less for microphone use. For all-day usage:

- The app monitors AirPods battery level via `AVAudioSession` route metadata.
- When battery drops below 15%, the app notifies the user via a brief TTS message: "AirPods battery is low. You can swap to the other ear."
- The user can put one AirPod in the case to charge while using the other. iOS automatically switches the active mic/speaker to the remaining AirPod.
- The app handles the route change notification when an AirPod is removed/inserted without interrupting the audio session.

---

## Cost Estimates

### Per-Unit Costs

| Service | Pricing | Unit |
|---------|---------|------|
| Apple Developer Account | $99/year | Annual |
| Deepgram Nova-2 Streaming | $0.0043/min | Per minute of audio |
| Claude API (Sonnet) Input | $3.00/M tokens | Per million input tokens |
| Claude API (Sonnet) Output | $15.00/M tokens | Per million output tokens |
| ElevenLabs TTS | $0.30/1K chars | Per 1,000 characters |
| OpenAI TTS (alternative) | $15.00/M chars | Per million characters |
| Picovoice Porcupine | Free tier or $5/mo | Wake word detection |

### Daily Usage Estimates (8 hours active)

**Deepgram Transcription:**
- 8 hours = 480 minutes
- With VAD (only transcribing when speech detected, ~40% of time): 192 minutes
- Cost: 192 min x $0.0043/min = **$0.83/day**

**Claude API:**
- 50 interactions/day average
- Average context per interaction: ~5,000 input tokens
- Average response: ~200 output tokens
- Input cost: 50 x 5,000 / 1M x $3.00 = **$0.75/day**
- Output cost: 50 x 200 / 1M x $15.00 = **$0.15/day**
- Context compression calls (every 30 min, 16 per day):
  - Input: 16 x 8,000 / 1M x $3.00 = $0.38
  - Output: 16 x 500 / 1M x $15.00 = $0.12
- Total Claude: **$1.40/day**

**TTS (ElevenLabs):**
- 50 responses/day, average 150 characters each = 7,500 chars
- Cost: 7.5 x $0.30 = **$2.25/day** (ElevenLabs)
- Alternative (OpenAI TTS): 7,500 / 1M x $15.00 = **$0.11/day**

### Monthly Cost Summary

| Component | Daily (ElevenLabs) | Daily (OpenAI TTS) | Monthly (ElevenLabs) | Monthly (OpenAI TTS) |
|-----------|-------------------|-------------------|---------------------|---------------------|
| Deepgram | $0.83 | $0.83 | $24.90 | $24.90 |
| Claude API | $1.40 | $1.40 | $42.00 | $42.00 |
| TTS | $2.25 | $0.11 | $67.50 | $3.30 |
| **Total** | **$4.48** | **$2.34** | **$134.40** | **$70.20** |

Apple Developer Account adds $99/year = $8.25/month.

**Recommendation:** Use OpenAI TTS for v0.1. The cost difference is dramatic ($3.30/mo vs $67.50/mo) and quality is good. Switch to ElevenLabs later if voice quality matters more.

### Cost Optimization Levers

1. **Aggressive VAD.** Only send audio to Deepgram when speech is detected. Could reduce Deepgram costs by 50-70%.
2. **Fewer compression calls.** Summarize every hour instead of every 30 minutes.
3. **Shorter context.** Send less transcript per interaction. Most queries only need the last 5 minutes.
4. **Claude Haiku for compression.** Use the cheaper model for summarization tasks. (Input: $0.25/M, Output: $1.25/M -- 10x cheaper.)
5. **On-device Whisper.** Eliminate Deepgram entirely for local transcription (see Future Features).

---

## Data Model

### SQLite Schema

```sql
-- Transcript segments from continuous listening
CREATE TABLE transcript_segments (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp REAL NOT NULL,              -- Unix timestamp
    text TEXT NOT NULL,                   -- Transcribed text
    confidence REAL,                      -- Deepgram confidence score
    is_final BOOLEAN NOT NULL DEFAULT 1,  -- Final vs interim result
    duration_ms INTEGER,                  -- Duration of this segment
    session_id TEXT NOT NULL,             -- Groups segments by listening session
    is_compressed BOOLEAN DEFAULT 0,      -- Has this been summarized?
    created_at REAL NOT NULL DEFAULT (strftime('%s', 'now'))
);

CREATE INDEX idx_transcript_timestamp ON transcript_segments(timestamp);
CREATE INDEX idx_transcript_session ON transcript_segments(session_id);

-- Compressed summaries of older transcript segments
CREATE TABLE transcript_summaries (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    start_timestamp REAL NOT NULL,
    end_timestamp REAL NOT NULL,
    summary TEXT NOT NULL,
    token_count INTEGER,
    created_at REAL NOT NULL DEFAULT (strftime('%s', 'now'))
);

-- Conversations with Claude (query/response pairs)
CREATE TABLE conversations (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    session_id TEXT NOT NULL,
    timestamp REAL NOT NULL,
    user_query TEXT NOT NULL,
    claude_response TEXT NOT NULL,
    context_tokens_used INTEGER,
    model TEXT NOT NULL,
    tools_used TEXT,                       -- JSON array of tool names used
    created_at REAL NOT NULL DEFAULT (strftime('%s', 'now'))
);

CREATE INDEX idx_conversations_timestamp ON conversations(timestamp);

-- Actions executed by Claude
CREATE TABLE action_log (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    conversation_id INTEGER REFERENCES conversations(id),
    action_type TEXT NOT NULL,             -- 'take_note', 'set_reminder', etc.
    action_input TEXT NOT NULL,            -- JSON of action parameters
    action_result TEXT,                    -- JSON of action result
    status TEXT NOT NULL DEFAULT 'pending', -- 'pending', 'success', 'failed'
    timestamp REAL NOT NULL,
    created_at REAL NOT NULL DEFAULT (strftime('%s', 'now'))
);

-- Notes saved via Claude
CREATE TABLE notes (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT,
    body TEXT NOT NULL,
    source_conversation_id INTEGER REFERENCES conversations(id),
    created_at REAL NOT NULL DEFAULT (strftime('%s', 'now'))
);

-- User preferences
CREATE TABLE preferences (
    key TEXT PRIMARY KEY,
    value TEXT NOT NULL
);

-- Default preferences
INSERT INTO preferences (key, value) VALUES
    ('wake_word', 'hey claude'),
    ('tts_provider', 'openai'),
    ('tts_voice', 'alloy'),
    ('active_hours_start', '08:00'),
    ('active_hours_end', '22:00'),
    ('vad_enabled', 'true'),
    ('transcript_retention_days', '7'),
    ('mac_ssh_host', ''),
    ('mac_ssh_user', ''),
    ('mac_ssh_key_id', '');
```

### Swift Data Models

```swift
import Foundation
import GRDB

struct TranscriptSegment: Codable, FetchableRecord, PersistableRecord {
    var id: Int64?
    let timestamp: TimeInterval
    let text: String
    let confidence: Double?
    let isFinal: Bool
    let durationMs: Int?
    let sessionId: String
    var isCompressed: Bool
    let createdAt: TimeInterval

    static let databaseTableName = "transcript_segments"
}

struct Conversation: Codable, FetchableRecord, PersistableRecord {
    var id: Int64?
    let sessionId: String
    let timestamp: TimeInterval
    let userQuery: String
    let claudeResponse: String
    let contextTokensUsed: Int?
    let model: String
    let toolsUsed: String?
    let createdAt: TimeInterval

    static let databaseTableName = "conversations"
}

struct ActionLogEntry: Codable, FetchableRecord, PersistableRecord {
    var id: Int64?
    let conversationId: Int64?
    let actionType: String
    let actionInput: String
    let actionResult: String?
    var status: String
    let timestamp: TimeInterval
    let createdAt: TimeInterval

    static let databaseTableName = "action_log"
}
```

---

## MVP Scope (v0.1)

### Goal

A working prototype that can: listen in the background, transcribe, detect a wake word, send a query to Claude with basic context, and speak the response. No polish. Functional proof of concept.

### MVP Features (Must Have)

| Feature | Effort Estimate | Priority |
|---------|----------------|----------|
| AVAudioSession background audio setup | 1 day | P0 |
| AVAudioEngine input tap + PCM conversion | 1 day | P0 |
| Deepgram WebSocket streaming transcription | 2 days | P0 |
| Local transcript storage (SQLite) | 1 day | P0 |
| Wake word detection (scan Deepgram output for "hey claude") | 0.5 days | P0 |
| Claude API integration (basic, with last 5 min of transcript) | 1 day | P0 |
| OpenAI TTS playback | 1 day | P0 |
| Minimal SwiftUI UI (start/stop button, transcript view) | 1 day | P0 |
| Audio route handling (speaker + AirPods) | 1 day | P0 |

**Total MVP estimate: 9-10 days of focused development.**

### MVP Architecture (Simplified)

```mermaid
graph LR
    Mic["Mic"] --> Engine["AVAudioEngine"]
    Engine --> DG["Deepgram WS"]
    DG --> Transcript["SQLite Transcript"]
    DG --> WakeCheck{"'Hey Claude'<br/>in text?"}
    WakeCheck -->|Yes| Capture["Capture Query"]
    Capture --> Claude["Claude API<br/>(last 5 min context)"]
    Claude --> TTS["OpenAI TTS"]
    TTS --> Speaker["Speaker/AirPods"]
```

### Deferred to v0.2+

| Feature | Why Deferred |
|---------|-------------|
| Context compression / summarization | Not needed until transcripts exceed context window |
| Picovoice wake word (on-device model) | Deepgram transcript scanning works for v0.1 |
| Action system (notes, reminders, Mac bridge) | Core voice loop must work first |
| VAD (voice activity detection) | Optimization, not correctness |
| AirPods battery monitoring | Nice to have |
| Settings UI | Hardcode preferences for v0.1 |
| Transcript search | Not needed for basic interactions |

### v0.1 File Structure

```
AlwaysOnClaude/
├── App/
│   ├── AlwaysOnClaudeApp.swift          // SwiftUI app entry point
│   └── ContentView.swift                // Main UI (start/stop, transcript)
├── Audio/
│   ├── AudioSessionManager.swift        // AVAudioSession configuration
│   ├── AudioEngineManager.swift         // AVAudioEngine, input tap
│   └── AudioRouteManager.swift          // Route change handling
├── Transcription/
│   ├── DeepgramClient.swift             // WebSocket client for Deepgram
│   └── TranscriptStore.swift            // SQLite read/write
├── Assistant/
│   ├── WakeWordDetector.swift           // Scans transcript for "hey claude"
│   ├── AssistantStateMachine.swift       // State management
│   ├── ClaudeClient.swift               // Anthropic API client
│   └── ContextBuilder.swift             // Assembles context from transcript
├── TTS/
│   └── TTSClient.swift                  // OpenAI TTS API + playback
├── Models/
│   ├── TranscriptSegment.swift
│   ├── Conversation.swift
│   └── Database.swift                   // GRDB setup
├── Config/
│   └── APIKeys.swift                    // API keys (from Keychain in prod)
└── Resources/
    ├── Info.plist                        // Background modes declared
    └── activation_chime.caf             // Short chime sound
```

### Development Sequence

1. **Day 1-2:** Audio foundation. Get AVAudioSession + AVAudioEngine running in the background. Verify the app stays alive when backgrounded. Test with AirPods.
2. **Day 3-4:** Deepgram integration. Stream audio to Deepgram over WebSocket. Display live transcript in the UI. Store segments in SQLite.
3. **Day 5:** Wake word detection. Scan Deepgram output for "hey claude." Transition to active listening state. Capture the query.
4. **Day 6-7:** Claude integration. Build context from last 5 minutes of transcript. Send to Claude API. Receive streaming response.
5. **Day 8:** TTS. Send Claude's response to OpenAI TTS. Play audio through the current output route.
6. **Day 9-10:** Polish and testing. End-to-end flow. Handle edge cases (interruptions, route changes, network failures). Basic error handling.

---

## Future Features

### v0.2: Actions and Context Compression

- Implement the action system (notes, reminders).
- Add context compression pipeline with Claude Haiku.
- Add VAD to reduce Deepgram costs.
- Settings UI for wake word, TTS voice, active hours.

### v0.3: Mac Integration

- SSH bridge to Mac for Claude Code execution.
- Display command output via TTS or push notification.
- Secure key management with iOS Keychain + Tailscale.

### v0.4: Intelligence Upgrades

- **Speaker diarization.** Use Deepgram's diarization feature to label segments by speaker. Context becomes richer: "In your meeting with Alex, he said the deadline is Friday."
- **Proactive suggestions.** Claude periodically reviews the transcript and speaks up if it notices something relevant. Example: "You mentioned needing to email Sarah about the contract. Want me to draft that?" Triggered by a background timer, not a wake word.
- **Conversation topics.** Automatically tag transcript segments by topic (work, personal, project X). Let the user ask "What did we discuss about project X today?"

### v0.5: Multi-Device and Ecosystem

- **Mac companion app.** Sync transcript to the Mac. View and search transcripts on a larger screen. Transcript available in the menu bar.
- **Calendar integration.** Pull calendar events. Claude knows you have a meeting at 2pm and can say "Your meeting with the design team starts in 5 minutes."
- **Email integration.** Draft and send emails via the Mail app or Gmail API.
- **Shortcuts integration.** Expose actions as Siri Shortcuts for automation.

### Long-Term

- **On-device Whisper.** Run Whisper (tiny or base model) on the Neural Engine for local transcription. Eliminates Deepgram cost entirely. Accuracy is slightly lower but acceptable for context building. Use Deepgram only for active query transcription where accuracy matters.
- **Offline mode.** On-device Whisper + on-device wake word + cached Claude responses for common queries. Fully functional without internet for basic interactions.
- **Watch app.** Apple Watch as an alternative mic/speaker for situations where the phone is not nearby.
- **Spatial audio on AirPods Pro.** Position Claude's voice in a specific location in 3D space so it feels like a person standing next to you.
- **Emotion and tone detection.** Detect stress or frustration in the user's voice and adjust Claude's tone accordingly.

---

## Appendix: Key Technical Risks

| Risk | Severity | Mitigation |
|------|----------|------------|
| iOS kills the app despite audio session | High | Test extensively. Keep audio tap active even when not transcribing. Monitor for termination events. |
| Deepgram WebSocket drops in background | High | Implement reconnection logic with exponential backoff. Buffer audio locally during disconnection. |
| High battery drain makes the app unusable | Medium | Implement VAD aggressively. Allow user to configure active hours. Profile power usage with Instruments. |
| Wake word false positives | Medium | Dual-layer detection (phonetic + transcript). Let user adjust sensitivity. |
| Context window overflow | Low | Compression pipeline handles this. Use claude-sonnet-4-20250514 with 200K context as baseline. |
| Network latency makes interactions feel slow | Medium | Stream everything. Deepgram streams transcripts. Claude streams responses. TTS streams audio. No step waits for the full result before starting the next. |
| App Store rejection (always-on mic access) | Medium | This is a personal app, not for App Store distribution. Sideload via Xcode or distribute via TestFlight. |

---

## Appendix: System Prompt for Claude

```
You are Claude, an always-on voice assistant running on the user's iPhone. You have
access to a running transcript of the user's day. You can hear what they discuss in
meetings, conversations, and when they think out loud.

When the user addresses you with "Hey Claude," respond conversationally and concisely.
You are speaking out loud via TTS, so keep responses short (1-3 sentences) unless
the user asks for detail.

You have access to the following tools:
- take_note: Save a note for the user
- set_reminder: Set a reminder at a specific time
- search_transcript: Search today's transcript for a topic
- run_on_mac: Execute a command on the user's Mac

Use tools when appropriate. If the user says "remember that" or "note that down,"
use take_note. If they ask about something discussed earlier, use search_transcript
first to find it.

Be direct. Do not pad responses with pleasantries. Do not ask "is there anything
else?" The user will address you again if they need you.

Current time: {current_time}
Today's date: {current_date}

=== TODAY'S CONTEXT ===
{day_summary}

=== RECENT TRANSCRIPT (last 15 minutes) ===
{recent_transcript}

=== RECENT CONVERSATIONS ===
{recent_conversations}
```
