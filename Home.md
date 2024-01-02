# External commands

mkvaudur is a simple rust cli program that uses mediainfo, ffprobe, and ffmpeg commands to match the duration of audio tracks to a corresponding video track.

## ffmpeg

This program utilizes four different export techniques with multiple ffmpeg commands. The export technique used is based on the provided input file. The desired codec (```{codec}``` variable) is automatically detected by the program with the help of mediainfo.

[lossless] Technique one is a simple track export without any modifications:

    ffmpeg -y -i {input_file.ext} -map 0:a:{track_typeorder} -map_chapters -1 -c:a {codec} {output.ext}

[lossless/lossy] Technique two is a simple trim using ```-t```. Here, ```{duration}``` is the duration of the reference video_track.

    ffmpeg -y -t {duration} -i {input_file.ext} -map 0:a:{track_typeorder} -map_chapters -1 -c:a {codec} {output.ext}

[lossless] The third export technique is the most complex, it generates a separate silence file and concats this to the provided audio track. This is used to append silence to lossy encoded tracks without re-encoding. [Ffmpeg's concat filter](https://ffmpeg.org/ffmpeg-formats.html#concat) does not support track selection, thus first the audio track is exported to a temporary directory. Then using [ffmpeg's anullsrc audio filter](https://ffmpeg.org/ffmpeg-filters.html#anullsrc), an audio file of pure silence is generated (the required information for this is obtained using ffprobe commands, see the ffprobe section). Finally, the silence file is appended to the temporary audio file using [ffmpeg's concat demuxer](https://ffmpeg.org/ffmpeg-formats.html#concat). Here, ```{concat.txt}``` is a temporary file listing the temporary audio file and silence file.

    [export] ffmpeg -y -i {input_file.ext} -map 0:a:{track_typeorder} -map_chapters -1 -c:a {codec} {output.ext}

    [generate silence] ffmpeg -f lavfi -i anullsrc=channel_layout={channel_layout}:sample_rate={} -t {duration} {output.ext}

    [concat] ffmpeg -y -f concat -safe 0 -i {concat.txt} -c copy {output.ext}

[lossy] The last export technique uses the ```apad``` filter. Here, ```{duration}``` is the duration of silence that needs to be added to the audio track.

    ffmpeg -y -i {input_file.ext} -map 0:a:{track_typeorder} -map_chapters -1 -af apad=pad_dur={duration} -c:a {codec} {output.ext}

Thanks [llogan](https://superuser.com/users/110524/llogan) over on superuser for his overview of [how to append silence to an audio track](https://superuser.com/a/579110).

 
## ffprobe

Ffprobe is used to detect the sample rate and channel layout of audio tracks which are both needed for generating a silent audio file that can be properly concatenated.

    ffprobe -v error -select_streams a:{track_typeorder} -show_entries stream=sample_rate,channel_layout -of csv=p=0


## mediainfo

All other required track info is taken from mediainfo

    mediainfo --Output=JSON {input_file.ext}

# Testing

This repository has two integration tests that test appending and trimming audio respectively. Two short .mkv files are used with low-res black video of differing duration. The test file has both lossy as lossless audio, the reference file only a video track. This file arrangement allows for testing the --reference option and minimizes the required amount of storage for the tests. All resulting files are automatically deleted after testing for their duration.
