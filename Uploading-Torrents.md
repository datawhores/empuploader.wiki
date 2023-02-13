# What are the steps
1. Run prepare mode
2. Optionally Run edit mode to edit the config or run preview mode to see a preview image of upload
3. Run Upload mode



# Prepare Mode
## Required Args
### global Args
Note: These args must appear before the word "prepare"
* --output directory where yml should/are output

## prepare mode args
* --torrent ; Path where torrentfile will save
* --tracker; personal announce
* --media;Directory to retrieve files/folders

## Optional
### global Args
None

## prepare mode Args
* --batch Seperate a folder into seperate entries for upload"
* --picdir folder to store thumbnails, default is to store in tempory folder
* --cover use a preset image for cover rather then generating a gif
* --images folder with static images for injecting into a template
* --exclude file pattern to pass to dottorrent, note this is limited to file extensio

## Running the Command
empuploader.py --output folder prepare --torrent --tracker --media

# Upload Mode
## required Args
### global Args
* --output directory where yml should/are output
* --cookie path to cookie json, required to properly generate a preview

### upload Args
None

## optional Args
### global Args
* --template path to a python template file

### upload Args
None

## Running the Command

empuploader.py --output folder upload






