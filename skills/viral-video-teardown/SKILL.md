---
name: viral-video-teardown
description: Tear down a viral short video from a link (Douyin, TikTok, Bilibili, YouTube Shorts) and reverse-engineer a reusable generation prompt. Use when the user shares a video link and asks how it was made, wants the same style, or wants a prompt template with variables they can modify.
---

# Viral Video Teardown

Turn one viral video into a reusable recipe. The deliverable is not a summary. It is a prompt template with variables, so the user can swap the destination, subject, or vehicle and generate their own version.

## Inspect the video read only

- Open the link and record the title, caption, author, duration, publish date, and engagement counts.
- Describe the picture segment by segment. Cover scene, subject appearance and action, camera movement, transitions, style (photorealistic, animation, cinematic), color and lighting, on-screen text, and music, sound effects, or voiceover when audible.
- Note whether the platform labels it AI generated and whether the caption names the tool used.
- Never like, comment, follow, or post during inspection. If login or verification blocks the page, report what was visible and stop.
- When the music name is not shown on the page, say so and ask the user what their app shows. Do not guess the track.

## Find the reusable structure

- Identify the one-take or transition trick that makes the video work, such as a tunnel exit light change instead of a hard cut, or a reveal timed to a chorus.
- Separate the fixed structure from the swappable variables. Typical variables are destination, vehicle or setting, subject or companion character, color palette, and music.
- Note what is absent, such as no faces, no subtitles, no watermark. Absence is part of the style.

## Deliver the prompt package

- Give a ready to use prompt with the variables marked, filled in with the original video's values as the example.
- Add a shot breakdown with timing, a negative prompt, and suggested parameters such as aspect ratio and duration.
- Add publishing advice. Suggest a title in the same series format as the original, hashtags, and the AI generated declaration when the platform requires it.
- For music, identify the track and the exact segment that carries the climax. Align the reveal moment to the chorus. When the track is copyrighted, tell the user to select it from the platform music library and where to trim, or to supply the audio file for muxing. Keep the volume modest, around 0.25 to 0.45 gain.
- Offer to generate the user's own version with their chosen variables, then iterate on feedback such as removing a character, changing the vehicle, or adjusting volume.
- Save the prompt template to a file so later requests reuse the exact wording instead of reinventing it.
