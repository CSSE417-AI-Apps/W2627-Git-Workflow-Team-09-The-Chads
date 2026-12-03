# Podcast Proposals: Elijah (rhit-has)

Two podcasts for Lab 1. One has free caption files. The other is mostly audio only, so it would be our Whisper job. Checked on 2026-12-03 against each show's RSS feed and transcript source.

## 1. Talk Python To Me

- **Link:** https://talkpython.fm/ (RSS: https://talkpython.fm/episodes/rss)
- **Why search its transcripts:** It's a weekly interview show about Python and software engineering, and as CS majors we'd actually use the answers. Example questions:
  - "Which episodes discuss free-threaded Python / the GIL, and what did guests say about performance?"
  - "What testing or packaging tools do guests recommend most often?"
  - "How has the advice on async, type hints or AI coding tools changed over the years?"
- **Transcript source and format:** Caption files, free:
  - GitHub repo [mikeckennedy/talk-python-transcripts](https://github.com/mikeckennedy/talk-python-transcripts) has a `.vtt` and a `.txt` file for each episode in `transcripts/` (e.g. `498-high-performance-terminal-apps.vtt`).
  - The site also serves WebVTT for any episode if you add `.vtt` to the episode URL (per [talkpython.fm/llms.txt](https://talkpython.fm/llms.txt)).
  - The RSS feed includes `podcast:transcript` tags.
- **Episode count:** About 570. The RSS feed has 569 items, and the latest is #570 "Free-Threaded Python" (2015–present). The GitHub API lists only the first 1,000 files in a folder, so I could confirm files up to about #498 there. Newer episodes should come from the `.vtt` URLs.
- **Whisper cost:** None.

## 2. The Impossible State (CSIS)

- **Link:** https://www.csis.org/podcasts/impossible-state (RSS: https://feeds.megaphone.fm/CSIS7809212597)
- **Why search its transcripts:** It's a Korea-focused show from CSIS's Korea Chair (hosted by Victor Cha) on North Korea, U.S.–ROK relations and security on the peninsula. I'm from Seoul and served in the ROK military, so I'm personally interested in it. It also gives the team a non-tech corpus. Example questions:
  - "How has the discussion of North Korean missile tests changed since 2018?"
  - "What did guests say about the U.S.–ROK alliance under each South Korean president?"
  - "Which episodes cover inter-Korean military tensions, the DMZ, or POWs?"
- **Transcript source and format:** Mostly **audio only (needs Whisper)**. About 15 older episodes link a "Download transcript here" PDF in the feed description; the rest have no transcript I could find. MP3s are in the Megaphone RSS feed.
- **Episode count:** About 167. The RSS feed has 167 items from May 2018 to December 2026. Third-party sites say 126–163, depending on when they counted.
- **Whisper cost:** The feed's `itunes:duration` values add up to about 87 hours of audio (about 31 min per episode). At ~17× realtime that is about 5 hours, so one overnight run is enough.

## Fit for Lab 1

Together these give about 735 episodes: one large caption-file show and one smaller audio-only show. With a third podcast from a teammate we'd meet the "3+ podcasts, hundreds of episodes, mix of captions and audio-only" requirement.
