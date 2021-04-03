# What is this
* A config provides an easy way to load multiple settings with just one commandline arguments.
* Most of what you would enter in the commandline i.e --media --data etc, can be instead enter via the config file

* Example config is provided in repo
https://github.com/excludedBittern8/empuploader/blob/master/empupload.conf

* Please read the uploading torrent page for instructions on what information is required
* the commandline arg name i.e data vs --data corresponds together

## Example of running empuploader with a config
empuploader.py --config myconfigfile -prepare

## Temporary Changes to Settings 
* If you want to make a temporary change to your settings you can use the commandline arguments
* empuploader.py --config myconfigfile -prepare --data newdata
* The newdata folder will replace whatever setting we had in

