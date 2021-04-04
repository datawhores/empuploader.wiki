# What is this for
* You may want to add the information like the runtime or maybe the resolution to your upload descriptions. 
* To accomplish this we can use a placeholder
* Read: https://github.com/excludedBittern8/empuploader/wiki/Template:Customizing-Your-Upload for more info on placeholders
* The benefit is that this information is dynamically generated so we don't have to manually enter it for different torrents

# Information Available
* If your familiar with media-info on other site the placeholders are similar to what you would see in a torrent description for a movie or TV show
* Below you will see an example of some of the information available to you via an example movie
* On each line you will see text in the format key:value
* key is the information we want returned, and value is what was returned for this example movie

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

## Format of Placeholder
* Lets say we wanted to upload the torrent above the audio codec is AAC
* We want to put hte audio codec into are torrent descriptions. 
* We could hardcode  that into the template, but we have hundreds of torrents to upload. 
* A Better way would be to use a placeholder, and have the program dynamically generate that information
* The line with that information is 'format': 'AAC',  within the audio section
* Syntax for the placeholder  would be {audio.format}
* audio tells the program we are looking for audio information. Then format tells us what audio information we are looking for 

## Template
*  Continuing the above example, we can find a place were we want the audio codec in are torrent descriptions
* Put the correct format the example we had appove was {audio.format}
* Then the audio format we be put there when we run prepare, based on the file or directory we selected



# Running the command
* No direct changes needed to add media information when preparing
* Just make sUpdating your Template
ure to put the desired placesholders in your template and pass the --template option
Example
* empuploader.py -prepare --config --template mytemplate









