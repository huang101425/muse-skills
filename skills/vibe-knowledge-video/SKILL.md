---
name: vibe-knowledge-video
description: Make a Vibe-style knowledge explainer animation video for Douyin/TikTok with Remotion. Use when the user wants a short knowledge video, explainer animation, or Vibe知识大赏 / 万物皆可Vibe submission. Covers topic vetting with scientific sources, script structure, subtitle timing, beat-synced animation and SFX, cover and caption.
---

# Vibe Knowledge Video

Produce one knowledge point as a roughly 2 minute landscape animation. No voiceover. Chinese subtitles carry the narration, a fixed background track carries the rhythm, and sound effects land on the beat.

## Vet the topic first

- Require a real basis for every claim. Use a classic study, a named paper, or a verifiable math, physics, or economics model.
- Put the source on screen as small text, for example author and year. Keep numbers traceable to that source.
- Flag disputed or unreplicated findings inside the video. Present them as claims, not facts.
- Avoid saturated topics that every creator has done, such as the prisoner's dilemma, entropy, Murphy's law, and paper folding compound interest.
- Prefer a counterintuitive second person title, such as "为什么你……" or "你以为……其实……".

## Write the script

- Open with a hook in the first 3 seconds. State the surprising fact or the personal cost before any background.
- Follow this arc. Hook, reject the common explanation, reveal the mechanism with its citation, carry one visual metaphor through the whole video, land a golden line, end on a question that invites comments.
- Keep one knowledge point per video. Cut any second point into the next video.
- Write 35 to 45 subtitle lines for 2 minutes. Keep each line under about 20 Chinese characters so it reads at a glance.
- Give the viewer a memorable formula or rule of thumb near the end, such as a three number rule.

## Build the animation with Remotion

- Render 1920x1080 at 30fps. Drive every animation from `useCurrentFrame()` and `interpolate()`. Never use CSS transitions or CSS animations.
- Measure the music tempo first and build a beat grid. At 112.8 BPM, one beat is about 0.532 seconds. Cut scenes on bar lines and land subtitles, numbers, and reveals on beats.
- Morph one core graphic through the whole video instead of cutting between unrelated cards. Relay elements into each other, for example an alarm clock becomes a sun becomes a coffee cup.
- Give each chapter a different visual language. Do not repeat the same card or box layout.
- Use spring and overshoot easing with anticipation and follow through. Give characters facial expressions and performance, not static poses.
- Keep a persistent progress or depth indicator so viewers feel how far they have come.
- Freeze on the ending question for the last seconds to invite comments and rewatches.
- Keep background music low, around 0.45 gain, and add roughly 40 beat synced sound effects such as pop, whoosh, ding, tick, and thump at about 0.5 gain.
- Check frames with `remotion still` before the full render. Render with `--concurrency=2` on small machines and avoid large blurs and box shadows.

## Deliver a publish package

- Deliver the finished video, a 1920x1080 cover with the title on it, a caption with hashtags, and a pinned comment suggestion.
- For Douyin campaigns such as 万物皆可Vibe, prefix the title with the campaign name, add the topic hashtag, and mention the official account when the rules ask for it.
- Remind the user to select the same track from the platform music library for copyright safety and to declare AI generated content when the platform requires it.
- Get the user's approval on the exact video and caption before publishing. Never publish on a self chosen schedule.
