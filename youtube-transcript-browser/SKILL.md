---
name: youtube-transcript-browser
description: Read a YouTube video's captions (manual or auto-generated) through a browser tool instead of yt-dlp or youtube-transcript-api, for environments where the shell cannot reach youtube.com. Use when the user shares a YouTube link (youtube.com/watch, youtu.be, /shorts/) and asks what the video says, to summarize it, fact-check it, or pull quotes from it. Requires a browser tool the agent can drive with JavaScript (e.g. Claude in Chrome, the Claude desktop built-in browser, or Playwright).
---

# YouTube transcript via browser

Most transcript skills call YouTube from the shell (`yt-dlp`, `youtube-transcript-api`).
That fails wherever the sandbox's network allowlist blocks youtube.com, and the
`timedtext` caption URL increasingly returns an empty body without a PO token.
This skill instead opens the video in a real browser and reads the captions
YouTube itself renders in the "Show transcript" panel.

## When to use

- The user pastes a YouTube link and wants its content: summary, key claims, fact-check, quotes.
- A shell-based transcript tool failed because youtube.com is unreachable.

Do not use it for videos without captions (say so instead), or to download audio/video.

## Steps

1. **Open the video in a new tab** with whatever browser tool is available
   (prefer the one the user is set up for). Normalize the URL to
   `https://www.youtube.com/watch?v=<11-char id>` first (`youtu.be/<id>`,
   `/shorts/<id>`, `/embed/<id>` all map to that).

2. **Read metadata and caption tracks** (run in the page):

   ```js
   // Wait for the player response to be available, then list caption tracks
   await new Promise(r => setTimeout(r, 3000));
   const pr = window.ytInitialPlayerResponse;
   const tracks = pr?.captions?.playerCaptionsTracklistRenderer?.captionTracks || [];
   ({
     title: pr?.videoDetails?.title,
     channel: pr?.videoDetails?.author,
     lengthSec: pr?.videoDetails?.lengthSeconds,
     tracks: tracks.map(t => ({ lang: t.languageCode, kind: t.kind || 'manual', name: t.name?.simpleText }))
   })
   ```

   If `tracks` is empty, the video has no captions: tell the user and stop (close the tab).

3. **Open the transcript panel and collect segments.** Click the button
   programmatically so it works even when the pane is narrow or the button is
   off-screen. The label is localized, so match several languages:

   ```js
   // Expand the description, then click "Show transcript" in any UI language
   document.querySelector('#expand')?.click();
   await new Promise(r => setTimeout(r, 1000));
   const labels = ['Show transcript', '스크립트 표시', 'スクリプトを表示', '显示转写文稿', 'Transkript anzeigen', 'Afficher la transcription', 'Mostrar transcripción'];
   const buttons = [...document.querySelectorAll('button')]
     .filter(b => labels.some(l => ((b.getAttribute('aria-label') || '') + ' ' + (b.innerText || '')).includes(l)));
   buttons.forEach(b => b.click());
   await new Promise(r => setTimeout(r, 6000));
   const segs = [...document.querySelectorAll('ytd-transcript-segment-renderer, transcript-segment-view-model')]
     .map(s => s.innerText.replace(/\s+/g, ' ').trim())
     .filter(Boolean);
   window.__transcript = segs.join('\n');
   ({ buttonsClicked: buttons.length, segments: segs.length, chars: window.__transcript.length })
   ```

   - If `segments` is 0, wait a few seconds and re-run only the collection part;
     the panel may still be loading (skeleton placeholders).
   - If it is still 0, use the page's accessibility tree / find tool to locate
     the "Show transcript" button and click it, then collect again.
   - A pre-roll ad does not block the transcript panel; no need to wait for it.

4. **Read the text in chunks** to stay under tool output limits:

   ```js
   window.__transcript.slice(0, 6000)      // then 6000-12000, and so on
   ```

5. **Close the tab as soon as the text is collected.** If it was the last tab,
   closing it also closes the browser pane; that is expected. Never leave the
   video open or playing.

## Choosing the language

The panel shows YouTube's default track, which for a mixed-language video may be
an auto-generated track in another language (e.g. English ASR on a Korean video,
with English clips transcribed and Korean lines mixed in). If the user's language
track exists and the shown text is mostly in another language, switch the
language with the dropdown at the top of the transcript panel, then collect again.

## Reporting back

- Start with title, channel, publish date and length.
- Say the captions are auto-generated when `kind` is `asr`, and that names and
  numbers may be misheard (e.g. "Nvidia" rendered as "NBI").
- Separate what the speaker *said* from the video's framing: titles and
  narration often overstate what a quoted clip actually contains. When a quoted
  clip is cut off, say so.
- Fact-check key numbers and claims against other sources before relying on them,
  and mark anything you could not verify.
- Default to a summary with short quotes. The transcript is the creator's work:
  do not paste the full transcript back unless the user asks for it for their own
  use, and keep quotes brief.

## Limits

- Needs a browser tool that can run JavaScript in the page; without one, ask the
  user to paste the transcript (YouTube: "...more" -> "Show transcript" -> copy).
- Videos with captions disabled, age-restricted or members-only videos, and
  livestreams without captions cannot be read.
- YouTube changes its DOM; if the selectors stop matching, inspect the transcript
  panel with the accessibility tree and update the selectors.
