Contained here are ideas for Firefox addons that I hope to make.

#### Clipboard Manager
* Get inspired by these apps
  * For mac - https://www.producthunt.com/tech/paste-2
  * ClipCube for Windows

#### Spoiler Remover
* https://www.reddit.com/r/FirefoxAddons/comments/44d3ro/looking_for_an_addon_that_removes_spoilers_from/

#### Paste & Go in New Tab
*Context menu in tab strip should have a context menu item "paste & go in new tab". As this is an extremely common feature. I copy a url and more often then "paste & go" in the url bar for the current tab, i open a new tab first then do "paste & go". should recommend to moz to make this a built in feature.
If "paste to this tab and go" should probably focus it.
* collab with https://addons.mozilla.org/en-US/firefox/addon/paste-to-tab-and-go/
* this paste and go is most used menu item, it should be top most item, not in middle its hard to find

#### Screencast addon
* Instead of using NativeShot screenshot API I think i should use other native APIs
  * Windows
    * COM DirectShow - http://stackoverflow.com/questions/1129342/how-do-i-encode-video-in-visual-c
  * OSX
    * CoreFoundation - http://stackoverflow.com/questions/29351740/issue-capturing-screen-with-fewer-frames-in-osx-using-avfoundation-framework https://developer.apple.com/av-foundation/
       * AV Foundation Reference (OS X) - https://developer.apple.com/library/mac/navigation/index.html?filter=avfoundation#section=Resource%20Types&topic=Reference
       * AV Foundation Reference (iOS) - https://developer.apple.com/library/ios/navigation/index.html?filter=avfoundation#section=Resource%20Types&topic=Reference
  * Linux
       * Maybe example of this: https://developer.apple.com/library/mac/samplecode/From_A_View_to_A_Movie/Introduction/Intro.html#//apple_ref/doc/uid/DTS40009025 from http://stackoverflow.com/questions/743107/cocoa-screen-capturing
    * dont know yet
* Upload to Youtube option
* Also support upload straight to twitter

#### Hotkey GUI
* A nice html5 app that shows keyboard layout, and the currently hotkeys bound to it, so people can quickly see what hotkeys there are, and also disable them if they want. Idea inspired by this addon: https://addons.mozilla.org/en-US/firefox/addon/disable-f12-shortcut/?src=cb-dl-hotness (this addon is specificaly for f12 key which has limited use)

#### New line char splitter on paste of url to urlbar
* When paste & go text that is urls seperated by new line characters in URL Bar, if each one is a url, then it loads the first url in current tab, and the next ones in consequent new tabs
* For paste, just open new tabs with them pasted, dont go by automatically
* Also allow copying multi links from selection, use code from this 2010 addon: https://addons.mozilla.org/en-US/firefox/addon/copy-links/

#### OS Icon Maker
* HTML5 App
* Take single or tell user sizes needed for iconset, and make ico for Windows, icns for OSX, and PNG iconset for Linux.
  * For linux it will have to be installed to the `/share/` folder, so a name is returned to user. for ico or icns, a file is returned.

#### Youtube add to play list, delted video helper
* When add to play list, record the hash and title, and in future if user comes across it (either by visiting that page, or inthe playlists page where the vid is listed and shown as deleted, see screenshot below), it should tell them the title. Youtube doesnt even show the title after the video was deleted or made private, or lost for any other reason. This way we can help the user find another replacement video.

![screenshot of shown deleted/privated vid](http://i.imgur.com/M6gBqAG.png)

#### Clipboard
* A Micorsoft Office like clipboard which keeps history of all your copies (to a limit) and is in a floating always on top window so user can click it to re-paste stuff from their history

#### Topick
* Global hotkey - on press, it will toggle the always on top of the currently focused window (windows and linux ok, i need to find a way on osx, right osx can only toggle top most on the the process running the script)
* Always on top addon cross platform and for all windows running
* Use CUI mockup:

  ![](http://i.imgur.com/7H0iz0I.png)
* If check app line, then all of its windows are made top, and all future opened windows are made top
* Next to app name show the PID in case they have multi-instnaces of the same app running
* If panel is open anytime user starts typing focus goes to the filter/search input (use nice fading and moving transitions when showing filtered results)
* When open app drop down to show windows, have two groups, at the top should be all the checked ones, alpha sorted, then below these should be all the non-checked ones alpha sorted (dont resort dynamically as user checks stuff, as they probably expect to see things in same spot, only resort on drop down open)
* Global OS hotkey to toggle current window always on top

#### WebShot
* Based on NativeShot editor and this awesome addon here: [AMO :: Screenshoter](https://addons.mozilla.org/en-US/firefox/addon/screenshoter-fixed/)
  * Screenshoter has everything, png, jpeg quality
    * Con: it saves instantly has no editor
    * Con: when doing selection, when move mouse to edge it doesnt scroll the page
    * Pro: Firefox only
    * Con: Original author is MIA so possibly no feature support? Not sure, maybe the fixer author supports
    * Con: No upload or print functionality, just copy/save quick/save browse
* My plan is, like NativeShot, it makes the subject the canvas, so we make the whole website the canvas
  * With options for "Select Complete Page", "Select Visible Portion", "Make Selection"
* Definitely needs NativeShot's "Select Window" feature but for "Select Element", that's the whole reason I needed to get Screenshoter addon, because I needed to get a selection that was complete webpage, but just the long block element, which I cropped out in photoshop

#### CSS Inliner
* Limited use but there are some use cases, low priority but it would use `nIDOMUtils`

#### App Launcher New/Home Page
* When new tab opened, focus starts in url bar, and no autocomplete results are shown, so show a panel with iframe with docshell swap of about:newtabpage which shows the top sites etc
* On the empty new tab, lay out all the launchers with icons as about:about does
* Allow hiding default/system apps (apps are about: pages) and default apps are about: pages that ship with firefox
* On empty new tab page also bring in the tab strip from about:home
* Allow OS pinning, like exe's and documents that on click launch with the dfault application, so allow people to drag drop stuff onto it, and customize the image/icon for it
* This idea of mine was inspired by: http://www.ghacks.net/2015/04/10/firefox-may-get-a-unified-search-and-address-bar-soon/

#### Simple User Agent Spoofer
* Using CUI view, with select boxes for browser, browser version, os, etc. Use reference: http://mdn.beonex.com/en/Gecko_user_agent_string_reference.html

#### Im Feeling Lucky/Ducky
* Before Firefox 4 if you typed in a non url in search bar it would take you to the Google "Im feeling lucky" result, or if too vague it would show listings
* This addon restores it with this:
  * DuckDuckGo - https://duck.co/forum/thread/4698/google-s-feeling-lucky
    * Type `\` before search term and it will open first result
    * Can also do bang searches but thats not necessarily first result `https://duckduckgo.com/?q=!ducky `
  * Google - http://www.groovypost.com/howto/howto/firefox-4-im-feeling-lucky-addres-bar/
    * Always go to im feeling lucky result even if search terms are vague: `http://www.google.com/search?btnI=I%27m+Feeling+Lucky&ie=UTF-8&oe=UTF-8&q=`
    * If search term is vague then show listings: `http://www.google.com/search?ie=UTF-8&oe=UTF-8&rls=org.mozilla:en-US:official&client=firefox-a&sourceid=navclient&gfns=1&q=`

#### Tooltip Hints
* When user clicks into url bar show them the secret keys: https://support.mozilla.org/en-US/kb/awesome-bar-find-your-bookmarks-history-and-tabs?redirectlocale=en-US&redirectslug=search-your-bookmarks-history-and-tabs-awesome-bar#w_switch-to-tab
* When user clicks in search bar show them the ctrl+arrow key to switch hint: http://www.ghacks.net/2015/06/26/how-to-switch-between-search-engines-in-firefox-easily/#comment-3442658
* Hints are shown till user checks "dont remind me anymore of this hint"

#### Save page sync to device
* Allow saving website, it will then be available for offline reading, and if synced to device can be read there too offline

### Theme Based
#### Convoy
* An addon to set this up perfectly picture perfect: https://www.reddit.com/r/firefox/comments/34kg8e/rfirefox_monthly_customization_contest_1/cr0xtyd
* C:\Users\Vayeate\Downloads\convoy.png

#### MarciiF Australis Menu Mod
* Land it as an addon or theme: https://gist.github.com/Noitidart/2d6c1ea7fcb12d4f3c8d
  * See Comment 1

### Other
#### Audio Recorder
* From tab
* From system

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
#### Australis Menu Item Zoom
* Enlarge the Australis menu as I get complains things are too small

#### Cell-to-Desk
* Stream cellphone texts and voice to dekstop
* Allow texting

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