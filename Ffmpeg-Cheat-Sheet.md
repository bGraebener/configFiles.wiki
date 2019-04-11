# Ffmpeg Commands

### Resize videos
`ffmpeg -i input.avi -vf scale="720:trunc(ow/a/2)*2" output.avi`

### Video with specific length
`fmpeg -i input.avi -t 33 -c copy output.avi`