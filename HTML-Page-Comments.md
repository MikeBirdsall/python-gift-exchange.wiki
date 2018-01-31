Some comments in early days of design, before it's appropriate to use issues.

### 00-SiteInitialization
* `</br>` should be `<br>` (for HTML) or` <br />` (for XHTML)
* Empty `<tr></tr>` requires a child element
* Closed table `</table>` twice, lines 35 and 37

1/31-Cleaned up errors - this should be removed and made a Tk page since this is part of initialization
### 01-Admin-Site-Actions
* Line 14,29 Need quotes `<table border='1'>`
* Line 17,18,20, ... `</td> without matching <td>`
* Line 43 `</br> should be <br> (for HTML) or <br />` (for XHTML)
* Need `</form>`

1/31-Cleaned up errors
### 01-Admin-Site
* Line 14,21 Need quotes `<table border='1'>`
* `</td> without matching <td>`
* missing `</label>` (And what does empty `<label>` do?
* `</br>` should be `<br>` (for HTML) or `<br />` (for XHTML)
* Need `</form>`

1/31-Cleaned up errors
### 01-CreateUser
* Closed table `</table>` twice
* Need navigation button back to Home, perhaps elsewhere as well?

1/31-Cleaned up massive errors had buttons vice text input
### 01-SiteAdminCalendar
* `<table height=>` not valid attribute, needs css (`<table style="...">`)
* Need quotes around attribute values, center, top, fuschia, ...
* What do colors mean? Should we have legend?
* Need `</form>`

1/31-Updated all calendars with legend and remove <form... since not a form for any
might have missed a few quotes for colors
### 02-Admin-Group


