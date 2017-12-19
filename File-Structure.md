This is an overview of the folders and files in this plugin.

* **session-cct.php** The wordpress plugin file that loads all the other necessary files and defines constants for the plugin. This is the file that will be loaded by wordpress.
* **readme.txt** Contains information about the author, and details on the usage of this plugin.
* **lib/** Holds the core php classes for this plugin.
  * **class.session_cct.php** Handles basic initialization of the plugin. Checking to see if dependencies are available, add the Session custom post type, load the popcornjs and dotjs libraries.
  * **class.session_cct_admin.php** This class should handle anything that applies to admin pages, with the exception of what is dealt with by the _lib/class.session_cct_settings.php_ file. Loads javascript and css for all the admin pages. Localizes _js/admin.js_ with the _scct_localize_admin_ [hook](Hooks). Removes the default Pulse CPT metabox.
  * **class.session_cct_settings.php** This class creates the Session -> Settings page, which currently only displays the status of connection to Pulse CPT.
  * **class.session_cct_view.php** This class handles general stuff for the front end view. Specifically this mostly means it loads the view js/css, and the layout css files, and intercepts hooks to properly render the Session view. It also Localizes _js/view.js_ with the _scct_localize_view_ [hook](Hooks).
  * **class.session_cct_module.php** The super class for each module of this plugin. It defines basic functionality and handles the loading of the various modules. More details on how that works on the [[Modules]] page.
* **module/** Read about the various modules and how modules work on the [[Modules]] page.
* **view/**
  * **session.php** This is the template file that is used to render the Session front end view. The code that makes this work is in the _lib/class.session_cct_view.php_ file, look for the _session_template_ function.
* **js/**
  * **doT.js** Session uses the doTjs library to quickly assemble html for various modules, notably the Question module. You can find the doTjs website at http://olado.github.io/doT/index.html
  * **admin.js** JavaScript for creating, deleting, and moving various sections in the admin interface for creating Sessions. When you add/delete/move answers, slides, bookmarks, or questions on the "New Session" page, admin.js is what handles that. The _data_ property of this class is also where information is stored when you use the _scct_localize_admin_ [hook](Hooks).
  * **view.js** Similar to admin.js but for the front end view. This class handles the hiding and collapsing of modules, and stores all data that is loaded with the _scct_localize_view_ [hook](Hooks).
* **css/** 
  * **admin.css** styling for the admin pages of this plugin. Particularly the "New Session" page.
  * **view.css** general styling for the front end view for a Session
  * **layout-desktop.css** This file defines css for when the screen width is greater than 767px. The position of all the modules on screen in the desktop view is fairly complicated, as it needs to allow for the module positions to shift when other modules are hidden. The key to the styling in this class is the _.module-*_ classes that are added to the main _.session-cct_ div. These classes indicate which modules are currently visible.
  * **layout-mobile.css** All the css in this file only triggers when the screen width is below 768px. The markup in this file is fairly simple and mostly relies on the natural flow of html.
* **img/** contains all the visual assets for this plugin. All the SVGs were downloaded from the Noun Project, and are credited in the plugin's readme.txt