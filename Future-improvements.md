A long list of possible future improvements, in no particular order.

## Toolbar Module
### Allow admins to customize the exit url
Currently the exit button will take the user back to whatever page referred them to the one they are currently viewing.
### Consider changing the Toolbar module, to the Layout module
Most of the Toolbar's functionality controls the Layout. You could simply change the Toolbar module into the Layout module. Move the layout css files into this module. See the "Rework Layout" item under the "View" heading below.

## Question Module
### Question-specific Skippability options
Currently the entire questions module has an option to select whether questions are skippable or not. This should be changed so that each question can be customized individually.
### Add option for when questions reoccur
Right now once a user answers, or otherwise skips a question, that question is removed from the timeline. If the user scrolls back they will not be confronted with the question again. However if they refresh the page then they will see the question again. This is probably not ideal. We should allow the administrator to choose whether questions disappear, if they reappear on refresh, or are just always there. Making them not reappear on refresh would also require the "Save results" feature (see below), so that we can track if a user has actually answered the question before.
### Save results
When people answer questions, we should store their choices in the database. Simply create a table, much like how the Evaluate plugin does, and store it all there.
### Create some interface for displaying the results of Question/Answers
On the back end, the administrator needs to be able to see an overview of how successful each user is in answering questions, the average success rates across all users, and any other useful stats we can think of.
### Improve security so that these can't be easily skipped.
Right now questions can be fairly easily skipped with a basic knowledge of the Inspector, or Javascript. It might be possible to change this or obfuscate the functions. Or it might just not be an issue.
### Make questions turn offable with a "ignorable" mode.
Add the "Ignorable" option to the Question module's options. If this is enabled we should allow the user to turn off the Questions module entirely (just like you can hide any other module). If you are also implementing the "Question-specific Skippability options" feature, the "Ignorable" option should remain as a module-wide setting, and maybe should not be customizable per question.
### Show results after you answer a question
After you answer a question, and press "Okay", make it display a simple pie or bar chart showing the spread of other people's votes and maybe some stats on how many votes it took people to get it right on average.

## Pulse Module
### Option to have the video not pause when you type.
Currently the pulse module has a feature that will make the video pause when you are typing into the textbox. We should add a checkbox right next to the text area, that when unchecked will not pause the video. It should be pretty simple to check if that checkbox is checked using Javascript. If you want to take it further you could store the user's preference (aka. whether they had it checked or not last time they view a Session). Not sure where the right place to store that sort of info is though.
### Make it unpause if the textbox is empty and loses focus
If the user clears everything they typed into the textbox and then switches focus to another element, we should unpause the video just like if they had posted something. It should be pretty simply to copy the submit handler in `SCCT_Module_Pulse.onContentLoad`, and make it trigger on _blur_ instead, then just check if the textarea is empty, and if so, send an unpause request to the `SCCT_Module_Media` class.
### Consider reversing the order of pulses.
Right now the markers in the pulse stream kind of look like titles, and it's a bit confusing because the comments that are above those markers are really the ones that are applicable. It'd be kind of complex to change the javascript to make this work, but it might be worth considering reversing the order. Also keep in mind if the order is reversed, you will need to make sure the pulse list scrolls down when new pulses come in.
### Pulse filtering slider
If there are a lot of users and thus pulses we will need a way to filter them down to the important ones, or else you won't be able to read any without pausing. Using "Evaluate integration" we can create a metric for which pulses are better or worse. Then we would need to create a slider that the user can slider along to control how many pulses are shown. Comments by the author or administrators should always be shown.
### Evaluate integration
Evaluate's integration for Pulse hasn't been tested or made to work yet in Session. You'll need to change the 'metrics' parameter that is passed to _Pulse CPT_ to indicate which metric to be used, and then test to make sure it works. This should probably be implemented as a dropdown menu in the Pulse module's admin metabox, just like the dropdown in the Pulse CPT widget.
### The character counter doesn't work
The character limit doesn't work at all right now. I don't have much insight as to why, I didn't get the time to look into it.
### Mark the presenter's comments
The author of the Session, and administrators (or other roles) on the site should have their comments marked visually. Just need to figure out the best way to add a class indicating which of these the author is to the pulse element, and then use some CSS styling. This may require making some changes to the Pulse CPT plugin.
### Fix the scroll bar
Currently the scroll bar for the pulse list will not allow you to scroll all the way down due to how the CSS is set up. The pulse list is set to 100%, but it is pushed down by the postbox, and it's parent is set to `overflow: hidden;`. It will require some CSS gymnastics or a redesign of the this module's UI to make it work right.
### Make pulses link to their timestamp
Make it so that, like the bookmark markers, if you click on a pulse it skips the media module to the time when that pulse was posted. Should be fairly easy to set up. Need to add an onclick event to the pulse element with a call to `SCCT_Module_Media.skipTo(seconds)`. Might require changes to the Pulse CPT plugin, maybe a hook should be added to allow the Session plugin to modify the pulse element.

On a side note, the Pulse CPT module should be modified so that when using the minimal pulse view (which is the one that Session uses), pulses do not expand when clicked on, because there is no new information shown when you expand.

## Media Module
### Prevent users from seeing or using the suggested videos at the end of the playback.
Right now if you click on one of the suggested videos at the end of the media playback you can then start watching that video, but all the slides and pulses will still sync to that video, which is in fact the wrong video. Either figure out a way to hide these suggested videos, or maybe a way to open them up in a new window. One option would be to pause the media 1 second before end, and then just immediate repause it if the user tries to play it (as opposed to the user skipping back on the timeline)
### Special case the UI for soundcloud since we have a lot more free space.
The soundcloud player takes up a lot less space, maybe we can special case it so that we use more of that empty space when the media is soundcloud. However is the Layout is reworked, as suggested further down this page, then this special case may not be needed.
### Make it save how far through a video you were when you leave.
We could have it save how far you are through the video when you close the window and go back to that point if you come back.

## Slideshow Module
### Slide change indicator, when the module is hidden
If the slideshow module is hidden, we should have an indicator pop up when the slide changes. This could be an icon appearing in the bottom right, or the Slideshow module icon could change colour.
### Improve the Markup slides.
Right now the markup option for slides takes a lot of work on the user's end to make it look good (using html and inline css). The user should be allowed to use html and css, but they shouldn't have to. We should add some custom styling so that it looks reasonable even without html or css.

## Admin
### Consider removing the up/down arrows from Questions/Slides
The questions and slides in the admin view have arrows to rearrange them. These are kind of unnecessary because the questions and slides are always ordered by their timestamp on the front end, and when you save the Session they will be reordered by timestamp. The arrows are really just there as a relic of a past UI, and for OCD people. But they might confuse people, so it's probably better to remove them. **However**, you should still leave the arrows for Bookmarks and Answers. It makes sense to allow admins to order those two in whatever manner they like (though I expect most users will want to order Bookmarks chronologically anyways).
### Move each module's admin styling into separate css files.
Right now all the admin css is aggregated in _css/admin.js_, however there is module specific css in there. To maintain the division of interests in the code, and make it more understandable, this css markup should be moved to separate css files in each module's folder, like with the view css.
### Add settings to the Settings page.
Right now the Session -> Settings page has no actual settings on it, it just shows integration status for Pulse CPT. This could be expanded to show integration for Evaluate and Stream (via Pulse), and in the future some actual settings could be added to this page. There is some example code for adding such settings in _lib/class.session_cct_settings.php_. It's commented out right now.
### Replace the removal of the Pulse CPT metabox with a custom post type support flag thing.
So when you register a custom post type, like we do in _lib/class.session_cct.php_ you can specify which metaboxes it supports. Right now the Pulse CPT metabox is inserted manually by the Pulse CPT plugin, but there must be a way to make it act like a core metabox, so that we can just turn it off for Session CCT, instead of manually removing it.
### Fix the ordering of metaboxes
The order of the metaboxes on the admin page isn't very good right now. Unfortunately wordpress only offers 4 settings for priority 'high', 'core', 'default', or 'low' I think, so it gets a little tricky to order these metaboxes in the way we want. But it should be looked at in more depth. I think the ideal order is, Media -> Slideshow -> Bookmarks -> Pulse (aka Comments) -> Questions. And if we could move "Excerpt", "Categories", and "Tags" into the sidebar, that would be great.
### Allow the admin to make some modules collapsed/hidden by default.
We should allow the admin to make modules collapsed by default, this would be a simple addition to each module's metabox, and then a check in _lib/class.session_cct_module.php_ to make it not add the `.module-*` class to the `.session-cct` element if the module is set to hidden.

## View
### Support for theme-defined templates.
Right now _lib/class.session_cct_view.php_ will detect when a single Session is to be shown, and if so replace the page template with the file we created in _view/session.php_. This should be changed so that somehow we detect if the theme has defined a specific template or defined support for Session CCT, in which case we let it use theirs.
### Fix the page title.
Right now the title of the page will always just be the URL, this is because we are using the `wp_head()` function for our header in _view/session.php_, and apparently wp_head does not define a <title> tag. Should look at a theme and see where they define their <title> tag, maybe we can emulate that in _view/session.php_
### Rework Layout
The layout could use a major overhaul. Novak suggested a way of doing it which I quite like which basically splits the video into a sidebar and a main area. Only one module would be in the main area at a time, either the Slideshow or the Media. Then flip button could be used to rotate which module is in the main view, and all visible modules which are not in the main area would be slotted into the sidebar in a vertical column. Optionally you could also
* Make sidebar resizable
* Make it so that modules can be collapsed while in the sidebar, just like how the mobile view works.
* Give some of the modules scrollbars to better fit the ones that can't use scrollbars (like slideshow and media).
### Use nonces
Right now the code uses no nonces (except those defined by Pulse CPT). There are probably several places where we should use them. One such place is when registering an answer to a question.

## New Modules
### Comment Ticker Module
Instead of a list of comments, we could have a module that just displays the most significant comments, one at a time for a couple seconds. The reason for having a module like this is because it is space efficient.
### Timeline Module
Using TimelineJS we could create a timeline that shows basically a chart of all activity as it relates to the time line. So basically a horizontal rectangle with little icons or vertical lines arrayed along it, the icons would indicate where comments, questions, slides, and bookmarks fall on the timeline so that you can get an overview, and perhaps skip to the next slide or to where there is the most discussion.
### Controls Module
Right now if you hide the Media module, you can no longer control the timeline of the presentation. PopcornJS supports the use of custom controls. If we created such a module we could have it display fixed at the bottom of the screen instead of tied to any one module. (Potentially this could be combined with the Timeline module idea)

## Misc
### Test that Tags, Categories, and Excerpt actually work properly.
I enabled these features for Session CCT when registering the custom content type, but I never got time to actually test if they work as intended.