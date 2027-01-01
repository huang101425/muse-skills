# Muse Skills

Practical agent skills built from real workflows, in the open Agent Skills format (`SKILL.md`). Each skill is a folder with instructions an agent loads only when the task calls for it. Works with Muse, Claude Code, Codex, Cursor, and other agents that read the format.

## Skills

| Skill | What it does |
|---|---|
| [vibe-knowledge-video](skills/vibe-knowledge-video/SKILL.md) | Make a Vibe-style knowledge explainer animation for Douyin/TikTok with Remotion: topic vetting with scientific sources, script arc, subtitle timing, beat-synced animation and SFX, cover and caption package. |
| [china-hotspot-radar](skills/china-hotspot-radar/SKILL.md) | Scan daily hot topics on X, Douyin, Weibo, and Bilibili and turn them into vetted knowledge video topic candidates with sources. |
| [viral-video-teardown](skills/viral-video-teardown/SKILL.md) | Tear down a viral short video from a link and reverse-engineer a reusable generation prompt with swappable variables, shot breakdown, and music alignment. |

## Why these exist

Most popular skill collections focus on coding. These two cover a gap: Chinese short-video knowledge creation, from picking a topic off today's hot lists to shipping a beat-synced explainer animation. Both were distilled from videos actually produced and published, not written in the abstract.

## Install

Copy a skill folder into your agent's skills directory, for example:

```bash
cp -r skills/vibe-knowledge-video ~/.agents/skills/
cp -r skills/china-hotspot-radar ~/.agents/skills/
cp -r skills/viral-video-teardown ~/.agents/skills/
```

## License

MIT
