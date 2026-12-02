# Polli Field Lens

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

Point your phone camera (or drop any photo) and get an **interactive visual field guide** with clickable feature pins, science & geology breakdowns, follow-up Q&A, and neural audio narration — powered by [Pollinations.ai](https://pollinations.ai) with **Bring Your Own Pollen** (`<polli-connect>`).

![Polli Field Lens Preview](preview.png)

## Features
- **Live Camera Viewfinder & Photo Upload:** Mobile-ready rear camera shutter (`getUserMedia`) + file upload + 3 built-in interactive field samples (Geology Outcrop, Monstera Botany, Gothic Architecture).
- **Interactive Pinned Callouts:** Pollinations vision models (`openai/gpt-5.4-mini`, `openai/gpt-5.4-nano`, `openai/gpt-6-sol`) identify what you see and drop numbered clickable pins onto visible details in your photo.
- **5 Specialist Lenses:** Switch between *Auto Explorer*, *Geology*, *Botany*, *Architecture*, and *Tech & Science*.
- **Neural Audio Field Guide:** Listen to spoken explanations via `openai/tts-1` while exploring outdoors.
- **Follow-Up Q&A & Local Field Journal:** Ask follow-up questions about the exact photo and save discoveries locally.
- **Pollinations Pay (`<polli-connect>`):** Users sign in with Pollinations and spend from their own balance — no raw API keys hardcoded or pasted.

## Live App
- Play / try live now: **https://oberoiraz-svg.github.io/polli-field-lens/**

## Local Usage
Open `index.html` in any modern browser (or serve with `python -m http.server 8080`).

## License
MIT
