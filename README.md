<div align="center">

# 🔵 Olvis

### A hands-free, bilingual (English + Telugu) voice assistant that runs on an ordinary laptop

*Say "Hey Olvis", ask in English or Telugu, and get an answer in the same language.*

![Windows 11](https://img.shields.io/badge/Windows-11-0078D6)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB)
![Local AI](https://img.shields.io/badge/AI%20brain-runs%20locally-2ea44f)
![Languages](https://img.shields.io/badge/languages-English%20%7C%20Telugu-f47230)
![No GPU](https://img.shields.io/badge/GPU-not%20required-lightgrey)

</div>

> **Source code is private.** This repository showcases the design, the measured results and what Olvis can do.
> Code is available on request.

**Contents:** Why I built it · What it can do · Real output · Demo · How it works · Skills and tools · Results · Privacy ·
First real users · Who it can help · Limitations

---

## 🎯 Why I built it

My grandparents love watching YouTube on the laptop, but they aren't comfortable with technology. I built Olvis with them in mind:
no typing and no menus. They can just say *"Hey Olvis"* and ask in Telugu or English.
My grandparents and my friends' grandparents are testing it now.

Four goals shaped it:

1. **Hands-free.** It starts with the laptop and is always ready.
2. **Free and local AI.** The brain runs on my own laptop, with no paid AI subscription.
3. **Speaks my language.** It understands Telugu as well as English, and answers in everyday Hyderabadi Telugu instead of formal Telugu.
   Important things like the time, date and weather can always be spoken in Telugu, even when the question is in English.
4. **Useful and safe.** It opens apps and does real tasks, but can't run arbitrary commands.

It also became a way to learn how speech recognition, wake words and local language models behave on ordinary hardware, by measuring them.

---

## ✨ Highlights

- **Always ready, hands-free.** Starts with Windows. There's no window to open and no button to press: just say *"Hey Olvis"*.
- **Bilingual, including mixed speech.** It understands English and Telugu and replies in casual Hyderabadi Telugu
  mixed with English words, the way people actually talk ("Okay, YouTube open చేస్తున్నా").
- **Telugu for the important things.** One setting makes the time, date and weather always come out in simple spoken Telugu.
- **A private brain.** The language model (Gemma 3 4B) runs **on the laptop** through Ollama. There's no cloud AI subscription.
- **Shows its state.** A small on-screen orb glows blue when listening, purple when thinking and green when speaking.
- **Does real tasks:** apps, websites, YouTube, weather, timers, reminders, volume, media, screenshots and locking the screen.
- **Measured, including what didn't work.** Wake-word accuracy, false wake-ups per hour, language detection and response time
  were all tested (see [Results](#-results)).

---

## 🗣️ What Olvis can do

| Category | Say it in English | Or in Telugu |
|---|---|---|
| 🌐 Open apps & websites | "Open Chrome", "Open Notepad", "Go to github.com" | "క్రోమ్ ఓపెన్ చెయ్" |
| ▶️ YouTube | "Play lo-fi music on YouTube" | "YouTube లో తెలుగు పాటలు పెట్టు" |
| 🔎 Web search | "Search for best biryani in Hyderabad" | "బిర్యానీ గురించి సెర్చ్ చెయ్" |
| 🌦️ Weather | "What's the weather today?", "Weather in Hyderabad" | "ఈరోజు వెదర్ ఎలా ఉంది?" |
| 🕒 Time & date | "What time is it?", "What's the date?" | "టైమ్ ఎంత?" |
| ⏲️ Timers | "Set a timer for 10 minutes" | "పది నిమిషాలు టైమర్ పెట్టు" |
| 🔔 Reminders | "Remind me in 20 minutes to drink water" (spoken **and** shown as a pop-up) | "ఇరవై నిమిషాల్లో నీళ్ళు తాగమని గుర్తు చెయ్" |
| 🔊 Volume & media | "Volume up", "Mute", "Pause", "Next song" | "వాల్యూమ్ పెంచు" |
| 📸 Screenshot | "Take a screenshot" (saved to Pictures) | "స్క్రీన్‌షాట్ తీయి" |
| 🔒 Lock / power | "Lock my laptop", "Shut down" (asks for **voice confirmation** first) | "లాక్ చెయ్" |
| 💬 Questions & small talk | "What's the capital of France?", "How are you?" | "ఏం చేస్తున్నావ్?", "నాకు ఒక జోక్ చెప్పు" |

Telugu commands are translated to English before they run, so unusual phrasings can be misunderstood.

**One request per wake word.** After answering, Olvis goes back to waiting for "Hey Olvis". The microphone stays on so it
can hear the wake word, but anything else it picks up is discarded.

---

## 💬 Real output

Replies copied from the running assistant and its test runs:

| Request | What Olvis said | How it was answered |
|---|---|---|
| "What is the capital of France" | "The capital of France is Paris." | Local AI model |
| "Open Notepad" | "Opening notepad." (and it opened) | Action engine |
| "How are you" | "I'm good, thanks! How are you?" | Instant reply |
| "ఏం చేస్తున్నావ్" *(what are you doing?)* | "ఏం లేదు, నీ కోసమే wait చేస్తున్నా! చెప్పు, ఏం కావాలి?" *(nothing, just waiting for you! tell me, what do you need?)* | Instant reply |
| "రేపు exam ఉంది tension గా ఉంది" *(exam tomorrow, I'm tense)* | "అబ్బో, రేపు పరీక్ష ఉంటే tension అంటలే! చల్లగా ఉండు, బాగా చదువు, success guaranteed!" | Local AI model |

**And one that went wrong:** Olvis once heard "ఏం చేస్తున్నావ్" as *"I'm Justin now"* and replied *"Hello Justin, it's nice to
meet you."* The language detector was 96% sure it was English. Checking the Telugu transcript for everyday Telugu words fixed it.

---

## 🎬 Demo

[![Watch the Olvis demo](assets/demo_poster.png)](assets/olvis_demo.mp4)

▶️ **[Watch the demo video](assets/olvis_demo.mp4)** (1 min, with captions and English translations)

*A real session, edited: waiting time is shortened, the desktop background is replaced, my city is hidden, one request is left out, and
Olvis's replies are re-voiced from its log because the microphone recorded them poorly.*

**How the Telugu setting came about:** in this recording I asked for the time in English, and the voice read it out in Telugu. That
wasn't planned, but I realized it was exactly what my grandparents would find easier, so I turned it into a proper setting for the time,
date and weather:

| Request | Setting off | Setting on |
|---|---|---|
| "What time is it?" | "It's 7:06 AM" | "ఇప్పుడు టైమ్ ఉదయం 7:06." |
| "What's the date?" | "Today is Thursday, December 24." | "ఈరోజు గురువారం, December 24." |

---

## 🧠 How it works

```mermaid
flowchart TB
    MIC["🎤 Microphone"] --> VAD["Speech detector<br/>(energy threshold)"]
    VAD --> WAKE["Wake word<br/>Whisper base.en + hotword"]
    WAKE -->|"too quiet / unclear"| SLEEP["😴 ignore"]
    WAKE -->|"Hey Olvis"| LANG{"Language?"}
    LANG -->|"clear English"| EN["English text"]
    LANG -->|"unsure"| DET["2-stage detector<br/>Whisper base → small"]
    DET -->|"English"| EN
    DET -->|"Telugu"| TE["Telugu ears<br/>IIT Madras Whisper-Telugu"]
    TE --> ROUTE
    EN --> ROUTE{"What kind<br/>of request?"}
    ROUTE -->|"small talk"| QUICK["Instant reply"]
    ROUTE -->|"command"| ACT["Action engine<br/>apps · web · weather · timers…"]
    ROUTE -->|"question"| LLM["Local brain<br/>Gemma 3 4B via Ollama"]
    QUICK --> TTS
    ACT --> TTS
    LLM -->|"streamed sentence by sentence"| TTS["🔈 Voice<br/>female neural voice"]
    TTS --> ORB["🔵 Orb shows state"]
```

### The pipeline, step by step

1. **Listening cheaply.** A simple energy detector waits for speech. Only speech chunks are passed to the wake-word check.
2. **Wake word.** Whisper `base.en`, biased with a *"Hey Olvis"* hotword, transcribes each chunk. A fuzzy matcher accepts
   the ways Whisper tends to mishear the name ("Hey Elvis", "Hi Olvis", "all this"…). A **loudness + confidence filter**
   rejects faint background speech, such as a video playing or people talking in another room.
3. **Which language?** Clear English skips this step. Otherwise, a fast Whisper `base` detector runs first, and the more
   accurate Whisper `small` decides only when the fast one isn't sure. A final check looks for everyday Telugu words,
   because short Telugu phrases can sound like English to a speech model ("ఏం చేస్తున్నావ్" → "I'm Justin now").
4. **Understanding Telugu.** A Telugu fine-tuned Whisper from IIT Madras, converted to int8 with CTranslate2.
5. **Deciding what to do.** Small talk gets an instant reply. Commands go to a rule-based action engine (Telugu commands
   are translated to English first). Everything else goes to the local language model.
6. **Answering.** Replies are streamed: the first sentence is spoken while the rest is still being generated.

### One request, start to finish

What happens when I say *"Hey Olvis"*, pause, then ask *"ఏం చేస్తున్నావ్?"*:

| Step | What happens inside |
|---|---|
| 1. Sound arrives | The microphone is read in 30 ms blocks. Recording starts when the sound is louder than a fixed minimum and 4× the room's background noise, and keeps the 0.3 s before that so the first syllable isn't lost. |
| 2. Wake check | After 0.45 s of silence, Whisper transcribes the clip. It must contain something close to "Hey Olvis", be loud enough (RMS 200 or more) and be clear enough (log-probability −1.1 or higher). |
| 3. Orb turns blue | Olvis records the question until 1.1 s of silence, for up to 20 s. |
| 4. Language check | The English transcript is unclear, so the language detectors run. If they still say English for a short phrase, the Telugu model transcribes it and Olvis looks for everyday Telugu words. |
| 5. Orb turns purple | "ఏం చేస్తున్నావ్" matches the small-talk list, so the reply is ready with no AI call. |
| 6. Orb turns green | The reply is turned into speech and played. The microphone is muted so Olvis doesn't hear itself. |
| 7. Back to waiting | The orb disappears until the next "Hey Olvis". |

**If it had been a command**, such as *"ఈరోజు వెదర్ ఎలా ఉంది?"*, it would be translated to English and matched against the action rules, and the
result would be turned back into Telugu. **If it had been an open question**, it would go to Gemma 3 with the last few messages as context.
That memory holds 6 messages and clears after 5 quiet minutes.

### Assistant states (the orb)

```mermaid
stateDiagram-v2
    [*] --> Asleep
    Asleep --> Listening: "Hey Olvis" 🔵
    Listening --> Thinking: request heard 🟣
    Thinking --> Speaking: answer ready 🟢
    Speaking --> Asleep: done (one request per wake word)
    Listening --> Asleep: nothing said
```

---

## 🧰 Skills and tools

### Skills this project involved

| Area | What it covered |
|---|---|
| **Speech AI** | Speech-to-text, wake-word detection, language detection, text-to-speech, Telugu–English mixed speech |
| **Machine learning** | Synthetic data generation, audio augmentation, hard-negative mining, training a PyTorch classifier, speaker-separated test sets |
| **Evaluation** | Recall vs false alarms per hour, choosing thresholds, comparing with a baseline, tracing failures on live audio |
| **Local LLMs** | Running Gemma 3 on a CPU, prompt design, streaming replies, routing requests between rules and the model |
| **Performance** | Finding bottlenecks from logs and timings, int8 models, memory use |
| **Software** | Python, threading and audio streams, Windows APIs, on-screen UI, privacy and safety design |

### What I used, how I used it, and what I got

| Part | What I used | How I used it | What I got |
|---|---|---|---|
| Wake word | faster-whisper `base.en` (int8) | Biased it with the hotword "Hey Olvis", then fuzzy-matched common mishearings and filtered by loudness and confidence | 67% of test wake words caught, 1.1 false wake-ups per hour |
| Wake-word research | openWakeWord speech embeddings + PyTorch | Trained my own small classifier ([details](#1-custom-wake-word-model-vs-whisper)) | Same recall as Whisper on test clips with 16× less CPU, but not reliable on live audio yet |
| Language detection | Whisper `base` and `small` | Fast model first, accurate model when unsure, then a Telugu word check | 38 of 39 test clips correct |
| Telugu speech-to-text | `vasista22/whisper-telugu-small` | Converted to CTranslate2 int8 (about 248 MB) after generic Whisper failed on Telugu | Runs on CPU in a few seconds. In a small check of 4 sentences: 2 perfect, 1 partly right, 1 wrong |
| Brain | Gemma 3 4B through Ollama | One shared model for both languages, short prompts, streamed replies | First sentence in about 4 s on CPU |
| Voice | Microsoft *Shruti* neural voice (`edge-tts`) | Speaks each sentence as soon as it is written | One consistent voice in both languages |
| Offline voices | Kokoro-82M (English), Meta MMS (Telugu) | Loaded only if the online voice fails | Olvis can still talk without internet |
| Actions | Python, Windows APIs, Open-Meteo | Rules match a request to a fixed list of safe actions | Predictable commands with no AI guessing in English |
| Development | Claude Code (AI coding assistant), Git, GitHub | Pair-programming: writing code, running tests and analysing results | A working assistant with its test results documented |
| Screen orb | Tkinter + Win32 window styles | Transparent, click-through, never takes focus | You can see when it is listening |

**Hardware:** Intel i7-1355U laptop, 16 GB RAM, no GPU.

---

## 📊 Results

### 1. Custom wake-word model vs Whisper

Whisper is a heavy model to run on every sound all day, so I trained a small *"Hey Olvis"* detector to see if it could take over.

**How I trained it**

1. **Synthetic speech:** 390 "Hey Olvis" clips from 26 Kokoro voices at 5 speeds, plus 336 look-alikes ("Hey Elvis", "All this", "Hey Siri") and
   192 ordinary sentences. Six more voices were held out for testing.
2. **My own voice (v2 only):** 32 recordings, expanded to 1,920 training clips with room echo, noise, background chatter, and speed and volume changes.
3. **Other people's speech:** LibriSpeech, split so that no speaker appears in both training and testing.
4. **Model:** frozen openWakeWord embeddings (16 frames × 96 values) into a small network with two 128-unit layers.
5. **Hard-negative mining:** after a first round, sounds that fooled the model got 8× weight in a second round.

**How I tested it:** 15 new recordings of my "Hey Olvis", 8 look-alike phrases, and 2.8 hours of other people's speech.

![Wake-word comparison](assets/wake_word.png)

| Detector | Wake words caught | False wake-ups / hour | Look-alikes that woke it (of 8) | CPU s per hour |
|---|---|---|---|---|
| Whisper `base.en` + hotword | **67%** (10 of 15) | **1.1** | 1 | 801 |
| Trained v1 (synthetic voices only) | 27% (4 of 15) | 2.1 | 0 | **51** |
| Trained v2 (+ my recordings), threshold 0.98 | **67%** (10 of 15) | 1.4 | 0 | **51** |
| Trained v2, threshold fixed in advance (0.999) | 20% (3 of 15) | 0 | 0 | **51** |

**What I learned**
- **Real recordings matter.** Adding 32 clips of the actual speaker took recall from 27% to 67%.
- **The 67% is optimistic.** I picked the 0.98 threshold after seeing the test results. With 15 clips, one clip is worth about 7 points.
- **It did not carry over to live audio.** 15 of 18 clips saved by the running assistant scored below 0.02, including clear
  "Hey Olvis" commands. The likely cause is a mismatch between the training recordings and the live audio path, which I have not confirmed.
- **Decision:** Olvis still uses Whisper for the wake word.

### 2. Filtering false wake-ups

At first, faint background audio was sometimes misheard as *"Hey Olvis"*. Plotting every wake event by **loudness** and
**Whisper confidence** showed a clear gap between real wake words and background speech, so two thresholds now reject
the background.

![False wake filter](assets/false_wakes.png)

*39 wake events from real use. I judged the labels from the transcripts and log, not by listening, and set the thresholds on
these same events, so this shows how the filter was designed rather than an independent test of it.*

### 3. Telugu / English language detection

![Language detection](assets/language_detection.png)

| Detector | Correct (of 39 clips) | Time per Telugu request |
|---|---|---|
| Whisper `small` | 37 | 2.1 s |
| Whisper `base` | 35 | **0.7 s** |
| **Two-stage (base → small)** | **38** | 1.6 s |

The two-stage version is quicker than `small` for Telugu and avoids the mistakes `base` makes alone. Unclear English gets slower,
because it runs both models; clear English skips this step. The clips mix synthetic voices with a few of my own recordings, and a
one-clip lead over `small` is too little to call it more accurate.

### 4. Speed

Everything runs on a laptop CPU, so speed took deliberate engineering:

![Latency](assets/latency.png)

*AI times are medians on the same two questions before and after. Start-up times are medians from the log (5 starts before, 3 after).
These exclude the time spent hearing the request and producing the voice.*

| Bottleneck found | Fix |
|---|---|
| Two language models loaded at once left only 1.7 GB of RAM free | One shared model for both languages |
| The model re-read a ~360-token Telugu prompt every time, about 9 s on CPU | Prompt cut to ~95 tokens |
| Nothing was spoken until the whole Telugu answer was written | Speech starts after the first sentence |
| The AI model translated every Telugu weather answer, which took about 15 s in the demo session | Ready-made Telugu sentences for time, date and weather, with no AI call |
| Everyday phrases went through the AI model | Instant replies for common small talk and commands |
| A local voice model loaded at every start | Loaded only when the online voice fails |

### 5. What the wake word looks like

![Spectrogram of "Hey Olvis"](assets/spectrogram.png)

*Frequency over time for one synthetic "Hey Olvis". "Hey" and "Ol" show stacked harmonic bands, and the "s" in "vis" is the burst of
high-frequency noise after 1.3 s.*

---

## 🔐 Privacy & safety by design

- **Local brain:** questions are answered by a model running on the laptop, not sent to an AI service.
- **Minimal data kept, all on the laptop:** the last 20 *wake-word attempts* are saved as audio to tune detection. Requests and
  replies are written to a local log. Speech without the wake word is neither saved nor transcribed into the log.
- **What goes online:** reply text is sent to Microsoft's speech service to be read aloud, and a reply can repeat part of what you
  asked. The weather service receives the city. Web searches open in the browser. Microphone audio never leaves the laptop.
- **Safe actions only:** Olvis can't run arbitrary commands or delete files. Shutdown, restart, sleep and sign-out need
  spoken confirmation.
- **No voice unlock:** unlocking Windows by voice was deliberately **not** built. A voice can be recorded and replayed.

---

## 👵 First real users

My grandparents and my friends' grandparents have been trying Olvis for everyday things:

| What they did | Example |
|---|---|
| Watched YouTube | Asked it to open Anamika videos on YouTube |
| Checked the weather | Asked what the weather is like |
| Had some fun | Asked for jokes and just chatted with it |

**Waking it up:** "Hey Olvis" worked about 4 times out of 5. This is an informal count from casual use, separate from the measured tests
in [Results](#-results).

---

## 🤝 Who can it help?

Olvis was built as a personal assistant and is being tested by my grandparents and my friends' grandparents. The same design (hands-free, spoken, in your own
language) could help many other people:

| Who | How it could help |
|---|---|
| **People with low vision or blindness** | Time, weather, reminders, opening apps and web searches by voice, with spoken answers. It would complement a screen reader, not replace one. |
| **People with limited hand mobility, RSI or arthritis** | Hands-free control of common tasks, without a keyboard or mouse. |
| **Elderly users and first-time computer users** | Plain speech instead of menus and typing, with a friendly voice and visual feedback from the orb. |
| **Regional-language speakers** | Works in **Telugu**, mixed with English the way people naturally speak. You don't need to know English or type. |
| **Students and busy professionals** | Timers, reminders and quick answers while your hands are busy, like while studying, cooking or working. |
| **Privacy-sensitive settings** | The brain runs locally, so questions aren't sent to a cloud AI. |

With customization, it could fit settings such as:
- **Home care:** medication and appointment reminders, spoken in the user's own language.
- **Education:** a study helper that explains things in Telugu.
- **Small offices and front desks:** custom voice commands for everyday tasks.

> Olvis is a personal project, not certified assistive or medical technology. Use in these settings would need
> testing with the people who will rely on it.

---

## 🎨 Make it yours

Olvis is built to be customized:

| You can change | Examples |
|---|---|
| **Name & wake word** | "Hey Olvis" → any name you like |
| **Voice** | Male or female, different accents, local offline voices |
| **Languages** | English + Telugu today. Other Indian and world languages are possible (Hindi was prototyped) |
| **Personality & style** | Formal, friendly, or casual local slang |
| **Tasks** | Your own apps, websites, folders, routines and reminders |
| **Brain** | Any local model through Ollama, or a cloud model for harder questions |

**Want your own assistant?** If you'd like a version set up for your own needs, feel free to reach out on
[GitHub](https://github.com/priya-ka-4).

---

## 🚧 Limitations & roadmap

**Current limitations**
- "Hey Olvis" is sometimes missed: about 1 in 3 attempts in my recorded test, and about 1 in 5 in casual use by my first testers.
- Questions take several seconds on a laptop CPU, and the 4B model can get facts wrong, especially in Telugu.
- The measured results come from small test sets with only my voice as the user, so they may differ for other voices, including older speakers.
- The neural voice needs internet. Offline, a simpler local voice is used.
- Windows only.

**Next steps**
- [ ] Retrain the wake-word model on live-microphone clips, then use it as a low-CPU first stage with Whisper confirming
- [ ] A "stop listening" privacy command
- [ ] More languages (Hindi was prototyped)
- [ ] Optional cloud model for complex questions

---

<div align="center">

**Built by [Priyanka Pedduri](https://github.com/priya-ka-4)** · AI/ML engineering · speech · local LLMs

</div>
