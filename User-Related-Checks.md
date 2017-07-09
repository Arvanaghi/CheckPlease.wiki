### User prompt

Prompting a user to click "OK" on a pop-up dialog box can be a good way to ensure a user both exists and is active on the target system. This check uses `user32.dll`'s `MessageBoxW` function, which allows you to customize the content of the pop-up box, the number of options (e.g. Yes, No, Cancel), and if an icon should appear. 

Customize the title and the message of the dialog box to present by passing the title first and the message second.

**Example:** Present a dialog box with title "Security Update" and message "Your system has updated successfully."

```
.\user_prompt.ps1 "Security Update" "Your system has been updated successfully."
```
<img src="https://arvanaghi.com/hostedimages/userprompt.gif" width="450">

### Cursor position

A sandbox or idle user may have a cursor in the same position on the screen after several seconds, minutes, or hours. Get the cursor coordinates, wait a specified number of seconds, and then check the coordinates again. If the coordinates are the same, the payload will not execute.

**Example:** Check for a new cursor position after 3 seconds (impractically low number of seconds for purposes of the .gif)
```
.\cursor_position.ps1 3
```
<img src="https://arvanaghi.com/hostedimages/cursorpos.gif" width="450">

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
<img src="https://arvanaghi.com/hostedimages/usernamerb.png" width="450">

### Microsoft Word Custom Dictionary Entries

Seldom used systems and perhaps sandbox environments will not have custom dictionary entries (from "Add to Dictionary") in Microsoft Word. Check for a minimum number of entries in the custom dictionary.

**Example:** Require at least one word to have been added to Microsoft Word's custom dictionary.
```
.\msword_custom_dict_size.ps1 1
```