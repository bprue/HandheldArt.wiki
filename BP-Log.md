**September 19th**

Added pod for SDWebImage. https://github.com/rs/SDWebImage

If all goes well, this is what we'll use to load images based on their urls, which are in turn loaded from the Omeka JSON. I have tested this by hardcoding in the url of one image, and loading that image as a cell in the SingleItem table view controller. 

However, I'm now redoing the SingleItem page as a simple ViewController rather than a TableViewController. It was originally a TableViewController because I was implementing expanding cells to reveal info about an item (e.g. click "Title" to view the title) but this is unnecessary because there is only a small amount of information about each item. Additionally, it will (hopefully) be easier to properly scale each image in a normal ViewController. 