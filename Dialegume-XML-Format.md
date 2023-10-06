# Dialegume XML Format
Dialegume uses a subset of XML for storing everything from scripts to character data. This is so that writers are able to easily edit any text in game without having to use a custom editor. For example, the first draft of the sample dialog included with the Dialegume was written before any code for Dialegume was written. 

Using XML also helps integrate with tools outside of Godot. Before Dialegume's custom parser was added, pybabel was used to generate `.pot` files. The XML files were handled through the normal XML/HTML parser from that library.

## File Types
The following file formats are recommended, but are not required.
* .dlgm.xml - dialog, character, or item file without any wrapper.
* .dlgm.html - dialog, character, or item file with a HTML wrapper.

The following file formats are considered deprecated, and are only supported because the original test files use these extensions.
* .dxml - dialog files
* .cxml - character files
* .ixml - item files
* .tldr-dxml - dialog file
* .tldr-cxml - character file
* .tldr-ixml - item file

## Tag List
The following is a list of tags available to use. The following attributes are allowed on all tags.

id - Similar to meaning in HTML. Identifies a specific tag. This should always be unique when it is given.

class - Similar to meaning in HTML. Identifies a specific subset of tags. The same class can be shared among many tags. This is currently not used, but is reserved for future use.

### `conversation` tag
The `conversation` tag indicates the enclosed content is dialog (as opposed to a character or item). This used to be the `dialog` tag. The use of `dialog` is deprecated to prevent clashes with the HTML `dialog` tag.

### `enter` tag
Indicates a new object is entering the script. Either `chr_id` _**or**_ `itm_id` must be defined. If `chr_id` is defined, then either `chr_data` must be defined and the tag be empty _**or**_ the tag must contain exactly one `character` child element with appropriate children. If `itm_id` is defined, then either `itm_data` must be defined and the tag be empty _**or**_ the tag must contain exactly one `item` child element with appropriate children. `side` must be defined.

chr_id - ID that will be used to identify the character later in the script.

chr_data - Path to the file storing character data.

itm_id - Same as `chr_id`, but for items.

itm_data - Same as `chr_data`, but for items.

side - The side of the screen the character or item should be placed on.

priority - The priority of the character. This is used to indicate which character on a given side is the most important.

### `line` tag
The `line` tag is used to indicate a character is saying something. The enclosed text is the bbcode formatted text to be displayed on-screen. If `chr_id` is not given, the line is assumed to be narration.

chr_id - The character who is speaking the line.

emotion - The emotion image the character should use when saying a line.

inverted - Setting this to true or yes will make the character face the opposite way from how they normally would, given where they are currently standing. This is useful for making characters look off-screen. Will un-invert the character when set to false or no.

### `narration` tag
The same as `line` tag, but better used to indicate narration is happening. It has the exact same attributes as `line`.

### `trigger` tag
Used to send a signal to the rest of the game. `event` must be set.

event - String included in the signal to send to the rest of the game.

This element should always be empty.

### `move` tag
Used to move characters or items around the scene. Either `chr_id` _**or**_ `itm_id` must be defined.

chr_id - The character who is moving.

itm_id - The item that is moving.

side - The side the character or item should be moved to.

priority - The priority the character or item should be set to.

inverted - Inverts the character when set to true or yes. Will un-invert the character when set to false or no.

This element should always be empty.

### `exit` tag
Used to allow characters or items to leave the scene. Either `chr_id` _**or**_ `itm_id` must be defined.

chr_id - The character who is leaving.

itm_id - The item that is leaving.

This element should always be empty.

### `skip` tag
Used to enable or disable the skipping of dialog. Either `allow` _**or**_ `block` must be specified.

allow - Will allow skipping when set to true or yes. The opposite occurs when set to false or no.

block - Will block skipping when set to true or yes. The opposite occurs when set to false or no.

This element should always be empty.

### `text` tag
Used to enable or disable the name tag. Either `show` _**or**_ `hide` must be specified.

show - Will show the name tag when set to true or yes. The opposite occurs when set to false or no.

hide - Will hide the name tag when set to true or yes. The opposite occurs when set to false or no.

This element should always be empty.

### `delay` tag
Used to have the script pause for a moment when doing something like moving characters around. `time` must be specified.

time - The number of seconds to wait.

This element should always be empty.

### `decision` tag
Used to define a decision the player can make. Direct children (not grandchildren) must be `branch` elements.

### `branch` tag
Used to define one of the options available to the player. Must be the direct child of a `decision` tag. `title` attribute must be defined. The enclosed elements will be the conversation that occurs when the branch is selected.

title - Defines the text that will display for the user to select.

inactive - The branch will start deactivated (not selectable.) This state can be changed later at runtime via the `activate` and `deactivate` tags.

default - Whether the branch should be selected as default. When multiple branches have this set, the last active branch with default set will be selected by default.

### `activate` tag
Turns on a `branch`. The `branch` attribute must be defined.

branch - ID of the `branch` to enable.

This element should always be empty.

### `deactivate` tag
Turns off a `branch`. The `branch` attribute must be defined.

branch - ID of the `branch` to disable.

This element should always be empty.

### `jump` tag
Skips the dialog to a specific point. The `point` attribute must be defined.

point - The `id` of the tag to jump to.

This element should always be empty.

### `character` tag
The `item` tag indicates the enclosed content is a character (as opposed to dialog or an item). `title` must be specified.

title - The name of the character.

### `emotion` tag
Defines an image the character can use for emotion. `name` and `image` must be specified. `alt` should be specified for accessibility.

name - Name of the emotion. This is used to select the emotion in `line` tags.

image - Path to the image to use.

alt - Text describing the image for screen readers.

scale - Defines a scale to use for the image. Useful when images are too large or small.

### `item` tag
The `item` tag indicates the enclosed content is an item (as opposed to dialog or a character). `title` must be specified.

title - The name of the item.

### `state` tag
Defines an image for the item. `name` and `image` must be specified. `alt` should be specified for accessibility.

name - Name of the state.

image - Path to the image to use.

alt - Text describing the image for screen readers.

scale - Defines a scale to use for the image. Useful when images are too large or small.