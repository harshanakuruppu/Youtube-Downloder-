yt-dlp is an excellent tool that allows you to download videos from YouTube, Facebook, Instagram, TikTok, and thousands of other websites directly from the Linux command line (CLI). It works particularly well on the Ubuntu operating system.

yt-dlp GitHub link:
https://github.com/yt-dlp/yt-dlp

You can install it using either of the following methods:

1. Install via the package manager
sudo apt install yt-dlp
2. Download the standalone yt-dlp binary directly
sudo wget https://github.com/yt-dlp/yt-dlp  -O /usr/local/bin/yt-dlp

sudo chmod a+rx /usr/local/bin/yt-dlp
Example: Download a Video
yt-dlp "your_video_link"

This command will download the video from the provided URL to your current directory.
