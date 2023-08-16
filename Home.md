Welcome to the porter wiki!

# Sections
- [[PorterSite|Site]]
- [[PorterImage|Images]]

# Tutorial
## 1. Convert Images
- prepare your images:
  - rename all the images you want to add to recognizable names (example: `DSC_20171223_1337.jpg` to `begin.jpg`)
  - make a folder for each of the items you want to add, give it a name that corresponds with the item (example: `kleurInInterieur`)
  - move all of the images that will go in that item to the newly created folder
  - do this until all images of all new items are arranged
  - result: 
    ```
    .
    ├── item-1
    │   ├── ball.jpg
    │   ├── tree.jpeg
    │   ├── bark.png
    │   └── cat.jpg
    └── item-2
        ├── book.jpg
        ├── yellow.jpeg
        ├── screw.png
        └── dog.jpg
    ```
- go to PorterImage (click on the link "click to go to images")
- select one of the folders you created (for example `item-1`)
- select the output directory, which is probably `portfolio/images`. `portfolio` is the location on your computer where your site is stored (the folder you open when editing your site in VSCode)
- click `Convert Images!` and wait!

Do this for all of the item folders you created

## 2. Build your site
- create a template HTML file:
  - copy the existing `index.html` file (in the `portfolio` folder on your computer) to somewhere you will remember.
  - edit the copied file, and add "ITEMS" between two `<div class="item">` elements, this indicates where Porter will add the new items
- create the declaration TOML file:
  - create a new file (probably easiest in VSCode) with the `.toml` file extension.
  - for each new item, add a line with `["NAME"]` where NAME is the displayed name of the item (example: `["Offday"]`)
  - for each new item, add the required information (`year = ...`, `description=...`, ...) (see [[PorterSite|Site#declaration-file-format]])
    - `images_dir` corresponds to the `item-1` directory name you created earlier
    - `images = [...]` contains the recognizable names you chose earlier, without extensions such as `.png` (`ball.jpg` becomes `ball`)
- select the output, probably `portfolio/index.html` if you want to directly overwrite the original.
- if you want to change the ordering, open the newly created file in VSCode and move around the items and/or images to your liking.
