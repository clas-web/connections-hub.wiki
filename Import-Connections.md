Connections can be imported using a CSV file. Any users in the file that already exist will be updated with the data in the file.

- ***Required fields***: `username`, `title`, `sort-title`, `entry-method`, `site-type`, `url`, `connection-group`, `connection-link`, `contact-info`
- ***All fields***: `username`, `title`, `slug`, `sort-title`, `entry-method`, `site-type`, `connection-group`, `connection-link`, `contact-info`, `content`

Field Descriptions

- ***username***: The WordPress username for the user, used as a key for the Connections Post. If the same username appears multiple times in the file, then the first entry will only be used, except in the case of connection-group and connection-link (see below).
- ***title***: The title of the post, usually the user's full name.
- ***slug***: The slug for the Connections post.
- ***sort-title***: The title to use when sorting Connections posts for display.
- ***entry-method***: The type of connection, either "manual" or "synch".
- ***site-type***: The type of content to synch to, either "wp" for WordPress site or "rss" for RSS feed.
- ***url***: The url of the remote site to synch to.
- ***connection-group***: The category or list of comma-separated categories the user belongs to. If a user appears multiple times in the file, then the all the connection-group values will be merged together and added to the resulting Connections post.
- ***connection-link***: The list of comma-separated tags that will be used to link the Connections together. If a user appears multiple times in the file, then the all the connection-link values will be merged together and added to the resulting Connections post.
- ***contact-info***: The contact information for the user.  When the contact information is displayed, the content will be formatted using wpautop.
- ***content***: The summary content for the post used for manual Connection posts.