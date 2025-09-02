# dlp-picker
Small tool to pick videos from youtube playlist or channel.

### Why it exist
I regularly come back to channels, and have no indicators which videos i already downloaded.

## How to use it:

 1. run `yt-dlp -j --no-download-archive --flat-playlist [playlist or channel url] > tmp.json`
 2. drag and drop to program both created json and your download archive file
 3. select video you want to download
 4. press save and run `yt-dlp -a saved.txt`

