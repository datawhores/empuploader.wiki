# What are the steps
1. Run prepare mode
- Optionally run edit mode to edit the config
- Optionally run preview mode to view a preview of upload
3. Run Upload mode

Below you will find some example of some very basic commands

For more details about commands/args: https://github.com/excludedBittern8/empuploader/wiki/commands-and-args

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






