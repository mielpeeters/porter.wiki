# Directory Structure
The structure of the input image directory should be as follows:
```
.
└── selected-folder
    ├── image_2.jpg
    ├── imageee.jpeg
    ├── imagee.png
    └── image.jpg
```
Meaning you need to create a folder for an item on the site (`selected-folder` in this example). In that folder, you add the original images that need to be converted (`image.jpg` etc in this example).

# Output Structure
The output directory you choose will probably be the `portfolio/images/` directory, where `portfolio` is the local folder where your development site is stored.

Thus, you need to go to the `portfolio` folder, and then inside that one select the `images` folder. The program will then create a new folder inside of this `images` folder, which corresponds to `selected-folder`, defined above. 
Afterwards, if you run the PorterSite section, the images will be linked to automatically in the resulting `html` file (if it is located in `portfolio` directory).
