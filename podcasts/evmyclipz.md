# Podcast Proposals: Rohan (evmyclipz)

Two podcasts for Lab 1: one on squeezing large models onto small chips (quantization, edge AI) and one on machine learning in quantitative finance. One has free caption files. The other is mostly audio only, so it would be a Whisper job. Episode counts, hours and transcript formats were checked on 2026-12-04 against each show's RSS feed (`<item>` count, summed `itunes:duration`, and `podcast:transcript` tags).

## 1. Practical AI (Changelog)

- **Link:** https://changelog.com/practicalai (RSS: https://changelog.com/practicalai/feed)
- **Why search its transcripts:** It's a hands-on, engineer-oriented show. It has a dedicated quantization episode, "AI Street Cred in 4 Bits or Less: How to Talk Quantization at a Holiday Party", plus "AI at the Edge is a different operating environment", "Rise of the AI PC & local LLMs", "Optimizing for efficiency with IBM's Granite" and "AI in the majority world and model distillation." Example questions: "What do guests say you lose going from 8-bit to 4-bit?" "What hardware do they recommend for running local LLMs?"
- **Transcript source and format:** Free text, two sources:
  - GitHub repo [thechangelog/transcripts](https://github.com/thechangelog/transcripts/tree/master/practicalai): Markdown per episode for episodes #1–#300 (299 files; #268 is missing). Speaker-labeled text, no timestamps.
  - The RSS feed has `podcast:transcript` tags with **`.vtt`**, `.srt`, JSON and plain text for the 79 newest episodes (#305–#383). These have timestamps.
- **Episode count:** 385 items in the RSS feed (2018–present), about 298 hours. That's episodes #1–#383 plus 2 unnumbered trailers ("Welcome to Practical AI" and "Technology as a force for good"), so the latest episode number is #383 but the feed has 385 items.
- **Coverage:** 378 of 385 items have a free transcript (299 from GitHub + 79 from the feed). Only **7** have neither: #268, #301–#304, and the 2 trailers.
- **Whisper cost:** Just those 7 items, about 4 hours of audio, or roughly 15 minutes of Whisper at ~17×. We could also skip them.

## 2. Flirting with Models (Corey Hoffstein, Newfound Research)

- **Link:** https://www.flirtingwithmodels.com/ (RSS: https://feeds.captivate.fm/flirting-with-models/)
- **Why search its transcripts:** It's one of the most technical quant interview shows, with long-form conversations with practitioners. ML episodes include "Machine learning isn't the edge; it enhances the edge you've developed", "Formulating the machine learning problem…" (S1E7), "Complex Feature Engineering at Two Sigma" (Ben Wellington), "Crowd-Sourced Alpha with Numerai" (Richard Craib) and "Mining Unstructured Data" (Kai Wu). Example question: "How do guests frame ML overfitting vs. classic factor-model overfitting?"
- **Transcript source and format:** Mostly **audio only**, so we'd have to transcribe it ourselves. Only 9 of 128 episodes have HTML transcripts linked in RSS.
- **How we'd get transcripts:** The RSS feed links every episode's MP3 (`episodes.captivate.fm/episode/<id>.mp3`). Spotify's copy is DRM-locked, so we'd use the feed instead. We'd download the MP3s and run them through Whisper locally (e.g. openai-whisper, whisper.cpp or mlx-whisper), which outputs `.vtt`/`.srt` with timestamps. Which Whisper version and model size to use is a Lab 1 decision.
- **Episode count:** 128 items in the RSS feed (2018–present), about 128 hours.
- **Whisper cost:** About 7.5 h for the whole archive at 17×, one overnight run.

## Fit for Lab 1

- **Practical AI** brings 385 episodes, 378 of them with free transcripts (Markdown on GitHub plus `.vtt` in the feed), so it costs almost nothing to add.
- **Flirting with Models** brings ~128 audio-only episodes (~128 hours). At ~17× realtime that's about 7.5 hours of Whisper, one overnight run.
- Together that's 500+ episodes, covering both the caption-file and the audio-only kinds the lab asks for.
