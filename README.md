# 🦉 NightOwl

**A local AI that lives on your computer — chat and pictures, no account, no cloud required.**

NightOwl is an open-source AI assistant built for ordinary laptops. The brain, the memory, and the decisions stay on your machine. It can't be taken away by a usage limit, a subscription change, or somebody else's server going down. If you *want* extra muscle, an optional hybrid mode can reach out to an online model for heavy lifting and bring the answer home — off by default, your key, your call.

> **Adults only (18+).** No exceptions, no settings toggle. Illegal content is blocked, full stop.

---

## Honest status — December 26, 2026

We're building this in the open, messy middle included. Here's exactly where it stands:

- **Build 7** (mid-December) installed and worked on a 4 GB laptop: chat was fine, pictures were slow, quality decent.
- **Build 8** tried to make pictures faster and went *backwards* on that same laptop. We said so and kept going.
- **Build 9** answered, but slowly — a weather question took over two minutes, and a picture sat for nine minutes with nothing visibly happening. That test gave us our best idea: show the picture actually forming.
- **Builds 10–12** added that raw picture-forming window, upload-and-edit, and a leaner brain for low-RAM machines — and then failed or hung on the same 4 GB test laptop. Chat wouldn't answer even "hello" reliably, and build 12 errored during install. That's on us; it was a regression and we owned it.
- **Build 13** is the current build. The installer was rebuilt to close a wedged old copy cleanly instead of erroring, and the code passes its local test suite (14/14 on the newest tests, full regression suite green). **Straight talk: build 13 has not yet been proven installing and chatting on a real Windows laptop.** That's the test happening right now. We won't claim it works until it does, on hardware, in front of us.

If that kind of honesty is your thing, you're in the right repo. If you want a finished product today, come back in a few builds — or help us get there faster.

## What it does (current build)

- **Local chat** — a small language model running entirely on your machine. On low-RAM machines (under 8 GB) it uses a lean 1.5B brain so it can actually answer instead of swapping itself to death; bigger machines get the smarter brain.
- **Local pictures** — text-to-image on your own hardware, with a **raw live preview**: you watch the image form step by step, as raw as it looks — no hourglass, no fake progress bar.
- **Upload-and-edit** — drop in a picture, say what to change, pick "a little / some / a lot." Your original is never overwritten.
- **Fast-picture mode** — an 8-step distilled helper for low-RAM machines, with plain fallback if it's missing.
- **Show-thinking / see-my-typing toggles** — optional, always visible, partial typing stays in memory only and is never saved or logged.
- **Hybrid cloud toggle (off by default)** — bring your own key for an OpenAI-compatible endpoint; the local brain stays in charge, pictures always stay local, and it falls back to local if the cloud doesn't answer. Your key lives only in your local settings file.
- **Plain-words errors** — when something goes wrong it says what happened in English, not error codes.

## Hardware target

- **Designed for:** 8–16 GB RAM laptops with integrated graphics. No gaming GPU required.
- **Low-RAM mode:** under 8 GB gets the lean brain, shorter context, and brain-swapping (chat brain steps aside while a picture renders). Our own test laptop has **4 GB** — below the target on purpose. If it runs there, it runs almost anywhere. Right now, that's exactly what we're still proving.
- First run downloads the brains (about 1 GB for the lean chat brain; picture brain is larger). After that, it works offline.

## Roadmap

1. **Prove build 13** — clean install + reliable chat on the 4 GB test laptop. Nothing else matters until this is true.
2. **Speed** — faster first answers and pictures on low RAM without losing quality.
3. **Voice** — talk to it, and it talks back.
4. **Sticky memory** — it remembers you between sessions, stored locally, yours to inspect and delete.
5. **Agent window** — one agent you talk to, helper agents underneath, and a visible window showing what they're doing for you. Approval gates before it spends, sends, or deletes anything.
6. **Install polish** — one-click, no terminal windows, no surprises.

## Follow along / contribute

This is an infancy-stage project: it may not be smart yet, and that's the point of building it in public. Watch the repo to follow each build — including the ones that go backwards, with the diagnosis posted plainly. Issues, test reports from real hardware (especially low-RAM laptops), and pull requests are welcome. Tell us your RAM, your OS, and exactly what happened; "it hung on hello after 30 seconds" helps more than "it's broken."

Be kind to the owl. It's learning, and so are we.

## License

NightOwl is intended to be released under the **AGPL** — free to use, study, share, and improve, with improvements shared back. Final license file and name/trademark terms land with the first public release; until then, all rights reserved by the authors and this page is a preview of work in progress.

---

*Built by Mark & Mia. Local heart, cloud muscle only when you choose it. 🦉*