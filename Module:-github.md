This module shows the unread notification count using the GitHub API.

### Basic settings
~~~ ini
[module/github]
type = internal/github

; Accessing an access token stored in file
token = ${file:/path/to/file/containing/github/access.token}

; Accessing an access token stored in an environment variable
token = ${env:GITHUB_ACCESS_TOKEN}

; Weather empty notifications should be displayed or not
empty-notifications = false
~~~

### Additional formatting
~~~ ini
; Available tags:
;   <label> (default)
format = <label>

; Available tokens:
;   %notifications% (default)
label = %notifications%
~~~