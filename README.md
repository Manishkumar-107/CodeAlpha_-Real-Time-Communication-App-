# ✦ Nexus Meet AI

**Real-time video meetings, shared ideas and an AI meeting companion.**

A premium dark-themed browser app with WebRTC video calling, Socket.IO room chat and signalling, screen sharing, shared whiteboard, browser speech captions, downloadable transcript and a Gemini-powered meeting assistant.

## Run locally

1. Install Node.js 20 or newer.
2. In this folder run `npm install`.
3. Copy `.env.example` to `.env` and add your `GEMINI_API_KEY` for AI features.
4. Run `npm start`.
5. Open `http://localhost:3000` in Chrome. Open another browser/device and join the same room to test.

## Features

- Multi-user WebRTC video/audio calls using Socket.IO signalling.
- Screen sharing.
- Live captions using the browser Web Speech API (browser support varies; current transcription is from the local microphone).
- Downloadable meeting transcript.
- Gemini AI assistant for summaries and action items.
- Room chat and shared whiteboard.

## Important demo limitations

- This is a learning/demo starter, not a production-secure service. Room names are not private authentication; add accounts, room access control and rate limiting before public use.
- WebRTC uses public STUN only. Some networks need TURN. Mesh calls are suitable only for small rooms; larger rooms should use an SFU such as LiveKit or mediasoup.
- Ask participants for consent before captions, screen sharing or any recording. This version does not record meetings.
- The AI does not infer actual emotions from faces or voices. It can cautiously describe tone in transcript wording only.
- File-sharing UI and persistent meeting history are future enhancements, not implemented in this starter.

## Stack

Node.js, Express, Socket.IO, WebRTC, Web Speech API, Canvas API, Google Gemini API, HTML/CSS/JavaScript.
