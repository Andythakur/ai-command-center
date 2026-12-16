<img src="assets/banner.png" alt="AI Command Center" width="100%" />

# AI Command Center

**One live, locked control room for every AI agent on a self-hosted server.**

AI Command Center is a native Windows app that watches the AI agents running on a business server: a coding agent, a staff chatbot, an image AI and a backend assistant. It shows what each one is doing in real time, with real figures, behind its own lock.

> **Showcase page.** The source code is private because the app runs on a live business server.

## Highlights

- **Lock screen.** Opens only with its own password and stays unlocked until the owner locks it again.
- **Live stats for every agent.** One panel for status, load and activity across all agents, plus a layers view.
- **Usage statistics.** Who uses the business software, from which computer and for how long: minute-by-minute charts for the last hour, alerts and the most-used screens.
- **A 3D core that tells the truth.** The hologram core moves only when the real numbers change. There are no looping or decorative animations.
- **Expand into a world.** The core opens into a full-screen virtual environment where new AI characters can be added over time (in progress).
- **Chat with Anna.** A voice assistant behind its own 4-digit PIN on a sci-fi keypad. It runs on a local vision-language model (qwen3-vl 8B) with on-device speech in and out, and it can see through the camera. It is read-only by design.
- **A real desktop app.** Runs as a borderless full-screen Windows app on WebView2, with its own icon and Start menu entry. It starts at sign-in and balances its load on the graphics card.
- **Private by design.** Reachable only on the server and the local network, never from the internet.

## Agents it supervises

| Agent | What it does | Shown in the panel |
|---|---|---|
| Kavach | Personal AI coding agent ([showcase](https://github.com/Andythakur/kavach-ai-agent)) | Read-only status |
| Staff chatbot | Answers staff questions across every module of the business software, read-only | Live activity |
| Image AI "Anna" | Design and image generation ([Anna Design Studio](https://github.com/Andythakur/anna-design-studio)) | Jobs and GPU use |
| Backend assistant | Learns the business's wording and feeds the control panel accurate stats | Live activity |

## Architecture

```mermaid
flowchart LR
    subgraph Server["Self-hosted Windows server"]
        A1[Kavach coding agent]
        A2[Staff chatbot]
        A3[Image AI - Anna]
        A4[Backend assistant]
        S[(Usage and agent stats)]
        L[Local models via Ollama]
        V[On-device speech in and out]
    end
    A1 --> S
    A2 --> S
    A3 --> S
    A4 --> S
    S --> P[AI Command Center<br/>WebView2 desktop app]
    L --> C[Chat with Anna]
    V --> C
    C --> P
    U[Owner on the server or<br/>the local network] -->|password, then PIN| P
```

## Tech

| Layer | Choice |
|---|---|
| Desktop shell | Microsoft Edge WebView2, as a native full-screen Windows app |
| Backend | Node.js |
| AI | Local models through Ollama (qwen3-vl 8B for Chat with Anna) |
| Voice | On-device speech-to-text and text-to-speech; no cloud audio |
| Visuals | Real-time 3D core driven by live figures |
| Hosting | Starts with the server and recovers after a restart or power cut |

## Status

Running on a private server since November 2026. Next: Kavach's full stats in the panel, and more characters in the expanded world.

---

<sub>Designed and built by <b>Anmol Thakur</b>, with AI coding agents. © 2026, all rights reserved.</sub>
