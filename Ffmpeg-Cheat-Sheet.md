# Ffmpeg Commands

### resize videos
ffmpeg -i input.avi -vf scale="720:trunc(ow/a/2)*2" output.avi