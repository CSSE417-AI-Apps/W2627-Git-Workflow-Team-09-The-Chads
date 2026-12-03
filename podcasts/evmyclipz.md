# Podcast Proposals: Rohan (evmyclipz)

Two podcasts for Lab 1: one on squeezing large models onto small chips (quantization, edge AI) and one on machine learning in quantitative finance. One has free caption files. The other is mostly audio only, so it would be a Whisper job. Episode counts, hours and transcript formats were checked on 2026-12-03 against each show's RSS feed (`<item>` count, summed `itunes:duration`, and `podcast:transcript` tags).

## 1. Practical AI (Changelog)

- **Link:** https://changelog.com/practicalai (RSS: https://changelog.com/practicalai/feed)
- **Why search its transcripts:** It's a hands-on, engineer-oriented show. It has a dedicated quantization episode, "AI Street Cred in 4 Bits or Less: How to Talk Quantization at a Holiday Party", plus "AI at the Edge is a different operating environment", "Rise of the AI PC & local LLMs", "Optimizing for efficiency with IBM's Granite" and "AI in the majority world and model distillation." Example questions: "What do guests say you lose going from 8-bit to 4-bit?" "What hardware do they recommend for running local LLMs?"
- **Transcript source and format:** Free text, two sources:
  - GitHub repo [thechangelog/transcripts](https://github.com/thechangelog/transcripts/tree/master/practicalai): Markdown per episode (299 files)
  - The RSS feed has `podcast:transcript` tags with **`.vtt`**, `.srt`, JSON and plain text for the 79 newest episodes
- **Episode count:** 385 items (2018–present), about 298 hours.
- **Whisper cost:** Little or none, since most episodes are covered by the Markdown and VTT transcripts.

## 2. Flirting with Models (Corey Hoffstein, Newfound Research)

- **Link:** https://www.flirtingwithmodels.com/ (RSS: https://feeds.captivate.fm/flirting-with-models/)
- **Why search its transcripts:** It's one of the most technical quant interview shows, with long-form conversations with practitioners. ML episodes include "Machine learning isn't the edge; it enhances the edge you've developed", "Formulating the machine learning problem…" (S1E7), "Complex Feature Engineering at Two Sigma" (Ben Wellington), "Crowd-Sourced Alpha with Numerai" (Richard Craib) and "Mining Unstructured Data" (Kai Wu). Example question: "How do guests frame ML overfitting vs. classic factor-model overfitting?"
- **Transcript source and format:** Mostly **audio only**. Only 9 episodes have HTML transcripts linked in RSS, though the website has transcripts for some others.
- **Episode count:** 128 items (2018–present), about 128 hours.
- **Whisper cost:** About 7.5 h for the whole archive at 17×, one overnight run.

## Fit for Lab 1

- **Practical AI** brings ~385 episodes with free transcripts (Markdown on GitHub plus `.vtt` in the feed), so it costs almost nothing to add.
- **Flirting with Models** brings ~128 audio-only episodes (~128 hours). At ~17× realtime that's about 7.5 hours of Whisper, one overnight run.
- Together that's 500+ episodes, covering both the caption-file and the audio-only kinds the lab asks for.
