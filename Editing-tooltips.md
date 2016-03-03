To edit an existing tooltip: find it in the [Tooltips Index](http://antcat.org/tooltips) , click on the linked key, edit and click 'Update Tooltip'. Updating the tooltip text (ie not all that other stuff) can be done directly in the list by clicking the text (a textbox will appear) and then 'Save'.

##### Creating a selector-based tooltip

1.  **Open the HTML source:** Visit the page where you want to add a tooltip and open the HTML source (something like this works in most browsers: right-click anywhere on the page and click "View page source").
2.  **Figure out where to add the tooltip:** This can be tricky, so let's try it with an example. Say you want to add a tooltip next to the "Editor notes" on the Edit Reference page. In the first step you would have opened the References page, clicked on the green edit icon, and opened the HTML source. Search for "Editor notes". This is the first match: `<p class='editor notes'></p>`. Nope, wrong element. Let's try the next search result: `<td><label for="reference_editor_notes">Editor notes</label></td>`. Looks like this is the element we're looking for (the `textarea` that is visible in the next line in the source is a good sign that we have foud the correct location – also keep an eye out for any `input` if you want to add a tooltip close to a textfield (the smaller ones) or a checkbox).
3.  **[Write a selector that matches the element:](http://imgur.com/gallery/nCec3EU)** This is by far the hardest step, but hopefully you can figure out how to format the selector by comparing it with other already working tooltips. [This jQuery Selectors](http://www.w3schools.com/jquery/jquery_ref_selectors.asp) guide by W3 Schools may be useful, but if this "selector thing" still looks like a bunch of random characters, you should probably ask your nerdiest friend to help you. Continuing the example we would focus on this line `<label for="reference_editor_notes">`, because unlike the string "Editor notes", we can expect the `for` attribute (with the value `reference_editor_notes` to not change from day to day. A selector for selecting this element looks like this: `label[for='reference_editor_notes']`.
4.  **Create the tooltip:** Go to the [Tooltips Index](http://antcat.org/tooltips) and click on the [New Tooltip link.](http://antcat.org/tooltips/new) Fill in the form with something like this: `key`: _`references.editor_notes`_ ('references.' to group it with the other reference tooltips, and 'editor_notes' because it is descriptive), `key_enabled`: _`false`_ (because we are not going to refer to this tooltip by its key), `text`: _`Editor notes are only visible to logged-in users.`_, `selector`: _`label[for='reference_editor_notes']`_ (from the previous step), `selector_enabled`: _`true`_ (otherwise it will not be visible).
5.  **Test the selector:** Click the button 'Test Selector' and follow the instructions there (basically, go to the page where you want to add the tooltip and paste the generated code snipped into your browser's JavaScript Console).
6.  **Save:** If the everything looks good, press 'Save'.

##### Attributes


###### key [required]

Has two different uses:

1. Used as the identfier for hard-coded/key-based tooltips (which can be added and edited by editors, but must be added to the souce code by a developer).

2. Namespacing, so a key `'references.authors'` is grouped with all other referece tooltips.

The `key`, including the "main namespace" (the first word before the period), has no inherent meaning – it is only used for organizing the tooltips index and identifying hard-coded tooltips. Unless you know what you're doing, you should probably not change the key on tooltips with `key_enabled` set to true, becuase that could break links. Allowed characters: English alphanumeric characters and `.-_:`.

###### key_enabled [default=false]
Hides hard-coded/key-based tooltips if disabled. Tooltips with `selector_enabled` set to true are still visible even after setting `key_enabled` to false.

###### text
The tooltip text. HTML is allowed.

###### selector
A [jQuery](http://jquery.com) selector; this makes is possible for editors to add new tooltips anywhere. It is possible to chain [multiple selectors](https://api.jquery.com/multiple-selector/) by separating them with a comma. Example: `label[for='reference_author_names_string'], label[for='reference_title']`

###### selector_enabled [default=false]
Hides selector-based tooltips if disabled.



##### Where is my tooltip?
*   Are you logged in? Tooltips are only visible to logged-in users.
*   Are there other working tooltips on the page? If not, then a developer may have to enable tooltips on that page. If you're feeling adventurous, browse the HTML source of the page and look for this line "`Tooltips are enabled on this page`".
*   Key-based tooltips: Is `key_enabled` set to true?
*   Key-based tooltips: Has the key been added to a page by a developer? Editors can add and edit any key-based tooltips, but adding the code that actually shows them on the page can only be done by a developer.
*   Selector-based tooltips: Is `selector_enabled` set to true?