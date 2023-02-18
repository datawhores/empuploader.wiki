# What are the steps
1. Activate Virtualenv
2. Run prepare mode
- Optionally run edit mode to edit the config
- Optionally run preview mode to view a preview of upload
3. Run Upload mode


# Activate virtualenv
You must be in the empuploader folder
## Linux
source env/bin/activate

## Windows
.\env\Scripts\activate


# Prepare Mode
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

For more details on commands/args

https://github.com/excludedBittern8/empuploader/wiki/commands-and-args





