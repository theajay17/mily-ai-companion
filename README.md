<p align="center"><img src="assets/banner.svg" alt="Mily: your close friend — AI companion — chat, real-time voice calls & memories" width="100%"/></p>
<p align="center"><a href="https://play.google.com/store/apps/details?id=com.chutki.ai"><img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" height="72"/></a></p>
<p align="center"><img src="https://img.shields.io/badge/status-live_on_Google_Play-22c55e?style=flat-square" alt="status"/> <img src="https://img.shields.io/badge/platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android"/> <img src="https://img.shields.io/badge/source-private-555?style=flat-square&logo=github" alt="source private"/> <img src="https://img.shields.io/badge/by-Wushang_Labs-111?style=flat-square" alt="Wushang Labs"/></p>
---

## ✨ Overview

Mily is an AI companion that talks like a close friend — in Hindi, English or Hinglish. Users can chat, send voice notes, and **call Mily in real time**: a low-latency, full-duplex voice conversation where you can interrupt her mid-sentence, just like a real phone call. Mily remembers what matters to you across chats and calls.

## 🚀 Features

<table>
<tr>
<td width="50%" valign="top"><h3>💬 Natural chat</h3>Casual everyday conversation in Hindi, English or Hinglish</td>
<td width="50%" valign="top"><h3>📞 Real-time AI voice calls</h3>Full-duplex speech-to-speech over WebRTC with natural barge-in</td>
</tr>
<tr>
<td width="50%" valign="top"><h3>🎙️ Voice notes</h3>Send audio messages instead of typing</td>
<td width="50%" valign="top"><h3>🧠 Long-term memory</h3>Remembers facts and context across chats and calls</td>
</tr>
<tr>
<td width="50%" valign="top"><h3>🎭 8 moods</h3>Friendly, Playful, Caring, Funny, Calm, Excited, Sassy, Sensitive</td>
<td width="50%" valign="top"><h3>🎮 Mini-games & surprises</h3>Interactive moments inside the chat</td>
</tr>
<tr>
<td width="50%" valign="top"><h3>🖼️ Media reactions</h3>Share photos, reels and memes and get reactions</td>
<td width="50%" valign="top"><h3>💎 Premium subscription</h3>Unlimited chats, moods and voice via Google Play billing</td>
</tr>
</table>

## 📱 Screenshots

<p align="center">
  <img src="https://play-lh.googleusercontent.com/p9YBoRvX1rjZ34TC-oajy4WaJaHTOF2aQKxPsNnLJ9UNPHrbHM5pVmEnkSXx3-As71XhteyXzmrE92B6GPs=w400" width="200" alt="Mily: your close friend screenshot 1"/>
  <img src="https://play-lh.googleusercontent.com/-ZQqf7oqh14fe6G4Mx8keviz9szmC0BgXhOonvKvTYb090WAZwjyGaKDbir3swIUH2mELHrzUvn2hLsDHmqJ=w400" width="200" alt="Mily: your close friend screenshot 2"/>
  <img src="https://play-lh.googleusercontent.com/Av_SaCVdPoZlOvImEMB4eQndsl_0KRaATxRoFhBQWYYKcbIY8drsbsZ8ze8FK2k9D9LSk-bCjGSFUDsfyBywoA=w400" width="200" alt="Mily: your close friend screenshot 3"/>
  <br/>
  <img src="https://play-lh.googleusercontent.com/2y1GW0kPg7VX8Iz_noQuZVD0BkkMoOfo0v34MSAzX99eQ-xLlgRsdVxn9af8kdQAYrB4cTdwWKY6DtcArKLPOw=w400" width="200" alt="Mily: your close friend screenshot 4"/>
  <img src="https://play-lh.googleusercontent.com/W2XHolnVhkQebyh97nG41aS7kwdQpPl3HUvBeX6YhMQXPJosmsVhVNZq38VPZkA-kYAGkusgtUq_qhxAVhJovw=w400" width="200" alt="Mily: your close friend screenshot 5"/>
  <img src="https://play-lh.googleusercontent.com/HB-74vSL_J4n5JZx7APfunZ6FPik4xrRPWqXduQ28rhYYl2EEYO9vukgFVcDPea4SJ3B9Q_w4wSu6C32l4zbVw=w400" width="200" alt="Mily: your close friend screenshot 6"/>
</p>

## 🧱 Tech stack

<p>
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter"/>
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/LiveKit-1F1F1F?style=for-the-badge" alt="LiveKit"/>
  <img src="https://img.shields.io/badge/Gemini_Live-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini Live"/>
  <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase"/>
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase"/>
  <img src="https://img.shields.io/badge/RevenueCat-F25A5A?style=for-the-badge" alt="RevenueCat"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/Railway-0B0D0E?style=for-the-badge&logo=railway&logoColor=white" alt="Railway"/>
</p>

## 🏗️ Architecture

<p align="center"><img src="assets/architecture.svg" alt="Mily: your close friend architecture diagram" width="100%"/></p>

## 🔍 Engineering highlights

- Designed the end-to-end **real-time voice pipeline**: token exchange → WebRTC room → AI agent auto-dispatch → speech-to-speech model
- Built and benchmarked multiple voice stacks (Gemini Live speech-to-speech vs. Deepgram STT → LLM → Cartesia TTS); cut call opening silence from ~13s to ~5s
- Per-user **conversation memory** written through a bounded async queue, with a user opt-out; no raw audio is stored
- Function tools the model can call mid-call (caller-local time, saving facts the user shares)
- Strict language matching and persona prompt engineering for a natural "friend", not an assistant
- Subscriptions with **RevenueCat**, push notifications with FCM, production agent containerised and deployed on Railway

## 🔒 About this repository

This is a **product showcase**. The source code, credentials and signing keys are private. Happy to walk through the architecture and code in an interview — reach out below.

---

<p align="center">
  Designed & built by <a href="https://github.com/theajay17"><b>Ajay Kumar Saw</b></a> · Wushang Labs<br/><br/>
  <a href="https://www.linkedin.com/in/ajay-kumar-saw-775aa832a"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:sawajay303@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://play.google.com/store/apps/dev?id=4822433550844528613"><img src="https://img.shields.io/badge/All_apps-Google_Play-34A853?style=flat-square&logo=googleplay&logoColor=white" alt="Google Play"/></a>
</p>
