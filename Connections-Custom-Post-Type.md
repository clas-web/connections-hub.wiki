The Connections custom post type contains all the information on an individual connection (usually a single person).  

- *Username*: The WordPress username for the user, used as a key for the Connections Post. 
- *Sort Title*: The title to use when sorting the posts for display.
- *Connection Type*: There are two primary types of Connection types:
	- *Manual*:  The post's data is entered manually on the Connections site.
	- *Synch*:  The post's data is synched from an outside source such as another WordPress blog or site, or RSS feed.  When synch is selected there are several new parameters:
		- *URL*:  The url of the site.
		- *Site Type*: WordPress site or RSS Feed.
		- *Synch Info*: Data collected on last attempted synch (appears in the Connection Type meta box). 
- *Content*: The content that will be displayed in the "Summary" page for the Connections post.
- *Search Content*: Generated from the content to assist with better search results.
- *Connections Group*: The category the user belongs to, such as department or division.
- *Connections Link*: The tags or links that will be used to link the Connections together. 
- *Contact Information*: The contact information is synched from the user's site if the Connections Spoke plugin is activated on the remote site.  Otherwise, the Contact Information will be entered manually via the "Edit Connection" page.

*Note*: When synching to a remote WordPress site, the [Connections Spoke](https://github.com/clas-web/connections-spoke) plugin must be activated on the remote site.
