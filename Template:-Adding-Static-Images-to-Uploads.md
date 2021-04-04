# What is this for
* You may want to add custom images to your upload. Images for actors, or maybe a studio image to your upload descriptions. 
* To accomplish this we can use a placeholder
* Read: https://github.com/excludedBittern8/empuploader/wiki/Template:Customizing-Your-Upload for more info on placeholders

# Naming Images in your Directory 
* Please Give all your images a unique name
* Any Nesting of Folders is Allowed
* Image Names must be unique regardless of were in the folder they are

# Updating your Template
* You don't need the image tags as they will be appending by the program
* locate where you want to input the image within your template
* Write {images.name.of.image}
* For example I have an image named /imagdir/emp.jpg
* I would find were I want to insert that image in my template and write {images:emp.jpg}

# Running the command
* Run your preferred command to prepare torrents
* append the images command

Example
* empuploader.py -prepare --config --images myimagesdir --template mytemplate









