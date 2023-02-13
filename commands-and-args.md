## command/args
Please read the wiki for example commands and how to run: https://github.com/excludedBittern8/empuploader/wiki

Read the next section for general guidelines

- python3 empuplpader {global-args} [mode] {mode-args}

### global args
Args that appear before the mode, and they apply changes in multiple modes


`
--config  [optional]
 ```
   path to config file
   Note: Config file negates any required args
   Note: If a arg is passed with config arg set, the arg is given higher priority then        any config args
 ```


--cookie [required]
 ```
cookie File for preview and upload mode
 ```


--template [optional]
 ```
Template file for creating desc string
 ```


 --output [optional]
  ```
   prepare mode: Path to dir or a yml/yaml terminated path to store text file
   other modes: full path or dir where a previously created yml or yaml is stored
 ```
 
 --output [optional]
  ```
   prepare mode: Path to dir or a yml/yaml terminated path to store text file
   other modes: full path or dir where a previously created yml or yaml is stored
 ```

### prepare mode args
These are for prepare mode only
--media [required]
```
Directory to retrive media files
```

--torrent[required]
```
Directory to store torrent files
```

--picdic[optional]
```
 Path to store output mediafiles Stored in
```
 
--tracker[required]
```
 Your tracker announce url
```

--cover[optional]
```
 set a preset image to use for cover image
```

--images[optional]
```
 scan a directory for images
```

--exclude[optional]
```
   file patterns for dottorrent to exclude
   Can be passed multiple times 
   regex match
```                       
--manual
```
 Manually select which files to include
  ```
## edit mode args
```
Edit Mode only has global args
```

## preview mode args
```
Preview Mode only has global args
```
## upload mode args
```
Preview Mode only has global args
```