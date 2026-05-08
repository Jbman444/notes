ffmpeg commands
========================
# clipping videos
ffmpeg -i input.mp4 -ss 0 -to 00:01:35 \
-filter:v "setpts=0.5*PTS" \
-filter:a "atempo=2.0" \
output.mp4

x2 speed
change to x4 by 0.5 to 0.25