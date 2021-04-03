This is still be worked on


## Using Template
> - To use the template system you will need to first download the template you want and save it to a txt file
> - This can be found on the upload page depending on your class
> 
### What are Placeholders
> - Templates will usually generally provide places for things like your description, screens, etc
> - This information is frequently changing depending on the upload
> - placeholders allow you to dynamically alter your upload description while allowing for the use of templates
### Adding place holders
> - Before the template can be used succefully used you will need to put in the placeholders {cover} {title} {thumbs} {tags} {desc} are the main ones
> - See below in other sections for more advanced ones
> - Note: placeholders include the brackets on the left and right side. They are also case sensitive all lower case
> - Each of these can be put in the template as many or as little times as you want. 
> - So for example if a template has a spot where maybe it says *** screens *** you could replace it so it says {images}
> - When the program uploads your torrent it will use your template to generate the description
> - I have provided an example template at example_template.txt


### Video/Audio placeholders
 For advance users I have provided placeholders for mediainfo

 ##### Example Video Info
``
```
'video': {'bit_depth': '8 '
                        'bits',
           'bit_rate': '12.0 '
                       'Mb/s',
           'bit_rate_mode': 'Variable',
           'bits__pixel_frame': '0.434',
           'chroma_subsampling': '4:2:0',
           'codec_id': 'avc1',
           'codec_id_info': 'Advanced '
                            'Video '
                            'Coding',
           'color_primaries': 'BT.709',
           'color_range': 'Limited',
           'color_space': 'YUV',
           'display_aspect_ratio': '16:9',
           'duration': '10 '
                       'min '
                       '14 '
                       's',}
```

> - Note the example above is not an extensive list of all the possible values
> - You'll have to look at the json in the video: and audio: sections to get a better understanding of what values you have avaluable
> - To utilize for example duration  as a placeholder I would have to put this into the template {video.duration}
> - When the torrent is posted that would be replaced by 10 min 14 via the template
> - Another example would be {video.display_aspect_ratio} 
> - When the torrent is posted that would be replaced by 16:9 via the template

### Images placeholders
 For advance users you can use static images as placeholders
 
> - You will need to provide the --image argument via config or commandline 
> - Each image must have a unique name within the imagedirectory
> - Note: Unique name excludes the path so /img/imgs2/myimage and /img/imgs/myimage is not allowed. Both of those must
> have a unique name so /img/imgs/myimage2.jpg  /img/imgs2/myimage2.jpg is allowed
> - I would recommend using short and informative names
> - Any nested of directories is allowed within the imagedirectory
> - to access an image utilize {image.[name of image]} as the placeholder

##### Example
>- I have an image called myimage2.jpg 
>- to use this image I would have the placeholder {images.myimage2.jpg}