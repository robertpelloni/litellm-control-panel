# litellm-control-panel

A Windows system-tray LiteLLM control panel widget:

- Periodically queries the major free-model inference providers
- Latency/speed-tests the free models, ranks them by capability (size-weighted, >=100B only), then by speed
- Lets you pick from the top 10 (or auto-picks) to switch the Windows LiteLLM config in realtime
- Starts on startup

## Origin

- Platform: Gemini
- Session: 2026-05-27 — "I want to build a litellm control panel widget for windows that sits in the system tray…"
- Found by mining Robert's exported AI sessions for project ideas that had no GitHub repo yet. The originating session contains a full spec.

## Status

Exploratory stub created Dec 10, 2026 from session mining. Code exists locally on Robert's machine in the folders `litellm_control_panel` and `litellm_control_panel_new`; it has not been uploaded to this repo yet.
