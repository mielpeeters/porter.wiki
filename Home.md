Welcome to the porter wiki!

# Template File Format
This file should have the `.html` file extension.
You should start from the current `index.html` file, and add _exactly one_ "ITEMS" on some new line, where the new items need to be placed.
example:
```html
...
            <div class="item">
                <div class="bar clickable">
                    ...
                </div>
                <div class="content">
                    ...
                </div>
            </div>

            ITEMS
            
            <div class="item">
                <div class="bar">

                </div>
                <div class="content">
                    <div class="scrollmenu" style="height: 90%">
                    </div>
                    <div class="porjecttext">
                        <p></p>
                    </div>
...
```

# Declaration File Format
This file should have the `.toml` file extension.

structure:
```toml
["Item Name"]
year = 1234
colours = ["#eeff93", [123, 321, 123]]
images_dir = "images_directory"
images = ["image1", "image2"]
measurements = [1, 2]
description='''
Some description.

A
This will be on the same line as "A".

This will be on the next line


There will be one empty line above me.
(Thus: leave two empty lines for an empty one, and one for a new line)

**these three words*** will be bold

*these three words* will be italic.
'''

```

- `images`: a list of image names, without file extensions
- `description`: a mardown formatted description, see above for formatting rules
- `measurements`: either a list of 2 elements, or nothing (will result in '-')
- `colours`: list of colours, where a colour is either a hex string "#123123" or a list of three numbers: RGB: [r, g, b]

The rest is self-explanatory.