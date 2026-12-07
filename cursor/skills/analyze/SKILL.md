---
name: analyze
description: Analyze one or more videos
argument-hint: [video links or PushPins video ids]
---
Analyze these videos: $ARGUMENTS

Use the `analyze_video` tool. For one video pass `url` (TikTok, Instagram or YouTube Shorts) or `video_id`. The analysis is queued: call `get_video_analysis` about 30 seconds later, then every 30 seconds until it has succeeded, and summarize the hook, format, structure and topic. For more than one video, pass them all at once as `videos`; tell me how many were queued, which were skipped and why, and that they'll be ready in a few minutes. If `$ARGUMENTS` is empty, ask me which videos to analyze.
