## ffmpeg stream on network
- unicast a video file, by [stream copy](http://ffmpeg.org/ffmpeg.html#Stream-copy).
  > - `ffmpeg -re -i input_file.mp4 -c copy -f mpegts udp://192.168.2.10:6666?pkt_size=188?buffer_size=65535`    
  > - `ffmpeg.exe -ss 0:2:00 -i VEC093C.mp4 -t 0:5:0 -f mpegts udp://192.168.1.15:6666?pkt_size=188?buffer_size=65535 -re`
  - The commands have the following problems:
    - playback by ffplay, video quality is low.
    - cannot random play.
- unicast windows destop
    - unicast window destop with UScreenCapture,
      > `ffmpeg -f dshow  -i video="UScreenCapture"  -r 15 -vcodec mpeg4 -q 12 -f mpegts udp://192.168.1.7:6666?pkt_size=188?buffer_size=65535`
    - unicast window destop with gdigrab, 
      > `ffmpeg -f gdigrab -i desktop -r 15 -vcodec mpeg4 -q 12 -f mpegts udp://192.168.1.7:6666?pkt_size=188?buffer_size=65535`
    - testing with **ffplay**, I found the following:
        1. Both "UScreenCapture" and "gdigrab" have a big latency, about 5 sends.
        1. "UScreenCapture" is much fuzzier than "gdigrab".
        1. "UScreenCapture" has bad quality, lots of artifacts.
        1. visible playback stalling

## ffmpeg local 
- set display aspect ratio
  - `ffplay -vf "setdar=16:9" input.mp4`
  > - This is done by changing the specified Sample(Pixel) Aspect Ratio
  >   - `DAR = HORIZONTAL_RESOLUTION / VERTICAL_RESOLUTION * SAR`
  > - **setdar** filter **does not** modify the pixel dimensions of the video frame
  - [Pixel aspect ratio @wikipedia](https://en.wikipedia.org/wiki/Pixel_aspect_ratio) has a background introduction.
  - **Not all** pixels are **square pixels**.

- [ffmpeg delogo and removelogo filter](https://lists.ffmpeg.org/pipermail/ffmpeg-user/2013-April/014841.html)
- concatenate multiple video by **cancat**
  -  `ffmpeg -i opening.mkv -i episode.mkv -i ending.mkv -filter_complex "[0:v] [0:a] [1:v] [1:a] [2:v] [2:a] concat=n=3:v=1:a=1 [v] [a]"   -map "[v]" -map "[a]" output.mkv`
  - It takes a long time to reencode.
- **speedup** a video    
  - `ffmpeg -i input.mkv -filter:v "setpts=0.25*PTS" output.mkv`
  >  - The filter works by changing the presentation timestamp (PTS) of each video frame.
  >  - For example, if there are two succesive frames shown at timestamps 1 and 2, and you want to speed up the video, those timestamps need to become 0.5 and 1, respectively. 
- ffmpeg decoder's **QP**:
  > - QP = quantization parameter.     
  > - Lower number = less rounding off = higher quality.     
  > - Every block has its own QP, and ffmpeg's video decoders export this information along with the decoded video so filters can refer to it.

- **slice** a video.
  - `ffmpeg -ss 03:15:00 -i input.mp4 -t 00:48:00 -vcodec copy -acodec copy output.mp4`    
  >  - The single output from the filter graph will be added to the output file automatically.    
     see [ffmpeg document](http://www.ffmpeg.org/ffmpeg.html) for details about `-filter_complex` option of ffmpeg.

- **overlay** an image over video
  > `ffmpeg.exe -i output.mp4  -i mytest.png -filter_complex 'overlay' overlay-output.mp4`
- overly video by filter **split, scale, and overlay**.
  > `ffmpeg -i desktop.mp4 -vf "split [v0][v1]; [v1]scale=200:200[scaled]; [v0][scaled]overlay=x=200:y=200" -c:v libx264 -t 30 output.mp4` 

- scale a video by filter **scale**.
  > `ffplay.exe -vf "scale=-1:720,format=yuv420p"  test.mp4`    
    - `-vf` is alias for `-filter:v`.
    - `-1` is to calcuate a value to match height 720.
- draw text to video by filter **drawtext**.
  > `ffmpeg -i desktop.mp4 -vf "[in]drawtext=fontfile=fontsize=40:fontcolor=yellow:x=(w-text_w)/2:y=h/2:textfile='test.txt':fontfile=c\\:/Windows/Fonts/arial.ttf:enable='between(t,5,15)' [out]" -c:v libx264 -t 20 output.mp4`
   
- transcode video by **hardware codec**
  - `ffmpeg.exe -hwaccel cuvid -c:v h264_cuvid -ss 0:2:00 -i test.mp4  -vf "setdar=16/9" -t 0:5:0 -c:v hevc_nvenc -preset slow output.mkv`
  - ` ffmpeg -h encoder=h264_nvenc` and  `ffmpeg -h encoder=h264_nvenc` 
  - It needs to decode and encode to use fileter transcoding.
  - `ffmpeg -threads 8 -hwaccel cuvid -ss 0:38:0 -i input.mp4 -b:v 500K -vf scale=620:-1 -c:v hevc_nvenc -preset fast output.mp4`
  -  `-vf "crop=1280:(720-40*2):0:40,scale=600:-1"`

## Hardware Accelarate
- ` ffmpeg -h encoder=h264_nvenc` and  `ffmpeg -h encoder=h264_nvenc` check hardware encoder detailed infomation. See [ffmpeg HWAccelIntro](https://trac.ffmpeg.org/wiki/HWAccelIntro) for details.

## Notes on Video Codec
- Transcoding from one lossy codec to another lossy codec will never increase quality.
- [ffmpeg post processing](https://trac.ffmpeg.org/wiki/Postprocessing)
  > - Post-processing filters are applied after decoding a low-quality video, usually to make _**blocking and ringing artifacts**_ less visually annoying. 
  > - They operate by **blurring the video** in a way that reduces blocking and ringing with as little impact as possible on the sharpness of the image. 
  > - It is always a tradeoff.
- H.264 codec
  > - In h.264, the deblocking filter is applied before a decoded frame is used as a reference for future frames
  > - The deblocking strength is selected by the encoder. This is why it's called an "in-loop" deblocker, because it's inside the decode / reference loop.    

- Container Format
  > - Audio, video and metadata is interleaved together to create files, this process is called multiplexing.  
  > - Blu-ray uses **MPEG Transport Stream** for its content. Because **MPEG Transport Stream** can carry multiple ‘programs’ in a single container. 
  > - Don’t confuse the word **MPEG** with **MPEG-1, MPEG-2, MPEG-4,** etc. The latter are compression specifications, while PS and TS are container formats. Containers have nothing to do with video quality.


## Reference
- [ffmpeg manual](http://www.ffmpeg.org/ffmpeg.html)
- [ffmpeg-devices](http://www.ffmpeg.org/ffmpeg-devices.html)
- [ffmpeg filter graph @youtube](https://www.youtube.com/watch?v=hElDsyuAQDA)
- [simple-free-screen-capture-with-ffmpeg-gdigrab](https://medium.com/@colten_jackson/simple-free-screen-capture-with-ffmpeg-3aeddbeb161b)
- [stream-your-windows-desktop-using-ffmpeg](http://nerdlogger.com/2011/11/03/stream-your-windows-desktop-using-ffmpeg/)
- [Screen Capture DirectShow source filter](http://www.umediaserver.net/components/index.html)
- [ts-transport-stream-mpts-spts](https://www.headendinfo.com/ts-transport-stream-mpts-spts/)
- [program-stream-vs-transport-stream-the-simple-difference](https://wolfcrow.com/blog/program-stream-vs-transport-stream-the-simple-difference/)
- Transcoding
  - https://stackoverflow.com/questions/39473434/ffmpeg-command-for-faster-encoding-at-a-decent-bitrate-with-smaller-file-size
  - https://forum.videohelp.com/threads/389090-Slow-video-transcoding-ffmpeg-h264-0-6-fps
  - http://ntown.at/knowledgebase/cuda-gpu-accelerated-h264-h265-hevc-video-encoding-with-ffmpeg/