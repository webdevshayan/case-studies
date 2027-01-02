<!-- DRAFT — Show HN, not published. HOLD: do not submit until gork signing-key rotation (issue #51) is finished and a clean release is out. -->

# Show HN: Gork — an open-source personal AI OS for Android, with your keys and your data

Gork is a personal AI system that runs on your Android phone: a Flutter app plus a small daemon that keeps a local mind (memory, tools, routines) on hardware you control.

The design constraint that shaped everything: hosted AI assistants hold your context on someone else's server. Gork inverts that. Your API keys live in the Android keystore, the mind (chat history, notes, memory) lives where you point it — self-hosted on your own VPS or a local server — and nothing is mirrored to a hosted backend by default. Bring your own model keys; the app is the shell.

What works today: chat as the primary surface, Google login against your own server, reply notifications, settings and preferences, pinned app signing so sideloaded updates install cleanly, and realtime install-permission probing. The daemon exposes a small API so other tools on your network can read from the same mind.

It is MIT-licensed, ~6 months of development, and the test suite runs before every merge. Two things we got wrong along the way, fixed publicly: release signing material was accidentally committed early on (disclosed in SECURITY.md, rotation in progress), and a few agent-written commits slipped into history under inconsistent author names. Both are documented rather than hidden.

- Code: <https://github.com/webdevshayan/gork>
- SECURITY.md covers the signing-key incident and what remains: <https://github.com/webdevshayan/gork/blob/main/SECURITY.md>

Looking for feedback on the data model (the mind schema) and on whether the BYOK setup flow is understandable without docs. Roast it.
