# Awesome-Video-Media-SDK

## Top Video Media SDK Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Real-Time Video SDKs, WebRTC SFUs/MCUs, Low-Latency Streaming, Media Pipelines & Programmable Video*  

**Last updated: January 2027**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Video Media SDKs**. These tools enable developers to embed ultra-low-latency live video conferencing, interactive broadcasting, screen sharing, spatial audio, simulcast/SVC adaptive bitrates, and real-time media processing into web, mobile, desktop, and AI applications.



**Examples** include Twilio Video Media SDK, Agora, Daily.co, LiveKit, 100ms, Vonage Video API, Zoom Video SDK, Dyte, Mux, and Dolby.io (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted WebRTC Selective Forwarding Units (SFUs), cross-platform client SDKs, C/Rust/Go multimedia pipelines, and low-latency streaming engines — ideal for real-time communications engineers, video architects, and developers building custom video platforms.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## Sector Overview & Market Dynamics

The global Video Media SDK and real-time video CPaaS market is estimated at **$15B–$20B+** in 2026–2027, driven by telehealth, interactive live streaming, remote collaboration, and multimodal AI video agents. The sector is **moderately fragmented**: hyperscalers and enterprise CPaaS incumbents (AWS, Zoom, Twilio, Vonage) hold significant enterprise share, while specialized WebRTC and AI-native infrastructure providers (LiveKit, Agora, Daily.co, Mux, 100ms) compete aggressively on sub-second latency, developer ergonomics, and usage-based pricing.

## SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon Chime SDK](https://amazon.com)** | AWS-managed real-time communications SDK for WebRTC video, audio, screen share, and PSTN calling. | $0.0017/attendee-min (audio) + video tiers | AWS Free Tier sandbox credits (pay-as-you-go for production) | $100B+ AWS ARR (~$2T+ market cap) |
| **[Dyte (Cloudflare)](https://dyte.io)** | Modular live video and voice SDK (now Cloudflare RealtimeKit) with customizable UI kits, plugins, and livestreaming. | $0.004/user-min ($0.001/audio-min) | 10,000 free participant-mins/mo | $1.6B+ Cloudflare ARR (~$35B+ market cap) |
| **[Zoom Video SDK](https://zoom.us)** | Customizable developer SDK exposing Zoom's raw audio/video streams, HD rendering, and virtual background engine. | Universal Credits (~$100/mo add-ons) | 20 free Universal Credits/mo on Zoom Build | $4.6B+ rev (~$20B+ market cap) |
| **[Twilio Video Media SDK](https://twilio.com)** | Programmable real-time video SDKs for JS, iOS, and Android with WebRTC room management and network quality APIs. | $0.004/participant-min | Promotional trial credits on sign-up (no permanent free tier) | $4.4B+ rev (~$18B+ market cap) |
| **[Dolby.io](https://dolby.io)** | Real-time streaming and communications SDK featuring sub-second WebRTC delivery (Millicast) and spatial audio. | $0.0045+/participant-min | $50 starting credit (no CC) + 50 GB/mo streaming bandwidth | $1.3B+ rev (~$7B+ market cap) |
| **[Vonage Video API](https://vonage.com)** | Enterprise WebRTC platform supporting multiparty video sessions, cloud compositing/archiving, and SIP interconnect. | $0.0041/participant-min | 100,000 free mins one-time trial (75k video + 25k add-ons) | $1.4B+ rev ($6.2B Ericsson acquisition) |
| **[Agora](https://agora.io)** | Global real-time engagement (RTE) video SDK powered by SD-RTN for ultra-low-latency interactive video and broadcasting. | $3.99/1k HD video mins ($0.99/1k audio) | 10,000 free mins/mo | ~$130M rev (~$400M+ market cap) |
| **[Mux](https://mux.com)** | Developer-first video infrastructure for low-latency live streaming, instant on-demand encoding, and QoE analytics. | $0.001/delivered-min (+ encoding/storage) | 100,000 free delivered mins/mo (up to 10 stored assets) | ~$380M+ valuation (Series D) |
| **[LiveKit Cloud](https://livekit.io)** | Managed global WebRTC mesh infrastructure delivering sub-100ms video, simulcast, and multimodal AI agent integration. | $50/mo (Ship plan) or ~$0.01/agent-min | 1,000 agent session mins/mo + $2.50 inference credits | ~$345M valuation (Series B) |
| **[Stream Video SDK](https://getstream.io)** | Edge-accelerated real-time video calling and livestreaming SDKs for React, Flutter, iOS, and Android. | $0.75/1k SD mins ($1.50/1k HD mins) | $100/mo in free usage credits (no CC required) | ~$150M+ est. valuation ($58M+ raised) |
| **[Daily.co](https://daily.co)** | Developer-friendly WebRTC video and audio APIs with prebuilt UI components, cloud recording, and transcription. | $0.004/participant-min | 10,000 free participant-mins/mo (no CC required) | ~$150M+ est. valuation ($40M+ raised) |
| **[100ms](https://100ms.live)** | Live video and audio conferencing SDK featuring role-based track permissions, HLS fallback, and mobile/web toolkits. | $0.004/participant-min | 10,000 video mins/mo + 10,000 HLS viewer mins/mo | ~$100M+ est. valuation ($24M+ raised) |



## Open-Source GitHub Projects



- **[LiveKit Server & Client SDKs](https://github.com)**  

  Modern, end-to-end open-source WebRTC stack written in Go with official SDKs for JavaScript, Swift, Kotlin, Flutter, React, Unity, Rust, and Python.



- **[mediasoup](https://github.com)**  

  Cutting-edge C++ and Node.js/Rust WebRTC SFU library designed for building scalable, multi-party video conferencing and live broadcasting backends.



- **[Janus WebRTC Server](https://github.com)**  

  General-purpose, modular open-source WebRTC server written in C with plugins for video rooms, SFU/MCU mixing, SIP gateways, and RTSP streaming.



- **[Pion WebRTC](https://github.com)**  

  Pure Go implementation of the WebRTC API widely used for building custom video media servers, edge gateways, and real-time AI video pipelines.



- **[Jitsi Videobridge & lib-jitsi-meet](https://github.com)**  

  Battle-tested open-source WebRTC SFU and JavaScript media SDK powering high-scale multiparty video conferencing with simulcast and bandwidth estimation.



- **[GStreamer](https://github.com)**  

  Industry-standard open-source multimedia framework for constructing complex real-time video capture, transcoding, WebRTC (`webrtcbin`), and streaming pipelines.



- **[FFmpeg](https://github.com)**  

  Foundational open-source audio/video processing suite (`libavcodec`, `libavformat`, `libavfilter`) powering encoding, decoding, and streaming across almost all media SDKs.



- **[MediaMTX (formerly rtsp-simple-server)](https://github.com)**  

  Zero-dependency, ready-to-use real-time media server and proxy supporting WebRTC (WHIP/WHEP), RTSP, RTMP, HLS, and SRT ingestion and playback.



- **[SRS (Simple Realtime Server)](https://github.com)**  

  High-efficiency open-source real-time video server supporting WebRTC, RTMP, HLS, SRT, and GB28181 for ultra-low-latency live streaming.



- **[OvenMediaEngine](https://github.com)**  

  Sub-second latency open-source streaming server ingesting RTMP/SRT/WebRTC and delivering via WebRTC (WHEP) and Low-Latency HLS (LL-HLS).



- **[Ant Media Server (Community Edition)](https://github.com)**  

  Open-source real-time streaming engine supporting adaptive WebRTC publishing and playback alongside RTMP and HLS workflows.



- **[Kurento Media Server](https://github.com)**  

  Open-source WebRTC media server providing built-in computer vision filters, augmented reality overlays, group communications, and media recording.



- **[Galene](https://github.com)**  

  Lightweight, easy-to-deploy open-source videoconferencing server (SFU) written in Go with built-in simulcast, recording, and low resource overhead.



- **[MiroTalk SFU](https://github.com)**  

  Open-source WebRTC real-time video conferencing platform built atop `mediasoup` with multi-camera, screen sharing, and turnkey deployment.



- **[libdatachannel](https://github.com)**  

  Standalone, lightweight C/C++ implementation of WebRTC Data Channels, WebRTC Media Transport (SRTP), and WebSockets for embedded and native apps.



- **[str0m](https://github.com)**  

  Sans-I/O WebRTC implementation written in pure Rust designed for deterministic, high-performance custom video media servers and clients.



- **[aiortc](https://github.com)**  

  Python library for WebRTC and ORTC built on `asyncio` and `PyAV`, ideal for connecting real-time video streams directly to Python AI/ML vision models.



- **[Flutter-WebRTC](https://github.com)**  

  Cross-platform open-source WebRTC plugin enabling native hardware-accelerated video calling across Android, iOS, macOS, Windows, Linux, and Web.



- **[React-Native-WebRTC](https://github.com)**  

  Open-source WebRTC module bringing standardized `RTCPeerConnection` and `MediaStream` APIs to iOS and Android React Native applications.



- **[OBS Studio (libobs)](https://github.com)**  

  Open-source video recording and live streaming engine featuring `libobs` compositing, hardware encoding, and native WebRTC WHIP output support.



### Additional Strong Open-Source Options



- **[Google libwebrtc](https://googlesource.com)** for the reference C++ WebRTC engine underlying Chromium, Android, and iOS native video SDKs.

- **[WhisperLive / Pipecat](https://github.com)** for pairing real-time WebRTC video/audio streams with multimodal conversational AI agents.

- **[OpenVidu](https://github.com)** for a developer-friendly platform wrapping LiveKit/Kurento with simplified REST APIs and frontend web components.

- **[Broadcast Box](https://github.com)** for a pure-Go WebRTC WHIP/WHEP sub-second live broadcasting server built on Pion.

- **[GPAC / MP4Box](https://github.com)** for open-source multimedia packaging, CMAF/LL-HLS segmentation, and container manipulation.



**Frameworks for building custom systems**: Combine **LiveKit** or **mediasoup** with **GStreamer** (or **Pion WebRTC** + **aiortc**) to build a scalable, sub-second open-source Video Media SDK and real-time streaming platform.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Real-time video and media SDK deployments involving recording, transcription, or biometric video streams must comply with privacy and consent laws (GDPR, HIPAA, BIPA, etc.).
