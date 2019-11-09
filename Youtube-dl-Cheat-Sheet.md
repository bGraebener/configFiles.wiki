# Youtube-dl Cheat Sheet
https://github.com/ytdl-org/youtube-dl/blob/master/README.md#readme  
https://www.ostechnix.com/youtube-dl-tutorial-with-examples-for-beginners/

### Youtube to mp3
`youtube-dl.exe <url> -x --audio-format mp3 --audio-quality 1`  

with title and artist as file name  
`youtube-dl.exe -x --audio-format mp3 --audio-quality 1 -o "%(artist)s - %(title)s.mp3" <url>`  

### Download with urls from file
`youtube-dl.exe -ci --batch-file=<file with urls>`