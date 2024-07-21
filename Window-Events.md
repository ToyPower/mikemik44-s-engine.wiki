`Here is a list of all the window events and what params they have`

`**windowResize:**`
`*     window - The window of the application`
`*     width - the new width of the window`
`*     height - the new height of the window`
`*     oldWidth - the width before the change`
`*     oldHeight - the height before the change`
`*     - can be canceled by returning false`

`**windowShutdown:**`
`*     window - the window of the application`
`*     - can be canceled by returning false`

`**windowKeyTyped:**`
`*    window - The window of the application`
`*    character - the character that was typed`

`**windowKeyPress:**`
`*    window - the window of the application`
`*    key - the key pressed`
`*    keycode - the scancode of the key`
`*    mod - the modification of the key`

`**windowKeyRelease:**`
`*     window - the window of the application`
`*     key - the key pressed`
`*     keycode - the scancode of the key`
`*     mod - the modification of the key`

`**windowKeyDown:**    -This represents helding the key`
`*     window - the window of the application`
`*     key - the key pressed`
`*     keycode - the scancode of the key`
`*     mod - the modification of the key`

`**windowButtonPress:**`
`*    window - the window of the application`
`*    button - the button pressed`
`*    mod - the modification of the button`

`**windowButtonRelease:**`
`*    window - the window of the application`
`*    button - the button pressed`
`*    mod - the modification of the button`

`**windowMouseScroll:**`
`*    window - the window of the application`
`*    xoff - the offset of the scroll in x direction`
`*    yoff - the offset of the scroll in y direction`

`**windowMouseMove:**`
`*    window - the window of the application`
`*    x - The x position of the mouse`
`*    y - the y position of the mouse`