The Session CCT plugin currently contains 6 distinct modules that make up the feature set of this plugin.

## How do modules work?
Every module in the plugin is given it's own folder inside the _modules/_ folder. This folder should contain one main php file, and a handful of supporting css and javascript files which are loaded by the main php file.

The php file defines and instantiates a subclass of the Session_CCT_Module class (Defined in _lib/class.session_cct_module.php_. When the subclass is instantiated Session_CCT_Module adds it to a list to be loaded at the appropriate times.

## Creating a new module subclass
When creating a module there are several parameters that need to be passed to the parent constructor and depending on those parameters several functions that should be implemented by the subclass.

**Parameters**
* **name** _(required)_ the name of this module that will be displayed on the front end and admin views.
* **slug** _(optional)_ a unique identifier that is used for storing settings, and referencing the module in css and javascript. If this parameter is not provided, a slug will be generated based on the module's name.
* **icon** _(optional)_ a url to an image to be used as this module's icon. The icon is rendered on the dropdowns in mobile view, and the toolbar in desktop view. The toolbar module uses the presence of this icon to determine which modules can be shown/hidden. If this parameter is not provided, the parent class will try to find a .svg file in the _img/_ folder that has the same name as this module's slug. If no file is found, this module will not have an icon.
* **context** _(optional)_ this parameter is used when creating the metabox in the admin view. The valid options are "normal", "advanced", or "side", and determines where the metabox is placed. Default is "normal".
* **priority** _(optional)_ The priority within the context where the boxes should show, can be "high", "core", "default" or "low". Default is "default".
* **order** _(optional)_ The priority of this module when being rendered on the front end. Lower numbers will be rendered first. Since the desktop layout takes complete control of the placement of modules using absolute positioning, this option should only affect the mobile view. Default is 10.
* **has_admin** _(optional)_ By default this option is true, if you set it to false that indicates that this module should not have a metabox on the back end. The module will thus not be loaded on the admin page, and you will not need to implement the _admin()_ function.
* **has_view** _(optional)_ By default this option is true. Similarly to _has_admin_, if you set it to false that indicates that this module should not be loaded on the front end at all, and you will not need to implement the _view()_ function.

**Functions to Override**
* **load_admin()** this function is loaded on the _admin_init_ wordpress hook. Use it to hook into the _scct_localize_admin_ [hook](Hooks), or perform any other actions that need to happen early in the execution order, and should only happen on admin pages.
* **load_view()** this function is loaded on the _init_ wordpress hook. Use it to hook into the _scct_localize_view_ [hook](Hooks), or perform any other actions that need to happen early in the execution order, and should only happen on the front end.
* **admin()** called when rendering the back end metabox. This is where you should render the input fields you want to provide to the user for them to configure the module. When you create input fields you should use the _$this->field_name( $key )_ function, which will automatically prepend the module's slug to the name. Look at the field_name function in _lib/class.session_cct_module.php_ to get a better sense of how that function works.
* **view()** called when rendering the front end div. This is where you should render anything that you want the module to display when users are experiencing the presentation.
* **save($post_id)** If you need to validate or reorganize and of the data you collected from the user in the _admin()_ function, then you need to implement this function to do so. The data you collected will be stored in `$_POST[$this->slug]`. Modify the data and store it back in `$_POST[$this->slug]`, and then at the end of the function, simply call `parent::save( $post_id );`, and the data will be saved in the postmeta. To later retrieve the data (for example, in the _view()_ function), you can call `$this->data()`.

**Utility Functions**, a couple functions that will be useful when creating a module
* **field_name($key)**, this function is used to generate a standardized field name for the backend forms. You can pass it a single key, but if the structure of your form is more complicated, you can also pass it an array of strings which will be turned into array indexes. For example if I call `$this->field_name( array( "list", "", "type" ) );` on the slideshow module, it will return `"slideshow[list][][type]"`.
* **data($post_id)**, gets this module's stored data from the postmeta. If you don't provide a post_id, it will try to use the `global $post;`, which in most cases is what you'd want.


## Existing Modules
### Media
This module is essential to the functioning of this plugin. Every other plugin except the Toolbar is directly dependent on it.

On the backend the user can specify a url for any of PopcornJS's currently supported media types; YouTube, Vimeo, and Soundcloud. The media will then be instantiated with Popcorn's API and rendered in the module's space. This module's front end javascript class provides access to the popcorn instance for other modules, as well as some utility functions for controlling the playback.

### Slideshow
This module will create slides that are synchronized with the Media module. As a user pans to various parts of the media or plays it, the slides will appear and disappear in sync.

Slides can be created from scratch with html and shortcodes, or an image can be uploaded using Wordpress's Media Gallery. The slides are then kept in sync with the Media using PopcornJS's footnote built-in plugin.

When configuring the Slides you must specify a start time for each slide, only one slide can be displayed at a time, and the previous slide will be shown until the next slide is ready.

### Pulse CPT
Currently this is probably the most complicated of any of the modules. It is created by integrating with the Pulse CPT Wordpress plugin, which can be found here, https://github.com/ubc/pulse-cpt.

Rather than rendering the entire pulse widget, Session just takes the pulse form (for posting pulses), and then use's Pulse's dotjs templates to create the html for each pulse. The pulses are then synchronized with the media module using a simple custom PopcornJS plugin, based on the footnote plugin.

We also use Pulse's _pulse_data_ hook to modify some of the pulse's data for out purposes.

This module can also draw information from the Bookmark module to display markers at each bookmark in the pulse timeline.

### Bookmarks
With this module the administrator can tag specific times in the Media module. The Bookmarks module will then display a list of these bookmarks that when clicked will skip the media to the appropriate time.

### Questions
Allows the author to display multiple choice questions at specified times throughout the media. The questions can be given an arbitrary number of answers, of which multiple may be correct. You can also require the used to answer, answer correctly, or just let them skip the questions.

### Toolbar
This toolbar appears along the right-hand side of the page, it is used to control which modules are visible, and change classes to make use of CSS which has been defined in _css/layout-desktop.css_. It also provides an Exit button that will take the user back to whatever page they were viewing before entering the Session.
