## Updates to Pinboard - The Material You Dashboard
***
### v0.10.0 (07/23/22)
This update brings initial **PWA support** to Pinboard.
You can now install Pinboard as an app and use it offline!

_More info to follow..._

***

### v0.9.0 (07/19/22)

Major changes:
* Refreshed header:
   * Header now blends with the content views (Pinboard, Settings, CSW)
   * Smaller & less intrusive title text

Minor changes:
* Full-height content views
* Updated new pinned item (+) button design
* New pinned item button will now hide when not on Pinboard
* This beta removes the Alignment option in settings. It will return in a later update.

Labs:
* (New) Rounded Corners
   * Enable Material You-style rounded corners on contentView(s)
* (New) Reorder Widgets
   * Move widgets left or right from edit mode
   * Note: Widgets made before v0.9.0 will NOT be movable. Only ones you add following the update will be.
   * Clicking/tapping a move arrow may deselect the shape. This is a known bug and should be fixed soon.

***
### v0.8.0 (07/18/22)
This update brings an overhaul to the Settings page, as well as a few minor changes.

Major changes:
* **Settings** revamp:
   * Expanding/collapsing categories for groups of settings
   * New 'Labs' section for enabling alpha features (see below)
   * Moved background color refresh toggle to Settings
   * Added links & reset option(s) to about section
* Introducing **Labs**: Enable, disable, and check the status of different upcoming/in-testing features.
   * Your participation in labs is solely based on preference; no data is gathered in any lab.
   * Labs are inherently **beta features**, and as such, will not be considered for bug reports until and unless they are released as a stable feature.
   * Certain labs may lead to loss of your Pinboard pins. While this is a very rare occurrence, keep it in mind when enabling a lab.

Minor changes:
* Mobile stuff:
   * Decreased shape size to allow more room for more pinned items
   * Streamlined design of all views (Pinboard, Settings, CSW, etc)
   * Increased size of various touch-targets
* Updated design of various inputs with Material You:
   * Switches/toggle-switches
   * Option picker (CSW - widget size)
* Split CSS into separate files for easier editing
* Split legacy Widgets' JS into dedicated file
* Moved JS/JQ from index to main.js
* Custom shape window now closes when switching to/from Settings

Labs:
* (New) Contextual edit-mode:
   * New flow for toggling Pinboard's edit mode. 
   * Edit-mode activates with a right-click (or tap&hold) on any pinned item.
   * Disable edit-mode by clicking outside of any pinned item.
***
### v0.7.0 (07/16/22)
This update brings a handful of changes and new features for you to try!

Major changes:
* **MOBILE SUPPORT!**
   * Full-height shape creator with controls at the bottom
   * Relocated sidebar to the bottom (Material 3)
   * Touch-friendly Pinboard with easy-to-tap controls for adding & editing shapes, as well as navigating the site.
   * Note: Mobile support, while available, is unfinished. There may still be bugs and issues with touchscreen devices.
* Shape sizes are now available! Select widget sizes from the Custom Shape window.
* **Movable Widgets beta** is now available for testing. Enable it from settings; beware of bugs!

Minor changes:
* Resetting the Pinboard now properly resets the alignment to Top.
* Fully removed shapes drawer.
* Added cancel button to Custom Shape window.
* Updated the design of the opacity slider
* Applied M3 design to widget inner-text textbox
* Reverted to previous color implementation (results in better colors!)
* Once again changed the titlebar/tab-title text. It's likely to change again, jsyk.

Known bugs and issues:
* **Movable Widgets beta** is extremely buggy and may break your Pinboard. Use caution when enabling, as you may have to reset Pinboard.
* Only Small + Medium widget sizes are currently available. Larger sizes are temporarily disabled but will be added in a future update.
* On mobile, the widget preview may not update when changing opacity. This will be fixed in a future update.
   * Tapping on the screen will temporarily mitigate this issue.
* There is a non-zero chance that the page label (Pinboard - Home, Pinboard - Settings, etc) may sometimes say "Pinboard - Pinboard" and get stuck until you refresh the page.
   * This issue should be fixed, but it's unclear what _exactly_ causes it, so it's possible it may occur to you. 
   * Feel free to report back if it does!
* On Apple-Webkit browsers, some controls (specifically radiobuttons) may display incorrectly. 
   * This _may_ be fixed in the future, however, it's possible that this is a limitation of Webkit.

***

### v0.6.0 (07/15/22)
This update brings a few tweaks, bug fixes, and just a couple user-facing features.

Notable changes:
* Brand new 'Custom Shape' option! Click the add button to create a new custom pinned item. Choose a shape, opacity, and inner text!
* Disabled preset shapes drawer. It may return in a future update, but for now, the 'Custom Shape' window replaces it.
* Added new sections to Settings:
   * _Movable Widgets_ - Allows users to opt-into the preview of movable Pinboard widgets. (Currently disabled)
   * _Pinboard Version_ - Shows the version of Pinboard you're on.

Other/misc changes:
* Fixed mix-blend-mode issue when opening CSW (thanks @hubz!)
* Disabled and hid the Widgets page. Similar to above, it may return in a future update, but for now, I'm focusing on the Pinboard functionality!
***

### v0.5.0 (07/14/22)
This update brings huge changes and enhancements in nearly every place, from navigation to functionality.

Major changes:
* (Nearly)Finalized desktop UX with Material You/Android 12L UI
   * Note: Mobile UI is currently unfinished.
* Added **settings** page with 2 initial options: 
   * Adjust vertical alignment of Pinboard
   * Reset Pinboard to defaults (no pins)
* New 'edit mode':
   1. Click the edit button in the top-right to enter edit mode. The edit button will switch to a checkmark, and the items you've pinned will shrink slightly.
   2. Click an item on the Pinboard to show options for it
   3. Select an option (changes save automatically)
   4. Click the checkmark to confirm and exit edit mode.
* New pinned-item options: 
   * Remove item
   * Changing text to "_vNext_" for _Material Next_ (Google's codename for Material You)

Minor changes:
* Restructured MANY actions in jQuery
* Added text content to widgets (currently the shape's opacity, unless changed; see above)
* Updated background button's icon
* Disabled grid layout (may return in the future)
***