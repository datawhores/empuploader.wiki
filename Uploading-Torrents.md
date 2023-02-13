# What are the steps
1. Run prepare mode
2. Optionally Run edit mode to edit the config or run preview mode to see a preview image of upload
3. Run Upload mode

commands should be structured
https://github.com/excludedBittern8/empuploader/wiki/commands-and-args

# Prepare Mode
Example:
1. Normal Example

```
empuploader.py --output folder prepare --torrent mytordir --tracker http:trackerurl --media porndir prepare
```
2. Config File Example

```
empuploader.py --config myconfig prepare
```
# Upload Mode

To get a cookie file 
see: https://github.com/excludedBittern8/empuploader/wiki/Cookies

Example:
1. Normal Example

```
empuploader.py --output folder --cookie mycookie upload
```
2. Config File Example

```
empuploader.py--config myconfig upload
```






