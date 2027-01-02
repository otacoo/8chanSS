### v2.9.1
*2027-01-02*

- Fix a bug with the **CTRL + Q** shortcut preventing the QR from being toggled manually

## v2.9.0
*2027-01-01*

- **New option:** Show Video Icon on Thumbnails (General > Media)
  - Will show an overlay over the thumbs for video files
  - Can be disabled for the catalog

- *Catalog Links* option will now also work for the links in the Boards list page

### v2.8.1
*2026-12-30*

- Fix for Oekaki images not being saveable with *Randomize Filenames* enabled

## v2.8.0
*2026-12-21*

**New option:** Randomize Filenames (General > Site)
  - Enabling gives picked files a randomized 64-char filename before upload

That's it. ᕕ( ᐛ )ᕗ

### v2.7.4
*2026-12-13*

- Removed forced z-indexes on most elements
- Sticky QR will now adjust to bottom header option

### v2.7.3
*2026-12-11*

Removed `:has` CSS rule that may be causing slowdowns (as in #21 by @Nostramadeus):
- The Thread Watcher no longer colours (You) rows in red
- The site's own (You) marker is shown again

**Performance:**
- Thread Watcher: less background work on every page change
- Enhanced Links: new posts are only checked for supported links and the scan stops when the link options are off
- Image Hover: turning it off stops any background work
- Scroll position is saved when scrolling stops instead of constantly while scrolling

### v2.7.2
*2026-11-18*

PR by @Nostramadeus in #20:

- **New option:** Hide Mark as Read Buttons (Thread Watcher menu, off by default)
- The remove (✕) button is vertically centred again
- Last-page numbers are bold as well as red
- The page number now comes before the unread count (`[1] (9) title` was `(9) [1] title`)

**Fixes:**
- Thread Watcher: page numbers no longer disappear when a row's unread count clears

### v2.7.1
*2026-11-15*

**PR by @Nostramadeus in #18:**
- Favicon will again change to show new posts and (You)s
- The Unread Counter remembers the last reply you read per thread

## v2.7.0
*2026-11-15*

- **Highlight (You)s in Red** is now always on; the option was removed
- Rounded corners now also apply to highlighted menu rows

**Performance:**
- Link thumbnail previews (Enhanced Links) reuse one element, so hovering YouTube/Twitch links no longer forces a layout per hover

PR by @Nostramadeus in #17:

- **New option:** Show Page Numbers (Thread Watcher menu, off by default)
  - Shows the thread's page as `[3]` before its name
  - **Sub-option:** Show Page Count (`[3/25]`), only shown while page numbers are on
  - Turns red when the thread is on the last page of a full board
  - One `/<board>/v2/catalog.json` request per watched board every 5 minutes, shared across tabs
 
## v2.6.0
*2026-10-30*

**New option:** Unread Counter in Tab (General > Thread)

**PR by @Nostramadeus in #16**:
- Thread Watcher rows are now a single line each, shortened with `...`, with the current thread shown in bold
- Threads that have 404'd are greyed out
- **New option:** Auto remove 404 threads (Thread Watcher menu)
- **New option:** Highlight (You)s in Red (Thread Watcher menu)
- **New option:** Show Refresh Button (Thread Watcher menu)
- Removed the hidden remove-button column

**Changes:**
- Some of the Thread Watcher options now live in the Thread Watcher's own dropdown menu:
  - Show Refresh Button
  - Show Board Tag
  - Auto remove 404 threads
  - Highlight (You)s in Red
- Removed *Auto Watch Threads You Reply In* option as it's now a native option in the TW
- Rounded sub-menu corners too when using the *Rounded Corners* option

**Performance:**
- Thread Watcher cells do far less work on every page update (skip needless entity decoding, redundant attribute writes, and stop observing the page when no live option is on)
- Highlighting (You) posts no longer uses costly `:has()` CSS selectors
- Image Hover reuses its one preview element, so rapidly hovering thumbnails no longer forces a full-page layout on every hover

## v2.5.0
*2026-10-29*

- **New option:** Show Board Tag (General > Thread Watcher)
- HTML entities in the Thread Watcher will now be correctly decoded again (Styling > Misc > Apply 8chanSS fixes)
  - E.g. `Imageboard&apos;s` -> `Imageboard's`

### v2.4.1
*2026-10-27*

- Fix Auto Watch options on Firefox

## v2.4.0
*2026-10-27*

**PR by @Nostramadeus in #15**:
- **New Option:** Auto Watch Threads You Reply In (General > Thread Watcher)
- **New Option:** Auto Watch Threads You Create (General > Thread Watcher)

**Changes:**
- Removed *Beep on (You)* option; now part of the native script
- *Remember Comment Draft* will now also work for the Index/Catalog posting form

**Fixes:**
- Up/Down arrows will no longer have the Sidebar margins applied when in the Index or Catalog
- Smaller TW font works again

## v2.3.0
*2026-10-22*

- **New Option:** Quote Threading (General > Thread)
  - Replies are nested under the post they quote instead of being shown in order
  - New shortcut: `SHIFT + T` toggles it
- **New Option:** Hash Navigation (General > Thread)
  - Adds a `#` link next to quotes and backlinks to jump straight to the post, highlighted by the site itself

**Fixes:**
- Fix text selection in posts being broken by the site's post decoration (Misc > Apply 8chanSS fixes)
- Fix link thumbnail previews (YouTube/Twitch) being able to open outside of the viewport
- Fix Sauce Links staying on the page after the option was turned off

**Performance:**
- Enhanced Links do a single DOM query per page update instead of... seven
- Improve rendering of Sauce Links
- Improve Settings menu injection

### v2.2.1
*2026-10-15*

- **New option:** Remember Comment Draft (General > Thread) 
  - Saves comment draft into localStorage, per thread, until sent or deleted
- Fix quote tooltip showing below other elements (z-index)

## v2.2.0
*2026-10-14*

- **New Shortcut:** `ALT + T` toggles the Thread Watcher
- **Removed:** Catalog thread hiding with SHIFT + Click is now the native site's job; keyword filtering still available
- Hover media previews now use the site's own video volume setting

**Fixes:**
- Fix for `ALT + W` (Watch Thread) not working; now can toggle watch/unwatch
- Fix hover media previews sometimes failing with a 403 when the site's PoWBlock challenge is renewed

### v2.1.4
*2026-10-12*

- Adjust z-indexes: 
  - Settings will show above everything else
  - Thread Watcher menu will be visible again
  - Media viewer shows above QR and TW (same as native)
  - Side catalog shows behind QR and TW (same as native)
- Reduced faded QR opacity to 50%
- Fix Mascots text area in the Settings menu

### v2.1.3
*2026-10-12*

- **Changed:** Pinned Advanced Media Player windows can now be dragged (issue #14 by @rockmanzx-del)

**Fixes & others:**
- Fix *Hide Footer* preventing tab (N)/(You) counters from being cleared
- Fix Beep duration, and being triggered by every post instead of only (You)s
- Fix embed button double brackets
- Performance: hover media previews now only reposition once per animation frame
- Performance: Enhanced Links do fewer DOM queries on page updates
- Code cleanup: media player, Storage page, observers

### v2.1.2
*2026-10-12*

- Up the z-index for the Media Viewer

### v2.1.1
*2026-10-12*

- Up the z-index for the Quick Reply

### v2.1.0
*2026-10-12*

- **New Option:** Better Gallery (General > Media) 
  - Replaces the site's gallery with a grid of all media, with a viewer, a button to jump to the post and a close button
  - New shortcut: `G` opens the Gallery
- **New Option:** Beep on (You) (Misc > Notifications)
- **New Option:** Style scrollbars + Thin scrollbars (Styling > Site Styling)
- **New Option:** Always show ID post count (Misc > IDs)
- **New Option:** Move file uploads below OP title (Styling > Misc)
- Formatting shortcuts: `CTRL + D` is now Doom, `CTRL + SHIFT + B` Srz Bizniz, `ALT + E` Echoes

**Fixes:**
- `Tab` in the Quick Reply now cycles between the text area and the captcha
- `Esc` now correctly closes the Quick Reply when Sticky Quick Reply is enabled
- Fix for `CTRL + SHIFT + UP/DOWN` not scrolling between replies to your posts
- Fix for Advanced Media Player pinning not applying to all media viewers
- Rounded Corners now also rounds thumbnails, storage buttons and reply headers
- Floating menus can no longer be hidden behind the header
- Stronger shadow and bold version number for toast notifications

# v2.0.0
*2026-10-09*

8chanSS has been rewritten for the updated site. Options are stored under the same keys as before, so your existing settings carry over.

**New Options:**
- Reply Header (Styling > Site Styling)
- Rounded Corners (Styling > Site Styling)
- Hide Footer (Styling > Site Styling), the footer was previously always hidden on threads
- Smaller font (General > Thread Watcher), the Thread Watcher previously always used a smaller font
- Apply 8chanSS fixes (Styling > Misc), controls the CSS fixes that must run before the page renders
- Scroll by page (General > Show Up/Down Arrows), when off the arrows jump to the very top/bottom
- Save localStorage keys every day (Storage), save/restore your (You)s, watched threads and favorite boards

**Modifications:**
- The 8chanSS settings now live inside the site's native Settings menu (gear icon), replacing the old floating 8chanSS menu
- Options are split into General, Styling, Misc and Shortcuts pages
- Options now apply immediately upon toggling
- Added a Shortcuts page with the full keyboard shortcut reference
- Added a filter manager under the catalog filtering sub-options
- Update the look of the toast notifications

**Fixes**
- Fix for Sticky Quick Reply

### v1.60.8
*2026-06-10*

- Up the z-index of the gallery so it shows above everything else
- Fix an issue where using `Esc` to close the dialogs prevented them from being re-opened

### v1.60.7
*2026-05-31*

- Fix a bug where disabling Keyboard Shortcuts would disable other features like catalog filtering or update notifications
- Fix audio element having 0 width by @TuxedoTako in https://github.com/otacoo/8chanSS/pull/13
- Minor code adjustments and corrections

## New Contributors
* @TuxedoTako made their first contribution in https://github.com/otacoo/8chanSS/pull/13

### v1.60.6
*2026-05-07*

- Remove some superfluous CSS on the QR preventing elements within from expanding

### v1.60.5
*2026-04-28*

- Fix a bug that broke the (you)s localstorage key when using *Toggle ID as Yours*, please toggle it once again and it will fix itself.

### v1.60.4
*2026-04-27*

- Fix an issue with the Vertical ID list scrolling with the page
- Better fix for *Toggle ID as Yours*
- Adjust 8chanSS menu position
- Make tabs, and storage & sync buttons, stand out a bit more
- Add error catching to 8chanSS menu button so that if it fails inserting it doesn't prevent the rest of the script from working

### v1.60.3
*2026-04-26*

- Fix for *Toggle ID as Yours* not targeting the correct CSS class (2x)

### v1.60.2
*2026-04-26*

- Fix for *Toggle ID as Yours* not targeting the correct CSS class
- Add an option to toggle hover media playback tracking & restoring

### v1.60.1
*2026-04-19*

**Prevent APNG images from playing** option:
- Fix for thumbnail snapshots not being correctly positioned (issue #12)
- Will now work in the catalog
- Will now correctly work within quote tooltips

## v1.60.0
*2026-04-08*

- Update *Fit expanded images and videos* to not apply to Ruffle player
- Fix an issue where loading a thread with new replies already at the bottom didn't correctly reset the unread count to 0 and required scrolling up and down again to reset

### v1.59.9
*2026-04-06*

- Fix a bug where the script failed to load when the Thread Watcher wasn't pinned

### v1.59.8
*2026-04-05*

- Fix an issue where the current thread wasn't being highlighted in the Thread Watcher
- Add a small margin after post time to separate it from the post number
- Move CSS for sidebar and spoilers from inline to native CSS

### v1.59.7
*2026-03-24*

- **New feature:** Hovered media will now track and restore playback time
- Update to support the new Advanced Media Viewer

### v1.59.6
*2026-03-15*

- Add `i.ytimg.com` to connects so the script can fetch Youtube thumbnails

### v1.59.5
*2026-02-23*

- Add FLAC and OPUS support

### v1.59.4
*2026-01-28*

- Add support for more Youtube URL formats, e.g. /watch/VIDEOID or youtube-nocookie.com
- Prevent macOS Command key chords being taken by the script when using shortcuts

### v1.59.3
*2026-01-27*

- Add support for Nitter proxies
- Small code cleanup

### v1.59.2
*2026-01-22*

- Improve Youtube channel name parsing
- Better visibility for info text in hover thumbnails
- Change how ID post count is added so it doesn't interfere with the site's filtering

### v1.59.1
*2026-01-20*

- Add embedding for Pastebin and Rentry
- Add icons for Pastebin
- Replace Rentry and Catbox base64 icons with SVG icons
- Improve Rentry URL detection
- Prevent linkification inside of code blocks, Latex, Shift JIS and embeddings

## v1.59.0
*2026-01-16*

- **Reworked Enhanced Links:** Linkification
  - Adds icons for the following services: Twitch, Youtube, X.com, Bluesky, Rentry, Catbox
  - Fetches titles for: Twitch, Youtube
  - Allows embedding for: X.com, Bluesky
  
- **New Option:** Highlight Current Board (in Header)
  
- Moved and reworded some options in the settings menu
- Fix for ID count not showing in quote tooltip posts

### v1.58.7
*2026-01-15*

- Use GM.xmlHttpRequest to fetch Youtube titles

### v1.58.6
*2026-01-13*

- Bring back **Hide Stubs of Hidden Posts** (under Threads > Navigation & Others now)

### v1.58.5
*2026-01-03*

**REMOVED OPTIONS:**
- **Alternative Post Hiding Menu** and associated features

*Note: Broken after the site update and I'm unable to fix. Please use the site's own filtering system. Thank you for your consideration.*

- Don't Scroll to Bottom on Reply
- Hide Default Board List
- Hide Stubs of Hidden Posts
- Dashed underline for inlined reply backlinks and quotelinks

*Note: These features are now available in the site's script and are thus redundant.*

### v1.58.4
*2026-01-02*

- Code optimizations
- Fix for **Save Favorite Boards** not using the correct localStorage key after site update
- Fix for character icon duplication on /gacha/ when using **Quote Threading**

### v1.58.3
*2026-01-01*

- Add support for 8chan nodes
- Fixes for Filter ID option not working correctly on page reload
- Change how **Mark All Threads As Read** button is added
- The Thread Watcher dialog can now be closed even if TW pinning is enabled

### v1.58.2
*2025-12-30*

- Detect mobile/desktop version of site on page load to correctly add 8chanSS menu button
- Fixes for Thread Watcher (You) mentions and highlights

### v1.58.1
*2025-12-30*

- Fix for 12-hour clock (AM/PM) option
- Fix for Sauce links
- Fix Quote Threading
- Small code optimizations

## v1.58.0
*2025-12-29*

- Better 8chanSS menu positioning on mobile
- Fix for **Pin Thread Watcher** option
- Pinning the Thread Watcher will now also save its position into memory
- Fix for reveal spoilers option not working correctly after site update
- Fix for **Mark All Threads As Read** button
- Fix for **Catalog Links** option
- Minor fixes

### v1.57.2
*2025-12-24*

- Preliminary fixes for site changes
- Added 8chan.st domain
- Fix 8chanSS button
- Fixes for navigation and favorite board list

### v1.57.1
*2025-12-08*

- **New Option:** Fit Expanded Images and Videos (Site > Media)

## v1.57.0
*2025-08-21*

- **New Option:** Backlink icons (Threads > Navigation)
- **New Option:** Catalog Thread Filtering (Catalog > Enable Thread Hiding)
- **New Option:** Save & restore Favorite boards buttons
- Shuffled some options around

## v1.56.0
*2025-08-19*

- **New Option:** Mascots
  One URL per line, will pick one mascot at random on page load
  
- Enhanced Youtube Links will now correctly work for hover posts

### v1.55.4 (Patch)
*2025-08-10*

- Remove notification API due to site CSP rules

### v1.55.3 (Patch)
*2025-08-10*

- Fix for show ID count being broken (re-implementation)

### v1.55.2 (Patch)
*2025-08-07*

- Fix for BBCode tags being lost on reply
- Add 8chan.cc and .onion domains for 8chanSS

### v1.55.1 (Patch)
*2025-08-06*

- Remove file renaming feature

## v1.55.0
*2025-07-26*

- **New Options:** Add save & restore Watched Threads buttons

### v1.54.1 (Patch)
*2025-07-22*

- Fix for sauce links not fetching the correct image
- Minor changes

## v1.54.0
*2025-07-17*

- **New Option:** Prevent animated PNGs from playing (issue #10)

### v1.53.7 (Patch)
*2025-06-25*

- Re-add file renaming feature

### v1.53.6 (Patch)
*2025-06-13*

- Better implementation for ID post count by Anon

### v1.53.5 (Patch)
*2025-06-12*

- Small menu changes
- Fix for post count ID not updating ID post count for older posts

### v1.53.4 (Patch)
*2025-06-11*

- Fix for the previous fixes

### v1.53.3 (Patch)
*2025-06-11*

- Watched threads in the TW will now get a `.ss-active` class to highlight that they're currently being visited
- Fix for ID post count going up when posts are inlined

### v1.53.2 (Patch)
*2025-06-09*

- Fix for Vertical ID list when Fit Replies is disabled
- Fix for "Toggle ID as Yours" when used inside inlined posts toggling the outer post's ID instead

### v1.53.1 (Patch)
*2025-06-09*

- Compact floating ID lists
- Fix bug with floating ID lists sometimes getting stuck
- Newly added spoilered images with a custom spoiler will now work correctly for image hover

**PR #7 by @KillAllBugsEatAllPotatos :**
- Vertical list css update

## v1.53.0
*2025-06-08*

- **New Feature:** Show a filter list in the menu to remove hiding filters
- ID post count will now work for OP and inline posts
- Refactor "plus" hiding options and recursive hiding, should no longer hide random innocent posts (might still be buggy however...)
- Move options for IDs to Thread tab
- Adjust style for vertical ID list
- Prevent posts from being marked when an ID is clicked (floating lists only)
- Improved Sauce links
- Fix for small images inside nested posts not being hoverable
- Fix for small videos not playing on hover if they were spoilered
- Fix for small videos having broken spoilers
- Fix for audio files with generic thumbs not being playable on hover

**PR #6 by @KillAllBugsEatAllPotatos :**
- Added toggle function to list post history by id in a vertical list

### v1.52.1 (Patch)
*2025-06-04*

- Fix for "recursive hiding" not working with "Always show post count of IDs"
- Fix for "recursive hiding" hiding unrelated posts up in the chain
- Fix for "toggle ID as yours" to work with "Always show post count of IDs"

## v1.52.0
*2025-06-03*

- **New Option:** Recursive hide/filter/name+ (hide replies to replies)
- **New Option:** Always show post count for IDs
- Add a close button to dismiss 8chanSS notifications
- Adjust floating ID list CSS, remove rounded corners
- Removed some lingering console.logs

## v1.51.0
*2025-06-02*

- **New Options:** 
  - Misc > Enhanced Youtube Links > Show Thumbnails on Hover\
    *Note:* To support Youtube thumbnails on hover the userscript will now connect to `youtube.com` and `i.ytimg.com`.
  - Misc. > Alternative post hiding menu & features (replaces the native post hiding menu, "plus" options will hide *direct* replies to filtered/hidden IDs, posts & names) (Issue #5)
  - Misc > Show only posts by ID when ID is clicked > Show as a floating list
- Add support for /embed/, /live/ and /shorts/ Youtube links
- Youtube links will now correctly keep their time stamp parameter (tracking params are still stripped)
- Sauce links will now correctly show up in inlined posts
- Blurred/revealed spoilers will now work correctly for hovering tooltips
- Various optimizations to the code

### v1.50.3 (Patch)
*2025-05-27*

- **New Option:** Pin Thread Watcher > Don't pin in Catalog
- Fix for 8chanSS menu colors not working on older browsers

### v1.50.2 (Patch)
*2025-05-27*

- Fix for the script not loading when document.head isn't immediately available
- Fix for notifications firing too soon on page load

## v1.50.0
*2025-05-26*

- **New Option:** Styling > OP Background
- Added a settings toggle for 8chanSS update notifications
- Fix for new posts not getting Sauce links when enabled
- Fix for Tab shortcut key not checking for modifier keys


## v1.49.0
*2025-05-24*

### **New Feature: Notification API**
This API allows any script to call a notification, set a color (black, green, orange, red, blue) and duration in ms (default 1200 ms).\
It allows the passing of certain HTML code as well, all tag attributes are stripped except for `<a>`'s href, target and rel.\
Allowed tags: `<a>`, `<b>`, `<i>`, `<u>`, `<strong`, `<em>`.

#### How to call:

`window.showGlobalToast('Message', 'color', duration)`

Examples:
```
window.showGlobalToast('A new XYZ version is <b>available</b>!', 'blue');
window.showGlobalToast('Something went <a href="#">wrong</a>.', 'red', 7000);
window.showGlobalToast('Test from console!', 'black, 3000); // 3 seconds
```

- **New Options:**
  - Sauce Links (IQDB, Saucenao, Pixiv)
  - Add menu entry to toggle ID as yours
- Fix for APNG images not being hoverable if added in a new post
- Fix for images with exactly 220px width/height not being hoverable
- Rearranged some of the menu
- Various code optimizations

## v1.48.0
*2025-05-21*

- **New Option:** Show Last 50 Posts button for the catalog
- Removed: Delete Name Checkbox, will no longer be necessary after site update
- Updated Beep on (You) to only fire if the setting is enabled and prevent WebAudio warnings in the console
- Bug fix for Hash Navigation not working correctly for links in OP
- Bug fix for Quote Threading not threading correctly
- Improved caching of YT titles and cap it at 350 entries
- Improved the dynamic Announcement hiding with a much simpler and faster implementation
- Footer (copyright stuff) will only be hidden in threads
- Adjusted Save Scroll position and Unread line, unread line will no longer appear if the page is loaded at its end
- Various optimizations, reduced redundancy and optimized observers

## v1.47.0
*2025-05-18*

- **New Option:** Quote Threading, `SHIFT` + `T` to toggle on/off after enabling it in the settings, will thread all posts on page load then thread any new posts up to 6 new posts
- YT links will now be correctly sanitized before being parsed
- Advanced Media Viewer will now correctly expand with the inner element
- Pinned Advanced Media Viewer will only scroll zoom until reaching viewport to keep aspect ratio (set to Native if you don't like this behaviour)
- Revealed spoilers will now get their correct thumbnail size
- Add Alt Pixel favicon and update Pixel, Eight and Eight Dark favicon
- Reorganized some options
- Adjusted post margins and reduced (You) highlights border size
- Newly added IDs will now be correctly styled
- Various optimizations

## v1.46.0
*2025-05-16*

- **New Option:** Highlight new IDs
- Revert (You) highlighting to better target (You)s
- Advanced Media Viewer will no longer fit the content to viewport
- Fix auto-hide header on scroll for bottom header

### v1.45.2
*2025-05-16*

- Fix for Custom Favicon not being disabled when the setting is off

### v1.45.1
*2025-05-16*

- Fix for Advanced Media Preview not being disabled when the setting is off
- Style Changelog link

## v1.45.0
*2025-05-16*

- **New Option:** Auto-hide Header on Scroll
- **New Option:** Advanced Media Viewer (enables the native setting)
- **New Option:** Custom Favicon
- **Renamed**: Hightlight (You) posts -> Style (You) posts, to make use of the native highlighting
- Settings menu will now make use of the current theme's colors
- Settings menu will now close when clicked outside of it
- Enhanced Youtube Links will now cache the links for faste retrieval
- Removed: Mark Posts as Yours feature due to native setting added
- Removed: Remember QR Checkboxes Status, wasn't working correctly
- Fix for tooltips getting stuck after site update
- Style (Deleted) posts text


### v1.44.1 (Patch)
*2025-05-12*

- Fix for Image Hover not working correctly after refactor
- Added in v1.44.0: M4V format support
- Remove old meta @grant added in the last version
- Small code changes & fixes

## v1.44.0
*2025-05-12*

- New option: Remember QR Checkboxes State
- Re-implemented the Beep on (You) feature to use the web audio API
- Add M4V video support
- Re-organized the settings menu
- OP posts that are yours will now also get the highlight border
- Custom (You) notification will now only disappear when scrolled to the bottom not on tab/window focus
- Announcement *should* now correctly unhide itself when the message changes & the setting is enabled
- Lots of code optimizations and safety features, if an option or feature fails it should no longer lock the whole script and will throw an error instead
- Removed: Rename Filenames feature (temporarily)

## v1.43.0
*2025-05-09*

- New option: Hash Navigation (adds a hash next to the quote/backlink to navigate to that post, adapated from impregnator's code for 8chan Lightweight Extended Suite, MIT License)
- New option: Thread Stats in Header
- New feature: Eye button to mark all threads as read in the TW
- Added a small padding to TW so the last thread in the list can be closed
- Hover media now has an id (#hover-preview-media) so it can styled by users
- Add AVIF and JXL support (lol) for future-proofing
- Fix for APNG and small images not showing on hover
- Custom Board List will now get a small scrollbar on hover if its content is cut off from showing in full
- Experimental: the hide Announcement setting will now store a very simple hash of the current message and unhide itself if the message changes (no way to test if it works without the message changing however)

## v1.42.0
*2025-05-06*

- Apply Anon's fix for file renamer issue
- Hovered Images will no longer "jump" to the mouse cursor when finished loading
- Hovered Images can now show on both sides of the cursor
- Mark as Your Post menu entry will now correctly show "Unmark as Your Post" when the post is currently yours
- Small spoilered thumbnails should no longer have broken thumbnails (all edge cases hopefully)
- Various code optimizations


## v1.41.0
*2025-05-05*

May I suggest a reset of your 8chanSS settings?

- Removed the "Enable Inline Replies" option, too buggy
- Inlined backlinks and quotelinks will still get a dashed underline and reduced opacity
- Add a shadow to the Quick Reply

## v1.40.0
*2025-05-05*

- Apply Anon's bruteforce solution for (You) borders on inline quoted posts
- `R` shortcut key will now refresh the catalog as well
- (You) notifications should work again (see known issues below)
- Opening catalog threads in a new tab should now work after a refresh of the catalog
- (You) highlights will now show in the Index page as well
- File renaming will now work on the posting form as well and both QR and Posting Form will be synced
- Removed Spoilers will now get a small dotted border to show they were spoilers
- Small dimension image spoiler thumbnails should no longer be broken
- Fix for certain board's spoiler images not being removed

Know Issues:
- Unread count in the tab will disappear if a (You) notification is sent and until new posts are added
- Renaming multiple files and then deleting one or more files will upload the wrong file as the file index goes out of sync


## v1.39.0
*2025-05-01*

- New Option: Enhanced Youtube Links
- New Option: Hide Janitor Forms
- New Shortcut: `R` to refresh the thread (5 second cooldown, only triggers outside of QR or inputs)
- Rewrite of Save Scroll Position option, now tab title has an unread post counter
- `Tab` shortcut key will now switch between QR and captcha input field when QR is in focus
- Removed JANK THEME FLASH FIX (barely does anything, check Github readme for better solution)
- Float search field in the catalog to the left
- Bottom replies will now correctly be taken into account for Inline Replies option
- Audio playing indicator will no longer append to filenames only thumbs
- Fix for video hover volume not taking the volume setting into account
- File uploads will now correctly be shown below OP title and details
- Slightly adjust inline post shadow

## v1.38.0
*2025-04-30*

Small bugfixing update

- Newly added posts will now correctly have their filenames truncated
- `ALT` + `W` will now correctly be disabled when shortcuts are disabled
- Bug fix for inline replies not working correctly for OP
- (You) quotes will now use the theme's subject color instead of just "red"

## v1.37.0
*2025-04-30*

- New Option: Enable Keyboard Shortcuts
- New Option: Auto Expand Thread Watcher (TW will expand/shrink vertically as threads are added)
- New Option: Show only Posts by ID when ID is clicked (toggle for previously implemented feature)
- Replaced Doom text with Srz Bizniz text (shortcut still same)
- Fix Mark As Your Post being added to the Hide menu
- Inlined backlink posts should now always show up below the post title no matter how deeply nested (similar to 4chanX)
- Clicked quotelinks will have their opacity reduced (similar to 4chanX)
- Gave native 8chan settings and Multiboard menus a bit of styling similar to the thread watcher
- `Esc` keyboard shortcut will now  also close the thread watcher
- Add icon to 8chanSS userscript

### v1.36.0 (skipped one version)
*2025-04-29*

- New tab with Miscellaneous options
- New Option: Hide Checkboxes
- New Option: Always Open Threads in New Tab (for Catalog)
- New Option: Enable 12-Hour Clock
- New Option: Truncate Filenames
- New Option: Hide No Cookie? Link
- New Shortcut: `Tab` will target quick reply text area
- New Feature: Click ID to show all post by that ID
- New Feature: Rename filenames in quick reply (click the filename)
- Adjusted the styling of Thread Watcher notifications, threads will now get the number of replies between parenthesis and (You) threads will be colored, e.g. `/b/ - Thread name (12) (you)`
- Adjusted inline backlinks to show above the post message and make newly opened backlinks show above old inline backlinks
- Various optimizations

## v1.34.0
*2025-04-27*

- New Feature: CTRL + UP/DOWN Arrow to scroll between Your posts, CTRL + SHIFT + UP/DOWN ARROW for posts quoting (You)
- Add option for 8chanSS inline/nested replies
    Note: Because 8chSS relies on the native inline option, this option will enable the native inline replies option but will not disable it when you disable 8chSS's, so you have to do disable the native feature manually.
- Add option for fading Quick Reply
- Adjusted Image Hover
- Threads in the Thread Watcher will now have their HTML elements properly decoded, e.g. " &gt; " will turn into " > "
- Styled Thread Watcher scrollbar

## v1.33.0
*2025-04-27*

- 8chanSS will no longer force native Inline Replies to be enabled
- Moved settings around in the menu and added capability for separators and titles
- Use more responsive values for Image Hover and Sidebar
- Upload files in QR will show horizontally
- Add a link to the changelog in the version number
- Fix for OP posts not being marked as yours when using the feature
- Still better targeting of posts for (You) highlighting

Added toggles for certain features:
- New (old) Option: Enable Thread Hiding in catalog
- New (old) Option: Hide Inline Close Button for inlined posts


## v1.32.0
*2025-04-26*

- New Option: "Custom Notification Text" for (You)s in the tab 🔥 (8 chars max.)
- New Option: "Don't Scroll To Bottom on Reply"
- New Feature: "Mark Post as Yours" in the post menu, click again to unmark
- Refactored and optimized lot of the code thanks to @bapao1
- Save Scroll *should* now correctly save position regardless of URL anchor
- Thread Watcher can be expanded again
- Threads in the TW that quote you will get a (You) notification
- Uploads and images for OP will now be appended below the name
- Slightly expanded the native inline feature to also append inline quotes above the original message and give the opened quotelink a dashed underline
- Inlined posts will no longer beep if the post contains a (You) quote
- Better targeting for (You) highlighting of posts
- Hovered images should no longer touch the bottom of the viewport


#### PR by @bapao1:
- add // @ts-check for typescript linting;
- add // @ts-ignore above GM variables;
- change style.zIndex value types from int to string;
- refactor nested if statements by changing it into null checks and gaurd clasuses with early returns;
- refactor featureWatchThreadOnReply() function slightly better readability;


## v1.31.0
*2025-04-25*

- New Feature: Hide Catalog Threads (Shift + Click), has a button to show hidden threads, shift + click again to unhide (saved per board)
- New Feature: Better inline replies, inlined posts will now appear above the message, opened quotelinks will receive an dashed underline
- Add some CSS to Thread Watcher again
- Thread Watcher will now highlight threads where you got an (You) in red
- Watched threads will now have their little eye colored to signify they're being watched
- Scrolls Arrows will correctly be positioned for the Index and Catalog

## v1.30.0
*2025-04-25*

- New Option: Sidebar on Left
- New Option: Hide Default Board List
- Rewrote the Image/Video/Audio hover function, should be a bit better
- Rewrote how Index is detected, will no longer have its Scroll Position saved

## v1.29.0
*2025-04-24*

- New Option: Show Unread Line
- Unread Line will now disappear if the page is scrolled to the bottom
- Images on Hover will now show up while loading
- Removed most of Thread Watcher CSS and JS styling for now as it's causing slow downs with large # of threads
- Captcha input field will no longer show history (useless)

### v1.28.0
*2025-04-24*

- Versioning change again because 'tarded
- Expanded images and video should now fit to viewport
- Delete Name checkbox will no longer appear if there's no Name input
- Give the side catalog a background so it's more readable
- Fixed z-indexes for certain elements so they don't get hidden

### v1.2.27
*2025-04-24*

- Bug fix for Hide Stubs of Hidden Posts targeting the wrong class
- Reorganized the code
- Versioning
