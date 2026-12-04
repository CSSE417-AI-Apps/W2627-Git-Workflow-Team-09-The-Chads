 ## 1. Tech Won't Save Us
 
- **Link:** https://techwontsave.us
- **RSS feed:** https://rss.buzzsprout.com/1004689.rss
- **Host:** Paris Marx (made in partnership with The Nation)
- **Episodes:** ~340 (Apple Podcasts lists 346, active 2020–2026)
- **Transcript type:** Caption files (`.vtt`), free to add, no Whisper needed
 
### Why it's interesting to search
Every week Paris Marx interviews a new guest about the tech industry, its big promises, and the people behind them. With a different guest every week, you can ask questions across episodes, e.g. "What have guests said about AI data centers?" or "Which episodes discuss Elon Musk?"
 
### Where transcripts come from
Each episode in the RSS feed has `<podcast:transcript>` tags in four formats (verified in the feed).
 
> **Note:** The URLs below are examples for **one episode only** (episode ID `20137004`). Every episode has its own ID and its own transcript links. The RSS feed is the master list: it holds the transcript links for **all** episodes, so you get them all by reading the feed.
 
| Format | Example URL (one episode) |
|---|---|
| HTML | `https://www.buzzsprout.com/1004689/20137004/transcript` |
| JSON | `https://www.buzzsprout.com/1004689/20137004/transcript.json` |
| SRT  | `https://www.buzzsprout.com/1004689/20137004/transcript.srt` |
| VTT  | `https://www.buzzsprout.com/1004689/20137004/transcript.vtt` |
 
Transcripts include speaker labels (e.g. `SPEAKER_00`).
 
### Downloading all episodes' `.vtt` files
```bash
mkdir -p twsu_vtt
curl -sL https://rss.buzzsprout.com/1004689.rss \
  | grep -o 'https://www.buzzsprout.com/1004689/[0-9]*/transcript.vtt' \
  | sort -u \
  | while read url; do
      id=$(echo "$url" | cut -d/ -f5)
      curl -sL "$url" -o "twsu_vtt/$id.vtt"
    done
```
 
### To verify
```bash
# Total episodes in the feed
curl -sL https://rss.buzzsprout.com/1004689.rss | grep -c "<item>"
# Episodes that have a .vtt file (older ones may not)
curl -sL https://rss.buzzsprout.com/1004689.rss | grep -c "transcript.vtt"
```
 
---
 
## 2. Darknet Diaries
 
- **Link:** https://darknetdiaries.com
- **Host:** Jack Rhysider
- **Episodes:** ~180 (latest listed on the site is EP 182: Blackshades), monthly since 2017
- **Transcript type:** Published text transcripts (HTML web pages), no caption files
 
### Why it's interesting to search
Each episode is a self-contained investigative story about hacking, malware, botnets, cybercrime, darknet markets, and privacy, often with original interviews. That works well for questions like "Which episodes involve ransomware?" or "How did law enforcement catch the people in these stories?"
 
### Where transcripts come from
Full transcripts are on the show's website at a predictable URL:
 
```
https://darknetdiaries.com/transcript/<episode-number>/
```
 
> **Note:** Each episode has its own transcript page. Change the number in the URL to get a different episode: `/transcript/1/`, `/transcript/2/`, … up to `/transcript/182/`. A loop from 1 to 182 covers all episodes. Some numbers may be missing, so skip any page that errors.
 
Example (one episode): https://darknetdiaries.com/transcript/159/. It contains the complete episode from `[START OF RECORDING]` to `[END OF RECORDING]`. The text sits in a block on the page, so you'll need to scrape it and strip the HTML. There's no `.vtt` or `.srt` download.
 
### To verify
Open a few transcript URLs (e.g. `/transcript/1/`, `/transcript/100/`, `/transcript/182/`) to confirm that older and newer episodes all have transcripts.
 
---
 
## Summary
 
| Podcast | Episodes | Transcript source | Format | Whisper needed? |
|---|---|---|---|---|
| Tech Won't Save Us | ~340 | Buzzsprout RSS `<podcast:transcript>` | `.vtt` / `.srt` / `.json` / HTML | No |
| Darknet Diaries | ~180 | darknetdiaries.com/transcript/N/ | HTML text | No |
 
**Total: ~520 episodes.** Lab 1 also needs an audio-only show to transcribe with Whisper (e.g. The Vergecast, ~1,000 episodes of about 1h 13m each; use a subset)