# The Master Architecture: Remote-First Workspace & "Right-Hand" Assistant

This evolution of the architecture transforms your 5-node cluster from just a remote development environment into a fully automated, voice-controlled, context-aware AI ecosystem.

## Goal
Establish a 5-node swarm connected via Tailscale. The cluster is managed autonomously by a persistent, locally-running "Right-Hand" Assistant with full MCP access. You can speak to it via natural voice, and locally-running LLMs will execute infrastructure commands, draft code, and monitor your ecosystem without relying on paid external APIs for core functions.

---

## 1. Node Distribution Architecture (5-Node Swarm)

### Node 0: Windows Desktop (The Agent Command Center)
**IP:** `192.168.86.38`
**Role:** Thin-client UI. No bloated dev tools.
- Operating Antigravity IDE and Trae AI IDE.
- Docker CLI contexts mapped cleanly over Tailscale.
- D Drive utilized strictly for local staging, large dataset ingestion, and high-speed offline caches.
- Voice UI endpoint: Connects your microphone directly to your Voice Assistant backend.

### Node 1: Primary Server (`ai1`) - Orchestration, Memory & MCP Hub
**IP:** `192.168.86.56`
- **Main Coolify Orchestrator:** Manages the other 4 nodes.
- **The Brain (MCP Router):** Hosts the global tool registry.
- **Assistant Memory Bank:** Houses the Vector Databases (ChromaDB/Qdrant) logging all your instructions, codebase history, and personal team workflows (`AGENT_WORKFLOW_STANDARD.md`).

### Node 2: Database & Worker Node (`linux-home`)
**IP:** `192.168.86.51`
- Heavy Storage (1.7TB database mounts).
- Production relational databases.

### Node 3: LLM Inference Node (`ai2`)
**IP:** `192.168.86.47`
- Runs the core logic LLMs (e.g. your local coding Qwen or Llama models) completely offline for continuous looping and agent supervision.

### Node 4: The Voice & Utility Node (Dell Inspiron Laptop)
**Role:** Always-On Webhook & Voice Listener Server
- This headless laptop is perfectly suited for handling external webhooks, running your persistent n8n automation workflows, and running your Speech-to-Text (Whisper) / Text-to-Speech (TTS) pipelines. 
- Keeping the voice processing here ensures that if `ai1` and `ai2` are maxed out processing a complex code build, your Assistant can still reliably hear you and respond smoothly.

---

## 2. The Persistent "Right-Hand" Assistant

To achieve an evolving, persistent assistant without external API reliance, we will structure it like this:

### Local Compute Pipeline
1. **Hearing you:** Microphone on Node 0 (Windows) streams audio to Node 4 (Dell Laptop).
2. **Understanding:** Node 4 converts it to text (using your local Whisper models or HF fallback).
3. **Reasoning:** Text is passed to Node 3 (`ai2`) running a heavy local coding model.
4. **Context & Execution:** The reasoning model reaches out to Node 1 (`ai1`), searches its memory via RAG, and uses the central MCP Router to execute a Docker command or read a file.
5. **Speaking:** The response is sent back to Node 4 (Dell) to generate a TTS reply sent to your Windows speakers.

### Fallback to Advanced APIs
The Assistant will only fall back to expensive HuggingFace APIs, Runpod serverless pods, or GCP endpoints when it determines a task is too intense for local limits (e.g. massive Face Swaps, LoRA training, or generating a 4K video). Your cloud endpoints will essentially act as external "Contractors" hired by your local Assistant when needed.

## Execution Sequence

1. **Format Windows.**
2. **Re-link Tailscale across all 5 endpoints.**
3. **Link native Docker Contexts** from Node 0 to the rest of the Swarm.
4. **Set up the `uv` Python foundation on the nodes.**
5. **Deploy the Memory & MCP Router** to `ai1`.
6. **Bridge the Voice and Local LLMs** to awaken the Right-Hand Assistant.
