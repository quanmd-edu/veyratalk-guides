# macOS Virtual Microphone Setup (BlackHole 2ch) for Bot-Free Meeting Translation

How to route live voice translation from **[VeyraTalk](https://veyratalk.com/)** into Zoom, Google Meet, Microsoft Teams, or VooV on macOS without inviting a third-party bot.

## Steps
1. Install **BlackHole 2ch** (`brew install blackhole-2ch` or via installer from `existential.audio`).
2. Wear headphones so your Mac's microphone stays isolated from system playback.
3. Open [VeyraTalk](https://veyratalk.com/) in Chrome or Edge, select your physical mic as input, and set translated audio output to `BlackHole 2ch`.
4. In Zoom / Meet / Teams / VooV audio settings, set **Microphone** to `BlackHole 2ch` and **Speaker** to your headphones.
5. Open VeyraTalk's floating bilingual captions window for guest replies (latency typically < 1.5s).

More details: [Translate Meetings Without a Bot](https://veyratalk.com/guides/translate-meetings-without-bot)
