# AI clippers tested on the same Kick stream (November 2026)

An open, repeatable test: four AI clippers (RipClip, OpusClip, Klap and Clipzula) got the same 30 minutes of a Kick IRL stream, on their free plans and default settings. Their picks were checked against the four moments Kick viewers clipped most.

Run 15 November 2026 by the RipClip team. RipClip is one of the tools tested, so read it with that in mind; the method and the raw data are here so anyone can check or repeat it. Write-up: https://ripclip.org/ai-clippers-tested-on-a-kick-stream

## Results

| Tool | Clips made | Minutes of clips | Viewer moments found (of 4) | Time to clips, after import or upload |
|---|---|---|---|---|
| OpusClip | 30, of 17 s to 1:39 | 20.3 | 3: 4:33, 4:46, 4:59 | about 10 min |
| RipClip | 6, of 46 to 66 s | 5.2 | 2: 4:33, 4:46 | 3½ min |
| Clipzula | 8, of 16 to 30 s | 2.9 | 2: 4:33, 4:59 | about 9½ min |
| Klap | 4, of 17 to 22 s | 1.3 | 1: 4:33 | under 4½ min |

- OpusClip found the most moments by clipping about two thirds of the half hour; you still pick from 30 clips.
- No tool found the moment at 4:36, which viewers clipped for what was on screen, not what was said. The tools pick mostly from speech.
- StreamLadder was not tested: its upload page froze twice.

### RipClip with "Moments viewers clipped" on (separate run, 16 November 2026)

RipClip can read the clips Kick viewers already made of a stream and cut those moments first. With that option on and everything else at its default, it made 11 clips (9.2 minutes) in about 5 minutes and landed on 3 of the 4 moments (4:33, 4:36, 4:46). This is not a fair race: the moments are defined by viewer clips and this option reads them. It is kept out of the table above.

## Method

- **Stream:** DeenTheGreat's IRL stream on Kick, broadcast of 14 November 2026 (livestream 137701558), from 4:30:00 to 5:00:00 into the broadcast.
- **Moments (from viewer clips only):** Kick lists 46 viewer clips in this half hour. A moment is where 3 or more viewer clips of 90 s or less overlap, or where one viewer clip passed 100 views. See `data/moments.csv`.
- **A tool finds a moment** when one of its clips overlaps it by 10 seconds or more.
- **Input:** RipClip took the Kick VOD link and clipped 4:30:09 to 4:59:46 (the nearest its timeframe slider allows). The others got the same half hour as a 360p MP4 upload, because their free plans would not take the 6-hour VOD by link.
- **Settings:** each tool's defaults on its free plan. RipClip's "Moments viewers clipped" option was off for the main run.
- **Placing the clips:** RipClip and Clipzula show start times. OpusClip and Klap clips were placed by matching each clip's own words to a transcript of the half hour.
- **Free plan used:** RipClip about 24 of its 110 monthly HU; OpusClip 30 of its free credits; Clipzula all 30 of its free monthly minutes; Klap's free trial made the clips (downloading them needs a paid plan).

## Limits

- One stream, one half hour, IRL content. Gaming, podcasts or another streamer could rank the tools differently.
- The other tools got a 360p file and RipClip got the original stream, which could matter to a tool that reads the picture.
- Products change; this is a snapshot of 15 November 2026.

## Repeat it

Pick a stretch of a stream that viewers clipped, run each tool's free plan on it, and check the picks against the viewer clips on the channel's Clips tab. On Kick, a clip's page gives its place in the VOD. Send results in an issue and we will add them here, including runs where RipClip does worse.

## Files

- `data/moments.csv`: the four viewer moments, with how each was defined.
- `data/picks.csv`: each tool's clips in broadcast time, as far as each tool exposes them, and which moments they hit.
- `data/results.csv`: the summary table.

## Related guides

Written by the RipClip team, so the same caveat applies:

- [Free AI clipping tools compared](https://ripclip.org/free-ai-clipping-tools-compared)
- [Best free AI clippers for Kick streams](https://ripclip.org/kick-clip-makers-compared)
- [Twitch clip makers compared](https://ripclip.org/twitch-clip-makers-compared)
- [Best all-in-one app for stream clips](https://ripclip.org/best-all-in-one-app-for-stream-clips)
- [How AI picks viral clips](https://ripclip.org/how-ai-picks-viral-clips)
- [How long AI clipping takes](https://ripclip.org/how-long-does-ai-clipping-take)
- [What AI clipping costs per stream](https://ripclip.org/ai-clipping-cost-per-stream)
- [Clipping long streams](https://ripclip.org/clip-long-streams)
- [An AI clipper with no sign-up](https://ripclip.org/ai-clipper-without-sign-up)
- [AI clipper for Just Chatting and IRL streams](https://ripclip.org/ai-clipper-for-just-chatting-streams)
- OpusClip, Klap and Clipzula alternatives: [OpusClip](https://ripclip.org/opusclip-alternative), [Klap](https://ripclip.org/klap-alternative), [Clipzula](https://ripclip.org/clipzula-alternative)

Data: CC BY 4.0. Product names are trademarks of their owners; RipClip is not affiliated with, endorsed by or sponsored by any of them.
