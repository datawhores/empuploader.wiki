empuploader can use pythons built in template mechanism 

See template strings: https://docs.python.org/3/library/string.html


# Keys


## Static image
### getting keys
```staticimg:
  887193ac:
    link: https://fapping.empornium.sx/images/2023/01/22/sexy.png
    original: /root/Tools/Images/sexy.jpg
```

key value are the direct subkey(s) for static images. In this example that would be 887193ac

### Example

```
This is an example test I have an image at ${887193ac}

```

outputs

```
This is an example test I have an image at https://fapping.empornium.sx/images/2023/01/22/sexy.png

```









## Audio
See the example media keys section for examples of some keys that could be available
the format of an audio key is audio_key

### Example
'track_type': 'Audio' 
key=audio_track_type

### in template string

```
this is an example string
the audio is type:${audio_track_type}
```

**outputs**

```
this is an example string
the audio is type:Audio
```



## Video
See the example media keys section for examples of some keys that could be available
the format of an video key is video_key

### Example
format_info': 'Advanced Video Codec', 
key=video_format_info

### in template string
```
this is an example string
the format of the video is format:${video_format_info} 
```

**outputs **

```
this is an example string
the format of the video is format:Advanced Video Codec
```



#Example Media Keys 
Note: these keys are from mediainfo
keys available may differ
## Video:
* 'track_type': 'Video', 
* 'track_id': '2', '
* format': 'AVC', 
* 'format_info': 'Advanced Video Codec', 
* 'format_profile': 'High@L3.1', 
* 'format_settings': 'CABAC / 2 Ref Frames', 
* 'format_settings__cabac': 'Yes', 
* 'format_settings__reframes': '2 frames', 
* 'format_settings__gop': 'M=2, N=30', 
* 'codec_id': 'avc1', 
* 'codec_id_info': 'Advanced Video Coding',
* 'duration': '10 min 14 s', 
* 'bit_rate_mode': 'Variable', 
* 'bit_rate': '12.0 Mb/s', 
* 'maximum_bit_rate': '768 kb/s',
*'width': '1 280 pixels', 
* 'height': '720 pixels', 
* 'display_aspect_ratio': '16:9', 
* 'frame_rate_mode': 'Constant', 
* 'frame_rate': '29.970 (30000/1001) FPS', 
* 'original_frame_rate': '25.000 FPS', 
* 'color_space': 'YUV', 
* 'chroma_subsampling': '4:2:0', 
* 'bit_depth': '8 bits', 
* 'scan_type': 'Progressive', 
* 'bits__pixel_frame': '0.434', 
* 'stream_size': '879 MiB (98%)', 
* 'title': 'Core Media Video', 
* 'encoded_date': 'UTC 2014-12-22 16:00:54',
* 'tagged_date': 'UTC 2014-12-22 16:04:44', 
* 'color_range': 'Limited', 
*'color_primaries': 'BT.709', 
* 'transfer_characteristics': 'BT.709', 
* 'matrix_coefficients': 'BT.709',
* 'other_duration': 614514, 
* 'other_width': 1280, 
* 'other_height': 720

## Audio
* 'track_type': 'Audio', 
* 'track_id': '1', 
* 'format': 'AAC', 
* 'format_info': 'Advanced Audio Codec', 
* 'format_profile': 'LC', 
* 'codec_id': 'mp4a-40-2', 
* 'duration': '10 min 14 s', 
* 'source_duration': '10 min 14 s', 
* 'bit_rate_mode': 'Constant', 
* 'bit_rate': '256 kb/s', 
* 'channel_s': '2 channels',
* 'channel_positions': 'Front: L R', 
* 'sampling_rate': '48.0 kHz', 
* 'frame_rate': '46.875 FPS (1024 SPF)',
*  'compression_mode': 'Lossy', 
* 'stream_size': '19.0 MiB (2%)', 
* 'source_stream_size': '19.0 MiB (2%)',
*  title': 'Core Media Audio', 
* 'language': 'English', 
* 'encoded_date': 'UTC 2014-12-22 16:00:54', 
* 'tagged_date': 'UTC 2014-12-22 16:04:44'


# Reset current template or post string
If you want to restart a yml configs template string from scratch delete the template key, and value from the yaml file




