# First Step Prepare

## What is this step for?
This steps prepares all the information needed for upload. Part of this process means prompted the user for information about the torrent

## Required Args
* --torrent ; Path where torrentfile will save
* --data ; Path where json will be save
* --trackerurl; personal announce
* --media;Directory to retrieve files/folders

## Running the Command
empuploader.py --torrent torrentdir  --data txtdir  --trackerurl announceurl --media mymediafolder -prepare

## Enter Information
* These are the questions that will be asked

### Title
* You can press tab here for an auto suggestion. This is the Title that will Appear on the Site

### Tags
* 8 Tags are required but you can enter as many as you want, you must seperate them with spaces

### Category
* Comes with autofill to activate press tab, and a list of categories will appear
* Alternativey suggestions will appear as you type

### Description
* Allows for multiline inputs
* To "enter" or submit you must press esc+enter

# Second Step Upload

## What is this step for?
* After the prepare step is ran on a directory of folder. You can utilize this to upload that torrent to emporium
* If needed you will be ask what to do if dupes are detected

## Required Args
* --data ; Path where json are be save
* --media;Directory to retrieve files/folders
* --username; empornium username
* --password; empornium password

## Running the command

empuploader.py  --data txtdir --password mygoodpassword --username itsasecret -upload

## Upload Not Appearing

* Program Doesn't error out but upload still doesn't appear on profile? 
* Check your program directory, and look at the file call final.jpg
* This file will show a picture of the result after click the "submit" button
* Utilize this to see if you made a mistake for example not including 8 tags, or if your other information is not correct