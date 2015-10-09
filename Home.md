The Connections Hub WordPress plugin aggregates content from multiple posts or sites into a single hub site by means of a "connection" custom post type.  A connections post can be maintained manually or synched with a local WordPress site, remote WordPress site using the Connections Spoke plugin, or an RSS feed.

## Installation
1. Extract the Connections Hub files to a folder within the WordPress plugins folder.
2. For Connections site, navigate to the site's plugin page and activate the Connections Hub plugin.

## Usage
To use the plugin, create a "hub" site where content will be aggregated.  Enable the Connections Hub plugin on this site and then create connection posts.  The most common connection that is made is between people.  In this use case, the sort title in the Connection Information panel would be the person's name.

### Manual Update Options
The connection post "manual connection type" option is used when the connection content is only in the hub site. 

### Synchronization Update Options
The connection post "synch connection type" option is used when the connection content in the hub site is synchronized with content from another site.

- To synchronize a connection post with a site in the same instance of WordPress, include the site's URL in the Connection Information panel.  

- To synchronize a connection post with a site on the a remote instance of WordPress, Be sure to install the [Connections Spoke](https://github.com/clas-web/connections-spoke/wiki) on that instance of WordPress and activate it on the site whose content will be synchronized.

- To synchronize a connection post with a site on a remote instance of another web publishing platform, choose RSS Feed as the site type in the Connection Information panel and include the URL to one of the site's RSS feeds.



