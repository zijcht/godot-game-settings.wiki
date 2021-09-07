# Boolean
Suitable for cases where the setting can either be "on"/"active" or "off"/"inactive", such as toggling fullscreen, gore, flashing lights, gamepad vibrations, etc.
* `"value"` should be a `boolean`.
___
# Option List
Creates a dropdown menu containing a list of items. Only one item can be selected and be active at a time. Useful for any setting that can be a variety of things, such as window scale, window resolution, graphics quality, etc.
* `"value"` should be a `number`.
* `"value"` corresponds to the **index** of the items not their **IDs**.
* The list items can be modified through the **"Items"** button at the top of the editor when this node is selected.
* If customizing this element with themes is too difficult or time-consuming, you can consider using Arrow Lists.
___
# Arrow List
A list of items that can be selected with the left or right arrows on the element. Can be used in place of an Option List as they're practically the same.
* `"value"` should be a `number` (int).
* The list items can be modified through the **"List"** property in the inspector when this node is selected.
* If `wrap_value` is true, the value will be wrapped back to the other side when the index reaches the end of the list. For example, if `list = [a, b, c]`, clicking on the right arrow when the index is on `c` will return the index back to `a` and vice versa. 
* The texture of the arrows can be changed by changing the `icon` property of `PrevBtn` and `NextBtn` in `ggsArrowList.tscn`.
___
# Slider
A slider that can be used to quickly choose a number that's in the slider range. Usually used for audio volume, mouse sensitivity, and similar settings.
* `"value"` should be a `number` (float).
* The range can be set using the related properties in the inspector.
___
# Text Field
A text field, suitable for getting and saving textual information from the player, such as a profile name.
* `"value"` should be a `string`.
* If the input is always a number, try using a Number Field instead.
___
# Number Field
A text field that only accepts numbers. The number should be in the range.
* `"value"` should be a `number` (float).
* The range can be set using the related properties in the inspector.
___
# Keybind Components
A button that can be used to change keyboard, mouse, and gamepad keybinds.
* `"value"` should be a `number` (int) and it should be a valid `scancode` (keyboard) or `button_index`(mouse and gamepad).
* You can find the `scancode` of a particular keyboard key by pressing "F1" in the editor and searching `KEY_*` (e.g. *KEY_SPACE*, *KEY_D*).
* You can find the `button_index` of a particular mouse button by pressing "F1" in the editor and searching `BUTTON_*` (e.g. *BUTTON_LEFT*, *BUTTON_WHEEL_UP*).
* You can find the `button_index` of a particular gamepad button by pressing "F1" in the editor and searching `JOY_*` (e.g. *JOY_DPAD_RIGHT*, *JOY_XBOX_X*).
* You can find the possible values for `axis` by pressing "F1" in the editor and searching `JOY_AXIS_*` (e.g. *JOY_AXIS_0, *JOY_AXIS_2*).
* Assigning an `animated_texture` to the `texture` will use the frames of that texture to show glyph icons instead of plain text. See the `ggsKeybindGp` component for an example. This works for both keyboard and gamepad components.
* Note that the frame index should correspond to the scancode/button index of that key/button. For example, the image for the Xbox (X) button should be on frame number `2`, as the button index of the (X) button is `2`. Additionally, all of the frames should have the same canvas size. Frames 22+ are used for analog stick icons.
* The `animated_texture` should be local-to-scene otherwise it'll be shared among all of the instances of the component. If local-to-scene did not fix the issue, you can right-click on the texture of each individual instance and select "Make Unique".

___
# Reset Button
Resets all of the connected components back to their default value.
* Use the `Settings Node` property in the inspector to add components that'll be affected by the button.
___