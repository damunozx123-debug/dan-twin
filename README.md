# DAN Twin & Vexa

**One place to ask what happened on your network, check an Android build and hear the answer.** DAN Twin is the local-first assistant interface for DAN-OS. Vexa is its conversational character.

[Try the offline demo](#try-the-offline-demo) · [Find a first task](#build-with-me) · [Contribution guide](CONTRIBUTING.md)

> **You** — Is PocketScope ready?  
> **Vexa** — The build passed. Device verification is still pending.

That distinction matters when the phone is unplugged. A laptop can build an app without proving it launches on a handset. The example above uses fictional data.

## Try the offline demo

[Download demo.html](https://github.com/damunozx123-debug/dan-twin/raw/refs/heads/main/demo.html) and open it in a browser. If GitHub shows source, use **Download raw file**. No installation, model, API key or phone required.

Choose one of four prompts. Follow the request path under the reply, then switch on **Simulate an unavailable service**. The result changes to **Unavailable** instead of reusing a previous answer.

This public repository contains the interactive simulation and contribution materials. The working prototype is in private development. The demo makes no live calls and does not include the voice engine, personal media or an APK.

## How the apps fit together

```mermaid
flowchart TD
  U["DAN Twin · text and voice"] --> V["Vexa"]
  V --> L["Ollama · local chat"]
  V --> D["DAN-OS Control Deck"]
  V --> N["Net Intel · saved results"]
  V --> A["Android job queue"]
  D --> P["PocketScope · readiness"]
  A --> B["Build, test or launch"]
```

The following paths are present in the development code. End-to-end operation depends on the installed services, permissions and connected hardware.

| Ask or do | What the prototype connects to |
| --- | --- |
| Talk to Vexa | Local model discovery and generation through Ollama, with a busy check before generation. |
| Set up a speaking portrait | Photo and voice reference controls, voice testing and a calibrated 2D mouth animation timed to audio playback. |
| Check the workstation | DAN-OS Control Deck lists apps. Service checks report which components are running. |
| Review PocketScope | Read the build and device verification state, review scope configuration and summarise audit outcomes. A status check grants no testing permission. |
| Check connection quality | Net Intel reads saved latency, loss, score and incident information. |
| Start an Android job | Vexa routes build, test and launch requests to a worker and checks for an active job before submitting another. |

**Android targets** include PocketScope, Net Intel, [DAN Terminal](https://github.com/damunozx123-debug/dan-terminal), [Vehicle Forge X](https://github.com/damunozx123-debug/vehicle-forge-x), PatternX and GPU WattLab. Job routing is separate from controlling features inside each app.

**Next steps** include a live 3D avatar, guided phone pairing and automatic model selection by hardware. These are development goals.

## Build with me

I’m looking for co-developers who want to own a feature over time, plus contributors who can test a single change. These tasks work entirely with public files and synthetic data.

| Area | First contribution |
| --- | --- |
| Web accessibility | [Add arrow-key navigation to the demo](https://github.com/damunozx123-debug/dan-twin/issues/3) |
| Python and Android tooling | [Simulate job states and test duplicate submissions](https://github.com/damunozx123-debug/dan-twin/issues/2) |
| Audio and animation | [Measure playback timing with a generated tone](https://github.com/damunozx123-debug/dan-twin/issues/1) |

Comment on a task with your platform and the first test you would run. If you want to co-develop the wider system, mention the component you’d like to maintain and share a public work sample. [Read the guide](CONTRIBUTING.md) before opening a pull request.
