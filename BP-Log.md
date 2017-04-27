**April 23 to April 29**    
* Fixing up all remaining bugs and small warnings.    
* Added in checks to make sure JSON queries don't return nil (basically check to make sure info is there before trying to do something) to Enduring Ideas page   
* Fixed constraints on About HHA page   
* Changed image long-press from "Image saved to device" to an alert asking the user if the want to save and giving options "save" or "cancel"
* Last meeting scheduled for April 28th at 1 PM.    

**April 16 to April 22**    
* Added in error-checking, to make sure the application doesn’t crash when certain information isn’t available. For example: check if a search query is !nil, then perform task. Otherwise, have a default setting for blank sections.    

**April 9 to April 15**    
* Reformatted enduring idea page by splitting up the description HTML text (check for key phrases – split text into substrings – enter each string into its respective section). This made the page look a bit nicer and easier to follow overall.    
* Removed redundant section for Unit Plans (pdfs available at the bottom of page, no need to have their titles earlier in the text)   
     
**April 2 to April 8**   
* Adding image to Single Collection Description page (right now it's just a short text description about the museum. It would be neat to maybe have a photo of the actual museum/gallery in this spot. Not sure how to add that to Omeka...need password!)   
* Getting rid of all my random useless test comments throughout the code, cleaning everything up and adding more documentation for future users   

**March 26 to April 1**   
* Worked on improving navigation throughout the app. Instead of having a menu button in the top left of every page (that would open the lefthand-side navigation panel) I added in a back button to return to the previous page.   
* Trying to figure out how to change text size depending on what device is being used (don't want giant text on a tiny screen or vice-versa)  

**March 19 to March 25**  
* Went through and removed most of the warnings in the app. They mostly related to mismatching constraints/frames (basically, I had manually added constraints on images, buttons etc. that didn't match the automatic placement - a harmless problem but caused a lot of warning messages). There were also a few random variables I had created and never used/removed later, so I got rid of those. 

**March 12 to March 18**   
* Removed "enlarge item/download item" buttons. Now, you simply click the image you want to enlarge/zoom, and long-press that image to save it 

**March 5 to March 11**    
Spring break! 

**Feb 26 to March 4**   
Met with team to demo the app. To do list after discussion:    
* Improve navigation through the app   
* Reduce number of buttons (ex. use long-pressed detection for image downloading instead of a separate button)   
* Separate/add details to text sections so they're easier to read   
* Work on overall design of the app    
* Clean up documentation for future users   

**Feb 5 to Feb 24**   
Haven't updated this log very recently, but the app is now ready for its first full demo!  Since last updated, I have completed the following:  
* Added a random item viewer to the home page, with full metadata   
* Fixed up the zooming capability and replaced close-button with back-button (close button kept getting in the way when trying to zoom)  
* Added download to device button (at first, had images save when image was long-pressed. Either is now possible depending on what reviewers think is better)   
* Added a pop up notification to let user know the image has been stored to their photo album 
* Fixed HTML parser so the huge blank spaces at the beginning are gone  
* Detect unit plan pdf links, added webview to view unit plans!!!   
* Made gallery viewers way faster! (Basically, previously, the app was loading and storing all of the image urls, THEN setting them to the cells' UIImageViews. Now, it grabs and loads urls as the cells load, so the user can view some items while others are still loading)   
* Removed drop down cells from the About page and replaced with simple description of the app  
* Removed some unnecessary view controllers, joined the single item page view controller for random item/collection items/enduring idea items.  

I think that's everything!  

**January 29 to February 4**  
* TO DO:  
* Parse HTML in Enduring Idea text (open/download unit plans as PDFs)   
  To do this, need to detect the following:   
  ![](http://i65.tinypic.com/lkyrq.png)  
  Grab that url, specifically the item number at the end XXX 
  Then go to: http://handheldart.cas.sc.edu/api/files?item=XXX.   
  This will take the app to the files page for that Enduring Idea unit plan, which has a direct link to the pdf. This pdf link is what we need, so we'll search through the json to get it!   
  From there follow this: http://stackoverflow.com/questions/26883816/open-pdf-file-using-swift

* Randomize home page item
* Further image downloading research...so far no luck. I might be searching it wrong because most of what I've found involves downloading the image from the web into the app - rather than downloading the image from the app onto the device. Alternatives? 

**January 22 to January 28**   
* Worked on documentation and cleaning up code 

**January 15 to January 21**   
* Zoomable view & metadata now works for single items in both Enduring Ideas and Collection galleries  
* Working on image downloading - haven't pushed to repo yet because it's still somewhat broken  

**January 8 to January 14**   
* Metadata now appears for the single items in Enduring Idea galleries.   
* Each Collection page now has the description of that gallery's descriptions (from HHA website).   
* TODO (as discussed in last meeting):    
1. Zoomable view for each single item  **//zooming functionality works for Enduring Idea single items!!**
2. Ability to download an image to device  
3. Add citations to metadata **//looked into this - citations seem to be automatically generated based on access time - realized students might want different citation style guides (APA? MLA?) so possibly better not to have citation at all**
4. Parse HTML in Enduring Idea text (open/download unit plans as PDFs?)  
5. Fix activity indicator constraints for Browse Collections page **//COMPLETE**

**November 6 to November 12**   
* Omeka/HHA website is currently down so I am unable to work on anything related to the galleries at the moment. So in the mean time I am exploring the settings page, particularly creating a slider that increases/decreases font size for all view controllers.  
* Nov 9th update: Omeka back up and running.  
* For Browse Collections & Browse Enduring Ideas: Galleries now load, and you can click on a cell in the gallery to view a larger version of that item. Currently, the Collection gallery only loads the first 6 items in that gallery (this was intentional so it would be faster. Will change later). **To do:** add metadata about each item so that also pops up when you click on a single item.   
* Completed: added UIActivityIndicator (basically a loading symbol) for both gallery pages. Now, while gallery loads, users will know the app is working instead of just frozen. 

**October 30 to November 5**  
* Enduring idea description text is now just text - all HTML tags parsed out. (Will need to figure out how to separate description, unit plans, etc. but for now it is readable and looks okay.)   
* Enduring idea gallery now loads images from Omeka!! There is a working gallery! WOO! Currently it is a single gallery page with 2 columns and vertical scrolling. It is also fairly slow to load.   
  -To do (short term): Look into separating gallery into 2x3 pages, perhaps this will make it faster because it's loading less images at once.   
  -To do (long term): Currently images are not being stored across enduring ideas, so if a user views the Aging gallery, then Beauty gallery, then goes back to Aging, the Aging images load all over again. I think Core Data would store the images for an entire app use... but this would require tons of restructuring (I think) and what we want right now is a working app. Maybe this is a Spring semester task.


**October 23 to October 29**  
* Updated Xcode, which now uses Swift 3. Converted everything to Swift 3, fixed errors, now compiles and builds successfully again.
* **To do:** Enduring idea descriptions match text of description in JSON exactly -- need to parse out html commands and only get text....   
* Attended staff meeting. HHA team updated everyone on status of apps. Passed around 2 devices with the current app. 

**October 16 to October 22** 

* Enduring ideas names and descriptions (for a single Enduring Idea page) now load from Omeka. 

**October 9 to October 15**

Complete: 
* Updated "Browse Collections" cells so that only the names of collections are shown (remove texts like "Sarah Funk and Molly Carlson" or dates, etc) 
* Figure out how to scale images based on a given width. (Example: if original image is 500 wide by 100 tall, and we need it to be 100 wide, it should automatically determine the proportional height to be 20 tall. Keep ratio) - Complete mostly... There is no easy way to do this so it is much simpler to just set the height of the image. The image is still scaled accordingly and stays within constraints. 

TODO:
* Link Browse Collection/Enduring Ideas cells to actual pages... so actually have it go to the appropriate page once you click on a cell 

**September 25 to October 1**

Updating documentation for each view controller class, so that it is easy to tell which code belongs to which screen in the storyboard. 

Adding SwiftyJSON to OurTableViewController.swift, the View Controller for Browse Collections. This will allow the Collections cells to be populated with data from the HHA API, and from there I will load background images for each cell based on the first item in each collection.

It would be nice to rename the classes so they fit with the name of the page (for example rename this class to BrowseCollectionViewController) but I'm not confident I can do that atm without messing up another part of the code, so I'll wait on that. 

**September 18 to September 24**

Added pod for SDWebImage. https://github.com/rs/SDWebImage

If all goes well, this is what we'll use to load images based on their urls, which are in turn loaded from the Omeka JSON. I have tested this by hardcoding in the url of one image, and loading that image as a cell in the SingleItem table view controller. 

However, I'm now redoing the SingleItem page as a simple ViewController rather than a TableViewController. It was originally a TableViewController because I was implementing expanding cells to reveal info about an item (e.g. click "Title" to view the title) but this is unnecessary because there is only a small amount of information about each item. Additionally, it will (hopefully) be easier to properly scale each image in a normal ViewController. 