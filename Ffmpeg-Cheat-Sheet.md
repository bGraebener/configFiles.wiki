# Ffmpeg Commands
https://ffmpeg.org/documentation.html  
https://www.ostechnix.com/20-ffmpeg-commands-beginners/

### Resize videos

`ffmpeg -i input.avi -vf scale="720:trunc(ow/a/2)*2" output.avi`

### Video with specific length

`fmpeg -i input.avi -t 33 -c copy output.avi`

### Concatenate videos

create txt file with list of concat files in order  
`file path/to/file`  
`file path/to/nextfile`

`ffmpeg -f concat -i mylist.txt -c copy output.mp4`
