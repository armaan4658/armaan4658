### Hi, I'm Armaan 👋

Senior Software Engineer working on **real-time media**: WebRTC, signaling at scale, and voice/video infrastructure. 4+ years in production with TypeScript and Node.js, and I contribute upstream in **Go** and **Python** to [LiveKit](https://github.com/livekit/livekit), [Pion](https://github.com/pion/webrtc) and [Pipecat](https://github.com/pipecat-ai/pipecat).

📍 India (IST) · 💼 Open to remote roles and freelance work on LiveKit, WebRTC and voice agents · [Portfolio](https://armaan4658.github.io/portfolio-v2/) · [LinkedIn](https://www.linkedin.com/in/armaan-k-68ab3b206/)

---

#### At work

I lead development of a multi-tenant remote proctoring platform: WebRTC video between candidates, proctors and secondary devices, Socket.IO signaling distributed across many server instances, and a browser SDK that embeds in third-party assessment engines.

- Built a custom load-testing harness (socket.io-client + `wrtc`) that simulates **20K concurrent sessions**, without launching 20K browsers
- Traced event-delivery failures across signaling servers, Valkey and MongoDB, and fixed disconnect/reconnect state transitions
- Reused peer connections across monitoring views to cut renegotiation and ICE overhead
- Built server-side processing of iPhone WebRTC streams with FFmpeg, with recordings stored in S3

#### Open source: selected merged PRs

**livekit/livekit** (Go, SFU)
- [#5218](https://github.com/livekit/livekit/pull/5218): publish the upgraded receiver under the dummy receiver's lock (fixes a race)
- [#5126](https://github.com/livekit/livekit/pull/5126): read subscriber track settings under the lock in `applySettings` (fixes a data race)
- [#5334](https://github.com/livekit/livekit/pull/5334): dynacast delivers subscribed-quality changes in the order they're computed
- [#5186](https://github.com/livekit/livekit/pull/5186): answer an ICE restart offer while ICE is still gathering
- [#5182](https://github.com/livekit/livekit/pull/5182): don't count Opus `useinbandfec=0` as FEC in the down track
- [#5138](https://github.com/livekit/livekit/pull/5138): default TURN relays to IPv4 when no bind address is IPv6
- [#5300](https://github.com/livekit/livekit/pull/5300): return 412 for a WHIP trickle with an outdated ETag
- [#5246](https://github.com/livekit/livekit/pull/5246) · [#5196](https://github.com/livekit/livekit/pull/5196) · [#5158](https://github.com/livekit/livekit/pull/5158) · [#5115](https://github.com/livekit/livekit/pull/5115) · [#5304](https://github.com/livekit/livekit/pull/5304): data track lifecycle and permissions, track validation, egress parsing

**pion/webrtc** (Go)
- [#3678](https://github.com/pion/webrtc/pull/3678): keep final stats after `PeerConnection.Close`

**livekit/agents** and **pipecat-ai/pipecat** (Python, voice agents)
- [agents#8988](https://github.com/livekit/agents/pull/8988): raise on an Anthropic tool call that was cut off by `max_tokens`
- [pipecat#6603](https://github.com/pipecat-ai/pipecat/pull/6603): run the LLM for falsy function call results

**livekit/livekit-cli**
- [#1095](https://github.com/livekit/livekit-cli/pull/1095): fix `lk app create` on Windows (TMPDIR for template tasks)

[All my merged PRs →](https://github.com/pulls?q=is%3Apr+author%3Aarmaan4658+is%3Amerged)

---

**Stack:** TypeScript · Node.js (NestJS, Express) · Go · Python · WebRTC (SDP, ICE/STUN/TURN) · Socket.IO · FFmpeg · MongoDB · PostgreSQL · Redis/Valkey · AWS (S3, SQS, Lambda, EC2) · Docker · Angular · React
