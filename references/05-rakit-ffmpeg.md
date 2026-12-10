# 05 — Assembling Video with FFmpeg

Source: FFmpeg (FFmpeg team, LGPL/GPL)

## What is it for?
To join clips, cut, match resolution, add audio, and export the final MP4.

## Important
FFmpeg is a tool installed separately on your computer. This repo does not include FFmpeg code.

Check the installation:
```
ffmpeg -version
ffprobe -version
```

## Common tasks
- Join clips in order into one video.
- Match the resolution, for example 720x1280 vertical 9:16.
- Add music / voice-over.
- Add subtitles from Stage 6.
- Check the result with ffprobe: duration, resolution, whether there is audio.

## Example command patterns (adjust the file names)
```
# Join clips (first make a list in list.txt, one line per file: file 'klip1.mp4')
ffmpeg -f concat -safe 0 -i list.txt -c copy gabungan.mp4

# Check the result
ffprobe gabungan.mp4

# Add SRT subtitles to the video
ffmpeg -i gabungan.mp4 -vf subtitles=subtitle.srt -c:a copy final.mp4
```

## Rule
Never claim the video is finished if the MP4 file cannot be played through to the end.
