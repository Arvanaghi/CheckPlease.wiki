### Cursor position

A sandbox or idle user may have its cursor in the same position on the screen after several seconds, minutes, or hours of system uptime. Get the cursor coordinates, wait a specified number of seconds, and then check the coordinates again. If the coordinates are the same, the payload will not execute.

**Example:** Check for a new cursor position after 300 seconds (5 minutes)
```
.\cursor_position.ps1 300
```

### Mouse clicks

Mouse clicks can be a good indicator of user activity on a system. Specify a number of mouse clicks required by the user before executing the payload.

**Example:** Execute after 8 clicks. 
```
.\mouse_clicks.ps1 8
```

### Username

Ensure the username running your payload is the one you expect.

**Example**: Only execute if user is "Chris Truncer"
```
.\username.ps1 "Chris Truncer"
```

### Microsoft Word Custom Dictionary Entries

Seldom used systems and perhaps sandbox environments will not have custom dictionary entries (from "Add to Dictionary") in Microsoft Word. Check for a minimum number of entries in the custom dictionary.

**Example:** Require at least one word to have been added to Microsoft Word's custom dictionary.
```
.\msword_custom_dict_size.ps1 1
```