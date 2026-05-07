# しずかな耳 / Shizukana Mimi (Quiet Ears)

**A silence-rewarded listening game for ages 4–8.**
**1分間しずかにできるかな?**

🌐 **Play:** https://pndshch.github.io/shizukana-mimi/

---

## What is this?

Most apps for children reward **noise** — tap, shout, shake, splash.
This one rewards **silence**.

Sit somewhere comfortable with a phone. Tap *はじめる*.
For 60 seconds, the app listens to your room.

* When you stay quiet, the moon brightens, stars come out, and seven shy nocturnal animals (🦔 🐰 🦉 🐱 🦊 🐢 🦌) emerge one by one.
* If a sound spikes, the animals briefly hide and the meter slips back.
* When you reach 60 seconds, the app plays back the recording so you can **hear the texture of your own quiet** — the clock tick, the fan hum, a far-off bird you never noticed.

It is a small, deliberate antidote to the usual sensory deluge of children's media. A child who plays it learns to **listen actively** — a skill that pays off in classrooms, conversations, and the natural world.

## Who it's for

* **Ages 4–8**, with a grown-up nearby for the first run.
* Bedtime wind-down, library waiting rooms, "I-need-a-quiet-minute" moments.
* Parents who want a kid app that doesn't blast cartoon music.

## How it works

* **Web Audio API** captures the microphone amplitude in real time.
* The first 3 seconds **calibrate** the room's noise floor.
* Above-threshold audio = "rustle" → the silence credit drops, animals hide.
* Below-threshold = "stillness" → the credit climbs toward 60.
* `MediaRecorder` keeps the full 60-second recording locally; replay button on the result screen plays it back with a waveform.

**Privacy:** the recording stays in browser memory only. It is never uploaded, never written to disk, and is gone the moment you close the tab.

## Tech

* Single `index.html`, no build step, no dependencies.
* Pure HTML/CSS/JS, mobile-first.
* JP / EN bilingual (auto-detect, toggleable).
* Works offline once loaded.

## License

MIT
