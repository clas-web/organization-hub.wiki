Organizational Hub allows you to create, edit and archive users, sites and posts via comma-separated values (CSV) files.  All CSV files that contain data to be used for creating users, sites and posts must contain field names in the first line of the file and must use commas to separate different values.  If a given value has a comma in it, then this value must be enclosed in quotes.  Applications like Google spreadsheets and Microsoft Excel have options for exporting as CSV.
## User Upload Instructions
Organizational Hub users can be uploaded by means of a CSV file that has the following format.  The first line of this file should be the following field names: username, category, first_name, last_name, description, email, site_domain, site_path, connections_sites, type

* category: department, unit, program
* description: position title
* type: faculty, staff, student
* site_domain: domain of the server of your WordPress site (or one of its mapped domains)
* site_path: name of site to be created for a user

## Site Upload Instructions
Organizational Hub can be used to create any kind of sites by uploading a CSV file with the following field names (must be in the first line of the file): site_name, site_title, site_description, username, password, user_email, user_role


## Multisite Post Upload Instructions 
Organizational Hub can be used to add posts to an existing site.  It can also be used to edit or delete existing posts or add, edit or delete taxonomy terms.  All of this is done by means of CSV files with the appropriate header lines.  The first column of each row indicates how the row should be processed.

h : Indicates that the row contains header information (usually the first row of the spreadsheet). All rows before the first header row are ignored.

\# : Comments out the row. This row will be ignored and not processed at all.

<<include File Upload UI>>
Posts and Pages

These four fields are required for all posts and pages.

* site : The slug of the site.
* type : "post" or "page" or a custom post type.
* action : The action to take on the object. There are a number fo actions that can be taken. Further details on each of the actions are detailed under the type section.
* * add : Adds a post or page, but does not check for duplicates before creation.
* * update : Updates a post or page, if it exists.
* * replace : Replaces a post or page, if it exists, otherwise it creates the post.
* * prepend : Prepends data to a post or page's excerpt and content.
* * append : Appends data to a post or page's excerpt and content.
* * delete : Deletes a post or page.
* * grep : Updates a portion of a post or page using a regex expression and replacement text. Requires the "subject" column. Valid subject values: "title", "excerpt", "content", "slug", "guid"
* title : The title of the post or page.

For more detailed instructions about header and various other fields that can be used, see:
[https://github.com/clas-web/multisite-csv-importer](https://github.com/clas-web/multisite-csv-importer)
