Contained here are ideas for Firefox addons that I hope to make.

### Other
#### Click Recorder
###### Relies on js-ctypes WinAPI screenshot taker to figure out color at coords
* Records clicks
* Wait between methods
  * Wait for color to change (check color interval pref)
  * Time
* Allow pause during recording by pressing a hotkey or something

#### New Tab Page Counter
* Statistics on how many times you open the new tab page and how much time you have it focused

#### CloudTop
* For DropBox, OneDrive, GoogleDrive, and other cloud storage services
* Add along with the download icon, an icon for the file to be opened with default desktop application, or right click menu add option to open wiht desktop application.
  * when selected it downloads the file to temp location and then prompts by checking the associtated mime type extensions, like when u get teh download popup it says open with menu and has some recommended applications. then opens it with that.
* Use OS.File.watch to watch for changes, and as change seen it should be re-uploaded/synced to cloud storage service

#### Awesome Bar Refined History "Better Results"
* https://support.mozilla.org/en-US/kb/awesome-bar-find-your-bookmarks-history-and-tabs?redirectlocale=en-US&redirectslug=search-your-bookmarks-history-and-tabs-awesome-bar#w_changing-results-on-the-fly
 > If you are looking for a specific type of result, like a bookmark or tag, you can speed up the process of finding it by typing in special characters anywhere in the location bar separated by spaces:
 
 >     Add ^ to search for matches in your browsing history.
 >     Add * to search for matches in your bookmarks.
 >     Add + to search for matches in pages you've tagged.
 >     Add % to search for matches in your currently open tabs.
 >     Add ~ to search for matches in pages you've typed.
 >     Add # to search for matches in page titles.
 >     Add @ to search for matches in web addresses (URLs). 
* If add `^` then it should list the matches in order of most recent RATHER THAN the default which is most frequently visited (no point in keeping it freq visit as thats the same as without the `^`) *<<< THIS IS THE IDEA*
* And if nothing highlighted in awesome bar but item in autocomplete is selected, doing a `ctrl` + `c` should copy it like I copied from history
 * Maybe if nothing selected in awesomebar and just clicked in and clicked again to deselect and if `ctrl` + `c` then copy that (which is the current page) as if i copied it from history sidebar

#### Re-Searcher
* Lots of times I type into the url bar and hit enter to search. This uses the currently selected search engine of the search bar. Many times the right one is not selected. So then I go to search bar and change the engine then re-search the term. 
 * So - on change of search engine, check if the currently loaded url is of the pattern of the engine changing away from, IF it is, then re-execute the search with the newly selected search url

#### Font Identifier
- Highlight text and option to "identify font face"

#### Speech to text
* Works for all input fields
* Use google api, options for other api's

#### Google Voice
* google voice alternative, they have this extension from chrome but not for ff

#### Screenshot Tool
###### For Mac API use this: [GitHub :: venj / Cocoa-blog-code/Screen Grab/Screen Grab/AppDelegate.m
###### Moved and continuing work at NativeShot Wiki as of May 7th, 2015
](https://github.com/venj/Cocoa-blog-code/blob/master/Screen%20Grab/Screen%20Grab/AppDelegate.m#L35)
* Allow keypress to take shot
* Allow countdown to take shot (THIS IS IMPORTANT, it allows interaction and then when mouse is hovering or alt+tab menu is showing or something that shows after interaction THEN it will take the shot) (show countdown)
* Allow click to take shot (like all other add-ons)
 * Allow full webpage screenshot
 * Allow full monitor screenshot
 * Allow setting window take shot of (unlike others they make you resize a square, resizing perfectly on a window is hard) (maybe not offer this, see the editor smart window selection tool) (maybe offer both)
* After shot open editor from where they can
 * Save to disk
 * Copy to clipboard (so can paste into their email (ie: gmail) or software)
 * Upload (imgur, photobucket, some other pouplar ones) (default should be anonymous upload) (option for "to account" upload, should be done without having to tap into api, just if logged in with browser it should do the trick)
 * Print
 * Share without needing api login, as long as they are logged in on the browser it will work
   * Twitter, FB, Pintrest, BK etc
 * Edit
   * Crop
    * Select tool (lasso, rectangular, circular, maybe magic wand [sounds hard]) (allow filling, blurring, deleting [delteing makes it transparent] of selection)
    * Actually instead of window selection before hand. Get all windows visible with js-ctypes and get their coordinates on the monitor. Then offer in the editor smart window selecting.
    * Draw arrow (control on weight, allow arrow end/start options, even disabling both so its just a line, end arrow point style)
    * Text blocks (roate, font, sizing)
    * Blur tool (brush, and rectangular select, circular select, lasso select)
    * Regular keyboard shortcuts like ctrl+z for undo should work
* Search similar images
 * Bing, Tineye, Google
* Universal hotkey so works from not just firefox (maybe allow replacing print screen button with this or like ctrl + print screen)
* Also after drawing and stuff done, ulnike lightshot, if the click "upload" or "copy" or etc why close the whole thing, maybe people want to do multiple actions. so maybe make an option to close right away after upload/copy etc or just keep open (maybe long click to keep open but i dont like this long click idea too much)

### Developer Tools
#### Scratchpad - Jump to message
 - In error console when I use console.log or console.info or even Cu.reportError it logs it but i need to often see the messages around this logged message. If I filter then I just can see those messages and not around it. So create and addon that like jumps to a message containing a certain text
- so like a ctrl+f feature
- and/or something that jumps to message of type, it should list all the message types and clicking it should jump there

#### Scratchpad - bookmarks bar
- name is self-explanatory

#### Scratchpad - more useful
 - so like recent files more easily accessed
 - i dont really use the log buttons so much, can hide that, i use filter, should put that at very left, as if on very right it gets cut off as i like to shrink the browser console a lot

### Accessibility
#### Super Drag (My Version) (Call it: FunctionalizedDrag ???)
* Need a more creative/descriptive name.
* The panel should work like in MS Office 2007/2010 as you move further away the panel fades out, but closer to it its very visible.
* I like it, but the drop area for "open in current tab" is very redundant. I would just click if i want to open in current tab. But thought just came to me, what if its a link that usually opens in new window or new tab, then this would be handy, maybe you can detect if its a link that will open in new tab or new window, and if so then replace the "open in new tab" button with "open in current tab". This would be very much smarter!
* Should detect if dragging object is display block, in block elements cannot highlight text well, so should offer a droppable area which copies the text to clipboard.
  * also a droppable which allows you to you to make selection on the droppable

* We also need a droppable area which will copy the text from the link. Links are not able to be text selected so easily, so can you please make a droppable area to copy all text to clipboard.

*Once these functions are there I will DEFINITELY be a user of this addon! The design/look is very pretty. Right now the only feature I use is the drag to search in not currently selected search engine.
* Detect if downloadable, if it is then show common download folders
* On image drag if they drag to save image, then change menu to common folders saved to, or droppable which lets them browse
* Options should be a beutiful html5 panel

### Pagination Shortcut Key
* Like VimFx but adaptive. Instead of using keywords and arrows and stuff, if document is in right to left order then find the next/prev buttons and the one on the right is previous and one on left is next. If document is left to right then button on right is next and button on left is previous.

### Double click to select
* If double click between quotes it should select between it
* If double click a text link it should select the text link

### Password history
* Whenver click that popup to update password, it should keep history of it and show it when we click to show passwords, it should show history

### Profile Password
* Should have option to lock profile with master password, meaning on startup it prompts for master password, and if cannot get it right it will not startup

### gMail Reply to All Forgetter
* If email received and person before forgot to do reply to all, have restore all those feature