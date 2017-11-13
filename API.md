Laine.jpeg now has an API! The API has three queries. `boards`, `threads`, and `posts`. The results is either a JSON serialized object or "err 500", but be sure to check the error code.

# Boards

It's simple to get the list of boards. Simply HTTP GET `/api/boards`. You should get back a list of boards. The format is as follows:

| Property | Description | Example value |
| --- | --- | --- |
| `desc1` | This is the name put in the header and the name used in board listing. | `"Random"` |
| `title` | This is the text that goes in the HTML title. | `"Late Night Shitposting"` |
| `desc2` | This is the description printed under the header. | `"A mix of AIDS, cancer, and Smallpox."` |
| `id` | This is the path to the board. | `"l"` |

# Threads

Again, quite simple to get a list of threads. This can be found at `/api/threads` and make sure to add the GET query value `board` (ie. `board=l`)

| Property | Description | Example value |
| --- | --- | --- |
| `id` | This is the ID of thread | `2032237677` |
| `pinned` | This is if the thread is pinned or not |  `true` |
| lastupdate | This is the last update in seconds since an epoch. This is usually 00:00:00 UTC January 1st, 1970 (see http://www.lua.org/manual/5.1/manual.html#pdf-os.time) |  `1510607461` |
| locked | This is if the thread is locked or not |  `false` |
| name | This is the name of the thread |  `"SO LUNA NOW SUPPORTS WEBMS"` |

# Posts

This can be found at `/api/posts`. This requires `board` and `id` arguments.

| Property | Description | Example value |
| --- | --- | --- |
| `hasimg` | Does it have an image? | `false` |
| `post` | This is the meat of the post. | `"not entirely sure why the other thread got deleted when it got unpinned tbh"` |
| `admin` | This is the admin that posted it, if any. May not be there. | `"ADMIN.Sam"` |
| `date` | This is the time it was posted. See `lastupdate` under Threads. | `1510353500` |
| `img` | This is the image or webm | `"/imgs/l/2032237677/85G4S7U-VoQUB4CkJ8LlQuu6eFkV2WP047O7Ax6823O~.webm"` |
| `hasvid` | This is if the post has a webm attached. | `true` |
| `id` | This is the post ID. | `463` |