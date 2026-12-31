# Omega-switch Repository Rules
- This repository is a multi-layer offline-first system, NOT an HTML-only project.
- Layers: (1) Android/Kotlin APK shell, (2) standalone HTML fallback UI, (3) scoped Drive/rclone mirror & InfoConnected doorway, (4) Transmute Suite module integration.
- Never embed secrets, private keys, passphrases, or direct pass1/pass2/seam reassembly logic inside HTML or LLM tool payloads.
- Treat LLM integrations as untrusted callers behind explicit APK/bridge allow-lists.