The `config.ini` file has almost all the settings you may need to configure your imageboard. I think. Don't quote me on that one.

## General Settings

These include things like the port for HTTPS, HTTP, and directories for assets.

| Value | Description | Default Value |
| --- | --- | --- |
| `admin_login_external` | Not used. May control if admins can login from external IPs (ie not 192.186.x.x) | `true` |
| `use_proxy` | Not used. Really should be used. Will control if server looks at IPs from the peer socket or X-Forwarded-For | `false` (why?) |
| `https_port` | The port that the HTTPS connection is bound to | `2337` |
| `http_port` | The port that the HTTP connection is bound to | `1337` |
| `template_dir` | The directory that the templates are stored in | `views` |
| `static_dir` | The directory that the static assets will be stored in (`/static/assets/`) | `assets` |

## MySQL Settings

Laine.jpeg uses MySQL for it's databased (It's recommended you set up phpMyAdmin). This is used for accessing databases.

| Value | Description | Default Value |
| --- | --- | --- |
| `user` | The username for the MySQL user | `laine2` |
| `db` | The database to use for Laine.jpeg | `laine2` |
| `pass` | The password for the user | _(Blank)_ |

## Adding boards

It's rather easy to add boards to Laine.jpeg. It only takes ~5 lines.

| Value | Description | Example |
| --- | --- | --- |
| _(section name)_ | Must start with `board_`. The value after this is the board id. | `board_l` |
| `title` | The title of the board. This is what is put in the page title. | `Late Night Shitposting` |
| `desc1` | This is the short description of the board that shows up in the board listing and in the header. | `Random` |
| `desc2` | This is the longer description of the board that shows up under the header. | `A mix of AIDS, cancer, and Smallpox.` |
| `rank` | This is the rank in the boards that it places in. It starts at one and goes up. 1 is the top. | `1` |
| `noimg` | Enable this for a text only board. | `(not set)` |

## Adding roles

So, you want your staff to have different permissions. That's normal. It's quite easy in Laine.jpeg.

| Value | Description | Example |
| --- | --- | --- |
| _(section name)_ | Must start with `role_`. The value after this is the role name. | `role_janitor` |
| `prefix` | This is the text that goes before the username. | `JANITOR.` |
| `color` | This is the color of the name that shows up. Hex only. | `1B6BFF` |
| `delete_reply` | Can this role delete replies? | `true` |
| `mark_thread` | Can this role mark threads for deletion? | `false` |
| `lock_thread` | Can this role lock and unlock threads? | `true` |
| `pin` | Can this role pin and unpin threads? | `false` |
| `use_html` | Can this role use HTML in their message? | `false` |
| `ban` | Can this role ban IPs? | `false` |
| `add_note` | Can this role add notes to IPs? | `true` |
| `view_log` | Can this role view the admin log? | `false` |
| `view_server_log` | Can this role view the server log? | `false` |
| `override_board_permission` | Is a person with this role bound to certain boards? | `true` |
