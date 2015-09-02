All Connections posts that are marked as synch need to be synched manually through the admin interface or automatically through a cron job.

**Admin Inteface**

Check or synch all of the Connections on the site.

- ***Check Connections:*** All of the synch Connections will be checked to ensure that the remote content can be accessed.
- ***Synch Connections:*** All of the synch Connections will be synched with the updated content.
- ***Show only errors:*** When this is selected, then only synch attempts that failed will be shown. 

**CRON Job**

An example CRON job that will be performed every morning at 4AM:

`0 4 * * * /usr/bin/curl --silent --user-agent Chrome http://__connections_site__/?synch-connections`

