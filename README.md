# youtube-transcript-browser

An Agent Skill (Claude Skills `SKILL.md` format) that reads a YouTube video's
captions **through a browser tool** instead of `yt-dlp` or `youtube-transcript-api`.

## Why

Most YouTube transcript skills fetch captions from the shell. That breaks when:

- the agent's sandbox blocks youtube.com (common in hosted agents and Claude apps), or
- the caption (`timedtext`) URL returns an empty body because YouTube now expects a PO token.

This skill opens the video in a real browser the agent already controls
(Claude in Chrome, the Claude desktop built-in browser, Playwright, ...) and reads
the text YouTube renders in its own **Show transcript** panel. It also closes the
tab when done, so nothing keeps playing.

## Install

Copy the `youtube-transcript-browser/` folder into your skills directory, for example:

```bash
cp -r youtube-transcript-browser ~/.claude/skills/
```

Or upload the folder's `SKILL.md` as a custom skill where your Claude app allows it.

## Use

Share a YouTube link and ask for a summary, fact-check, or quotes. The skill:

1. opens the video and lists caption tracks (`ytInitialPlayerResponse`),
2. clicks "Show transcript" programmatically (localized labels supported),
3. collects transcript segments and reads them in chunks,
4. closes the tab,
5. reports with auto-caption caveats and separates the speaker's words from the video's framing.

## Limits

- Needs a browser tool that can run JavaScript in the page.
- No captions -> nothing to read (the skill says so).
- YouTube DOM changes may break the selectors; PRs welcome.

## 한국어 요약

셸에서 유튜브 접속이 막힌 환경에서도, 에이전트가 쓰는 브라우저로 영상의
'스크립트 표시' 자막을 읽어 오는 스킬입니다. 다 읽으면 탭을 닫습니다.

## License

MIT
