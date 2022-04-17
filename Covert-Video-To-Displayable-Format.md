(WIP)

Working video format: webm, VP8 codec, Vorbis audio codec

#### Why this format?

This is the only format we got Unity to load and display from the filesystem during runtime.

# Example: Convert .mp4 to .webm

## Install `ffmpeg`
"A complete, cross-platform solution to record, convert and stream audio and video." https://ffmpeg.org/ 

With apt package manager:
```
$ sudo apt install ffmpeg
```

## Convert Video
Example with possible parameters (worked for us on Ubuntu):
```
$ ffmpeg -i vid_name.mp4 -c:v libvpx -crf 10 -b:v 1M -c:a libvorbis output_vid_name.webm
```

For adjustments also see: https://trac.ffmpeg.org/wiki/Encode/VP8