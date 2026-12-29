# 🎧 My 2026 YouTube Music Wrapped: End-to-End EDA & Data Storytelling

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jood2007alsayed-arch/youtube-music-wrapped-2026/blob/main/youtube_2026_music_analysis.ipynb)

Spotify has Wrapped. I listen on YouTube, so I built my own.

This project turns **5,412 personal YouTube listening records** (Jan 1 – Dec 3, 2026, mirroring Spotify Wrapped's early year-end cutoff) into a data story about my listening habits, using Python (`pandas`, `regex`, `BeautifulSoup`, `matplotlib`, `seaborn`). The main challenge: noisy, multilingual music metadata (English, Japanese and Korean) that fragments play counts across duplicate uploads and channels.

## ✨ Key findings

- **Cleaning changed the story.** Regex title normalization consolidated the same song across official audio, MV, lyric and sped-up uploads. Tracks like *Say Yes To Heaven* (49 plays) and Indila's *Love Story* (52 plays) were missing from the raw Top 15 and emerged in the true Top 20.
- **Same title, different songs.** Grouping by title alone showed *Love Story* with 67 plays, but it mixed Indila (52), dopemusic (8) and Taylor Swift (7). I now group by **song + artist**, and map label channels (HYBE LABELS, JYP Entertainment, SMTOWN) back to each track's main artist.
- **Channel consolidation moved natori to #2.** Merging `natori - Topic` and `なとり / natori` gave **428 plays**, right behind **TWS (453)**.
- **Language-aware genre classification.** Curated artist lists plus Unicode range detection (Hangul, Kana/Kanji) show **K-Pop 44.1%**, **J-Pop 17.4%**, **Anime/Game 9.2%** and **Western Pop/Indie 7.4%**. About 22% (21.8%) remains `Other / Mixed`.
- **Behavior and context.** A smaller bump during my university commute (3–5 PM) and a much larger peak late at night (9 PM–2 AM, over 540 plays at midnight). In my case, YouTube is my phone/bedtime platform, while my laptop/study music lives on Spotify.

## 📊 Results

![Top songs and artists](images/top_songs_artists.png)

![Genre share and hourly activity](images/genre_and_hourly.png)

## 🛠️ What's inside

| Step | What it does |
|---|---|
| 1. Extraction | Parses `watch-history.html` with BeautifulSoup (20,286 HTML blocks → 6,747 valid watch records) |
| 2. Feature engineering | Cleans timestamps and extracts year, month, hour and day of week |
| 3. Title normalization | Regex handling of English/Japanese brackets, `feat.`, `／`, version tags (`movie ver.`, `sped up`) and noise words |
| 4. Artist consolidation | Merges `- Topic` / `OFFICIAL` / VEVO channels and duplicate artist channels; label channels are mapped back to the main artist for the Top 20 songs |
| 5. Genre classification | Hybrid approach: curated artist lists + Unicode character-range fallback |
| 6. Visualization | Top songs and artists, genre donut chart, hourly listening activity (CJK-safe fonts) |

## 🚀 Try it with your own data

1. Click **Open in Colab** above.
2. Request your data from [Google Takeout](https://takeout.google.com/) and select **YouTube and YouTube Music → history** (HTML format, account language set to **English**).
3. Run the upload cell and choose your `watch-history.html`. Your file stays in your own Colab session and is never sent to me.
4. Edit the artist lists in the genre section to match your taste, then run all cells.

Running locally? Put `watch-history.html` next to the notebook and run `pip install -r requirements.txt`.

> The notebook installs `fonts-noto-cjk` with `apt-get` so Japanese and Korean titles render in plots. This works on Colab or Debian/Ubuntu. On other systems, install a CJK font manually and update the font path in Section 6.

## ⚠️ Limitations

- **Plays, not minutes.** Watch history has no track durations, so I measure play counts rather than listening time.
- **Channels, not always artists.** Label channels such as `HYBE LABELS` and `JYP Entertainment` host videos for several artists, so they appear next to individual artists.
- **Some uploads stay split.** Unofficial or lyric-channel uploads under a different channel name are not always merged into the artist's count, so a few song totals may be slightly low.
- **Curated genre lists.** Classification relies on hand-written artist lists, which is why `Other / Mixed` is still around 22%.
- **English exports only.** Timestamp parsing expects English-formatted dates.
- **Personal context.** The laptop vs. phone explanation is my own context, not something the data records.

## 🔮 Future improvements

- Use the **YouTube Data API** to fetch track durations and compute total listening minutes.
- Map label channels to individual artists.
- Test the "calm tracks at night" pattern by comparing artist and genre share by hour.

## 🔒 Privacy

My raw watch history and the cleaned CSV are not included in this repo (see `.gitignore`). The notebook shows the analysis and outputs only.
