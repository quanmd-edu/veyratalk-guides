# Windows Virtual Microphone Setup (VB-CABLE) for Live Meeting Translation

Step-by-step guide to routing real-time translated speech from **[VeyraTalk](https://veyratalk.com/)** into **Google Meet**, **Zoom**, **Microsoft Teams**, **Tencent Meeting (VooV)**, or **Slack Huddles** on Windows without adding a bot.

## Prerequisites
1. Install **VB-CABLE Virtual Audio Device** (`VBCABLE_Driver_Pack43.zip` from `vb-audio.com`) as Administrator and reboot once.
2. Open [VeyraTalk](https://veyratalk.com/) (includes 3,000 free monthly credits, no credit card required).

## Audio Routing Overview
- **VeyraTalk Mic Input:** Your physical headset/desk microphone.
- **VeyraTalk Translated Speech Output:** `CABLE Input (VB-Audio Virtual Cable)`.
- **Meeting App Microphone:** `CABLE Output (VB-Audio Virtual Cable)`.
- **Meeting App Speaker:** Your physical headphones (use headphones to avoid echo loop).

## Step-by-Step in Google Meet / Zoom / Teams / VooV
1. In VeyraTalk, pick **Your spoken language** and **Target client language**.
2. Set VeyraTalk's output device to `CABLE Input (VB-Audio Virtual Cable)`.
3. In your meeting app's **Audio Settings**, choose `CABLE Output (VB-Audio Virtual Cable)` as your **Microphone**.
4. Keep your headphones selected as **Speaker** in both Windows and the meeting app, and enable VeyraTalk's **Floating Bilingual Captions** window (`Always-on-top`) to read translated replies from guests in real time.

## Troubleshooting Common Issues
- **No sound heard by guests:** Verify your meeting app microphone isn't muted and `CABLE Input` isn't muted in Windows Sound Mixer.
- **Echo in the call:** Always wear headphones so your physical microphone doesn't pick up translated speech from speakers.

Full visual guide: [Virtual Microphone Setup Guide on VeyraTalk](https://veyratalk.com/guides/virtual-microphone-vb-cable-setup)
