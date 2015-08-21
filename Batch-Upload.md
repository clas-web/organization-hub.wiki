The Batch Upload page allows an administrator either on the network admin or site admin to perform a large amount of actions through the use of a CSV file.  The items are uploaded via a CSV file on the [Upload](#upload-batch-items) tab, then items can be viewed or processed in the [List](#list-and-process-batch-items) tab.

### Upload Batch Items

Batch Upload allows for the addition, modification, or removal of vast amounts of data through the use of a CSV file.  Below are the supported types, which each support a number of actions.  Each actions has different required fields / columns that must be present in the CSV file in order to process the item.  Using Batch Upload via the network admin interface requires the site name / slug, but the site admin interface does not require the site column.  Examples of batch upload CSV files can be found in the [examples/upload](https://github.com/clas-web/organization-hub/tree/master/examples/upload) folder.

**Supported Types:**

- ***[post](#type-post):*** Add, modify, and delete posts and custom post types.
- ***[page](#type-page):*** Add, modify, and delete pages.
- ***[link](#type-link):*** Add, modify, and delete links.
- ***[taxonomy](#type-taxonomy):*** Add, modify, and delete taxonomy terms.
- ***[site](#type-site):*** Add, modify, delete, and archive WordPress sites.
- ***[user](#type-user):*** Add, modify, and delete WordPress users.
- ***[option](#type-option):*** Add, modify, and delete site options.

#### Type: post

**Supported Actions:**

- ***[add](#type-post-action-add):*** Add a new post to a site.  If a post with the same title already exists, then the post will not be created.
- ***[update](#type-post-action-update):*** Updates an existing post on a site.  If a post with a matching title does not exist, then it will not be created.
- ***[replace](#type-post-action-replace):*** Adds or updates a post on a site.  If a post with a matching title exists, then it will be updated.  If a matching post is not found, then it will be created.
- ***[prepend](#type-post-action-prepend):*** Prepend content to the start of the post's excerpt or content.
- ***[append](#type-post-action-append):*** Append content to the start of the post's excerpt or content.
- ***[delete](#type-post-action-delete):*** Deletes a post for a site.
- ***[rename](#type-post-action-rename):*** Renames a post by changing it's title.
- ***[grep](#type-post-action-grep):*** Search through a field in a post using a regular expression.  If the title of the post is not specified, then the grep will be performed on all posts in the site.
- ***[add-taxonomy](#type-post-action-add-taxonomy):*** Adds to the post's existing terms for the taxonomy by adding these taxonomy terms(s).
- ***[update-taxonomy](#type-post-action-update-taxonomy):*** Overwrites the post's existing terms for the taxonomy and replaces with these taxonomy term(s).
- ***[delete-taxonomy](#type-post-action-delete-taxonomy):*** Deletes the post's terms for the taxonomy that matches these taxonomy term(s).
- ***[add-meta](#type-post-action-add-meta):*** Adds a custom field / metadata for the post.  If the meta field already exists, then it will not be updated.
- ***[update-meta](#type-post-action-update-meta):*** Updates an existing custom field / metadata for the post.  If the meta field does not exist, then it will not be created.
- ***[replace-meta](#type-post-action-replace-meta):*** Adds or updates an existing custom field / metadata for the post.  If the meta field does not exist, then it will be created.  If the meta field exists, it will be updated.
- ***[delete-meta](#type-post-action-delete-meta):*** Deletes a custom field / metadata for the post.
- ***[copy-meta](#type-post-action-copy-meta):*** Creates a copy of the custom field / metadata with a new name.  If the field does not exists, a copy will not be made.  If the new field already exists, it will be overwritten.

##### Type: post, Action: add

- ***required fields:*** type, action, site, title
- ***all supported fields:*** type, action, site, title, excerpt, content, post-type, date, author, slug, guid, status, password, categories, tags, taxonomy-{name}, meta-{name}

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the post.
- ***excerpt:***  The excerpt of the post.
- ***content:*** The content of the post.
- ***post-Type:*** The type of the post.  Only should be included if the post type is custom.
- ***date:*** The creation date of the post.
- ***author:*** The username of the author for the post.
- ***slug:*** The name/slug of the post used to generate the permalink.
- ***guid:*** The guid ("Globally Unique Identifier") url used for WordPress feeds.  Needs to be a unique url.
- ***status:*** The status of the post, such as "publish", "draft", "pending", etc.
- ***password:*** The password for a secured post.
- ***categories:*** The category/categories of the post.  If the category does not exist, then the category will be created.  If the category should be created in a hierarchy, then the format should be "parent > child".  If the parent or any ancestors of a category have not been created, then they will be created.  Multiple categories should be separated by a comma with categories containing commas enclosed in quotes (").
- ***tags:*** The tag/tags of the post.  If the tag does not exist, the the tag will be created.  Multiple tags should be separated by a comma with tags containing commas enclosed in quotes (").
- ***taxonomy-{name}:*** Any custom taxonomy terms to associate with the post.  For example, to add a taxonomy term for "connection-group" used for the connections custom post Type: "taxonomy-connection-group".  If the taxonomy term does not exist, then the term will be created.  If the taxonomy is hierarchical and the term should be created in a hierarchy, then the format should be "parent > child".  If the parent or any ancestors of a term have not been created, then they will be created.  Multiple terms for the taxonomy should be separated by a comma with terms containing commas enclosed in quotes (").
- ***meta-{name}:*** A custom field / meta data for the post.  For example, to add a meta field for "profile-site-url" as a custom field for a post: "meta-profile-site-url".

##### Type: post, Action: update

- ***required fields:*** type, action, site, title
- ***all supported fields:*** type, action, site, title, excerpt, content, post-type, date, author, slug, status, password, categories, tags, taxonomy-{name}, meta-{name}

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the post.
- ***excerpt:*** The excerpt of the post.
- ***content:*** The content of the post.
- ***post-Type:*** The type of the post.  Only should be included if the post type is custom.
- ***date:*** The creation date of the post.
- ***author:*** The username of the author for the post.
- ***slug:*** The name/slug of the post used to generate the permalink.
- ***status:*** The status of the post, such as "publish", "draft", "pending", etc.
- ***password:*** The password for a secured post.
- ***categories:*** The category/categories of the post.  If the category does not exist, then the category will be created.  If the category should be created in a hierarchy, then the format should be "parent > child".  If the parent or any ancestors of a category have not been created, then they will be created.  Multiple categories should be separated by a comma with categories containing commas enclosed in quotes (").
- ***tags:*** The tag/tags of the post.  If the tag does not exist, the the tag will be created.  Multiple tags should be separated by a comma with tags containing commas enclosed in quotes (").
- ***taxonomy-{name}:*** Any custom taxonomy terms to associate with the post.  For example, to add a taxonomy term for "connection-group" used for the connections custom post Type: "taxonomy-connection-group".  If the taxonomy term does not exist, then the term will be created.  If the taxonomy is hierarchical and the term should be created in a hierarchy, then the format should be "parent > child".  If the parent or any ancestors of a term have not been created, then they will be created.  Multiple terms for the taxonomy should be separated by a comma with terms containing commas enclosed in quotes (").
- ***meta-{name}:*** A custom field / meta data for the post.  For example, to add a meta field for "profile-site-url" as a custom field for a post: "meta-profile-site-url".

###### Type: post, Action: replace

- ***required fields:*** type, action, site, title
- ***all supported fields:*** type, action, site, title, excerpt, content, post-type, date, author, slug, guid, status, password, categories, tags, taxonomy-{name}, meta-{name}

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the post.
- ***excerpt:*** The excerpt of the post.
- ***content:*** The content of the post.
- ***post-Type:*** The type of the post.  Only should be included if the post type is custom.
- ***date:*** The creation date of the post.
- ***author:*** The login name of the author for the post.
- ***slug:*** The name/slug of the post used to generate the permalink.
- ***guid:*** The guid ("Globally Unique Identifier") url used for WordPress feeds.  Needs to be a unique url.
- ***status:*** The status of the post, such as "publish", "draft", "pending", etc.
- ***password:*** The password for post for a secured post.
- ***categories:*** The category/categories of the post.  If the category does not exist, then the category will be created.  If the category should be created in a hierarchy, then the format should be "parent > child".  If the parent or any ancestors of a category have not been created, then they will be created.  Multiple categories should be separated by a comma with categories containing commas enclosed in quotes (").
- ***tags:*** The tag/tags of the post.  If the tag does not exist, the the tag will be created.  Multiple tags should be separated by a comma with tags containing commas enclosed in quotes (").
- ***taxonomy-{name}:*** Any custom taxonomy terms to associate with the post.  For example, to add a taxonomy term for "connection-group" used for the connections custom post Type: "taxonomy-connection-group".  If the taxonomy term does not exist, then the term will be created.  If the taxonomy is hierarchical and the term should be created in a hierarchy, then the format should be "parent > child".  If the parent or any ancestors of a term have not been created, then they will be created.  Multiple terms for the taxonomy should be separated by a comma with terms containing commas enclosed in quotes (").
- ***meta-{name}:*** A custom field / meta data for the post.  For example, to add a meta field for "profile-site-url" as a custom field for a post: "meta-profile-site-url".

###### Type: post, Action: prepend

- ***required fields:*** type, action, site, title
- ***all supported fields:*** type, action, site, title, excerpt, content

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the post.
- ***excerpt:*** Content to prepend to the post's excerpt.
- ***content:*** Content to append to the post's content.

###### Type: post, Action: append

- ***required fields:*** type, action, site, title
- ***all supported fields:*** type, action, site, title, excerpt, content

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the post.
- ***excerpt:*** Content to prepend to the post's excerpt.
- ***content:*** Content to append to the post's content.

###### Type: post, Action: delete

- ***required fields:*** type, action, site, title
- ***all supported fields:*** type, action, site, title

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the post.

###### Type: post, Action: rename

- ***required fields:*** type, action, site, title, new-title
- ***all supported fields:*** type, action, site, title, new-title

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the post.
- ***new-title:*** The new title for the post.

###### Type: post, Action: grep

- ***required fields:*** type, action, site, subject, regex, replace-text
- ***all supported fields:*** type, action, site, title, post-type, subject, regex, replace-text

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the post.  If the title of the post is not specified, then all posts on the site will be searched for a match to the regex.
- ***post-Type:*** The type of the post.  If the title is not specified, then only posts of this post type will be searched.
- ***subject:*** The subject to search for a match for the regex.  Supported options are: excerpt, content.
- ***regex:*** The regular expression to used when searching for a match.
- ***replace-text:*** The text to replace the matching text with.

###### Type: post, Action: add-taxonomy

- ***required fields:*** type, action, site, title
- ***all supported fields:*** type, action, site, title, categories, tags, taxonomy-{name}

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the post.
- ***categories:*** The category/categories to add to the post's existing categories.  If the category does not exist, then the category will be created.  If the category should be created in a hierarchy, then the format should be "parent > child".  If the parent or any ancestors of a category have not been created, then they will be created.  Multiple categories should be separated by a comma with categories containing commas enclosed in quotes (").
- ***tags:*** The tag/tags to add to the post's existing tags.  If the tag does not exist, the the tag will be created.  Multiple tags should be separated by a comma with tags containing commas enclosed in quotes (").
- ***taxonomy-{name}:*** Any custom taxonomy terms to add to the post's existing taxonomy terms.  For example, to add a taxonomy term for "connection-group" used for the connections custom post Type: "taxonomy-connection-group".  If the taxonomy term does not exist, then the term will be created.  If the taxonomy is hierarchical and the term should be created in a hierarchy, then the format should be "parent > child".  If the parent or any ancestors of a term have not been created, then they will be created.  Multiple terms for the taxonomy should be separated by a comma with terms containing commas enclosed in quotes (").

###### Type: post, Action: update-taxonomy

- ***required fields:*** type, action, site, title
- ***all supported fields:*** type, action, site, title, categories, tags, taxonomy-{name}

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the post.
- ***categories:*** The category/categories of the post.  If the category does not exist, then the category will be created.  If the category should be created in a hierarchy, then the format should be "parent > child".  If the parent or any ancestors of a category have not been created, then they will be created.  Multiple categories should be separated by a comma with categories containing commas enclosed in quotes (").
- ***tags:*** The tag/tags of the post.  If the tag does not exist, the the tag will be created.  Multiple tags should be separated by a comma with tags containing commas enclosed in quotes (").
- ***taxonomy-{name}:*** Any custom taxonomy terms to associate with the post.  For example, to add a taxonomy term for "connection-group" used for the connections custom post Type: "taxonomy-connection-group".  If the taxonomy term does not exist, then the term will be created.  If the taxonomy is hierarchical and the term should be created in a hierarchy, then the format should be "parent > child".  If the parent or any ancestors of a term have not been created, then they will be created.  Multiple terms for the taxonomy should be separated by a comma with terms containing commas enclosed in quotes (").

###### Type: post, Action: delete-taxonomy

- ***required fields:*** type, action, site, title
- ***all supported fields:*** type, action, site, title, categories, tags, taxonomy-{name}

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the post.
- ***categories:*** The category/categories to remove from the post.  Multiple categories should be separated by a comma with categories containing commas enclosed in quotes (").
- ***tags:*** The tag(s) to remove from the post.  Multiple tags should be separated by a comma with tags containing commas enclosed in quotes (").
- ***taxonomy-{name}:*** Any custom taxonomy terms to remove from the post.  For example, to add a taxonomy term for "connection-group" used for the connections custom post Type: "taxonomy-connection-group".  Multiple terms for the taxonomy should be separated by a comma with terms containing commas enclosed in quotes (").

###### Type: post, Action: add-meta

- ***required fields:*** type, action, site, title, name, value
- ***all supported fields:*** type, action, site, title, name, value

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the post.
- ***name:*** The name of the custom field / metadata.
- ***value:*** The value of the metadata.

###### Type: post, Action: update-meta

- ***required fields:*** type, action, site, title, name, value
- ***all supported fields:*** type, action, site, title, name, value

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the post.
- ***name:*** The name of the custom field / metadata.
- ***value:*** The new value of the metadata.

###### Type: post, Action: replace-meta

- ***required fields:*** type, action, site, title, name, value
- ***all supported fields:*** type, action, site, title, name, value

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the post.
- ***name:*** The name of the custom field / metadata.
- ***value:*** The value of the metadata.

###### Type: post, Action: delete-meta

- ***required fields:*** type, action, site, title, name
- ***all supported fields:*** type, action, site, title, name

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the post.
- ***name:*** The name of the custom field / metadata.

###### Type: post, Action: copy-meta

- ***required fields:*** type, action, site, title, name, new-name
- ***all supported fields:*** type, action, site, title, name, new-name

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the post.
- ***name:*** The name of the custom field / metadata.
- ***new-name:*** The new name of the custom field.

#### Type: page

**Supported Actions:**

- ***[add](#type-page-action-add):*** Add a new page to a site.  If a page with the same title already exists, then the page will not be created.
- ***[update](#type-page-action-update):*** Updates an existing page on a site.  If a page with a matching title does not exist, then it will not be created.
- ***[replace](#type-page-action-replace):*** Adds or updates a page on a site.  If a page with a matching title exists, then it will be updated.  If a matching page is not found, then it will be created.
- ***[prepend](#type-page-action-prepend):*** Prepend content to the start of the page's content.
- ***[append](#type-page-action-append):*** Append content to the start of the page's content.
- ***[delete](#type-page-action-delete):*** Deletes a page for a site.
- ***[rename](#type-page-action-rename):*** Renames a page by changing it's title.
- ***[grep](#type-page-action-grep):*** Search through a field in a page using a regular expression.  If the title of the page is not specified, then the grep will be performed on all pages in the site.
- ***[add-meta](#type-page-action-add-meta):*** Adds a custom field / metadata for the page.  If the meta field already exists, then it will not be updated.
- ***[update-meta](#type-page-action-update-meta):*** Updates an existing custom field / metadata for the page.  If the meta field does not exist, then it will not be created.
- ***[replace-meta](#type-page-action-replace-meta):*** Adds or updates an existing custom field / metadata for the page.  If the meta field does not exist, then it will be created.  If the meta field exists, it will be updated.
- ***[delete-meta](#type-page-action-delete-meta):*** Deletes a custom field / metadata for the page.
- ***[copy-meta](#type-page-action-copy-meta):*** Creates a copy of the custom field / metadata with a new name.  If the field does not exists, a copy will not be made.  If the new field already exists, it will be overwritten.

###### Type: page, Action: add

- ***required fields:*** type, action, site, title
- ***all supported fields:*** type, action, site, title, content, date, author, slug, guid, parent, status, order, password, meta-{name}

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the page.
- ***content:*** The content of the page.
- ***date:*** The creation date of the page.
- ***author:*** The login name of the author for the page.
- ***slug:*** The name/slug of the page used to generate the permalink.
- ***parent:*** The title of the page that is the parent of the page.
- ***guid:*** The guid ("Globally Unique Identifier") url used for WordPress feeds.  Needs to be a unique url.
- ***status:*** The status of the page, such as "publish", "draft", "pending", etc.
- ***order:*** The number of the order of the page.
- ***password:*** The password for page for a secured page.
- ***meta-{name}:*** A custom field / meta data for the page.  For example, to add a meta field for "profile-site-url" as a custom field for a page: "meta-profile-site-id".

###### Type: page, Action: update

- ***required fields:*** type, action, site, title
- ***all supported fields:*** type, action, site, title, content, date, author, slug, parent, status, order, password, meta-{name}

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the page.
- ***content:*** The content of the page.
- ***date:*** The creation date of the page.
- ***author:*** The login name of the author for the page.
- ***slug:*** The name/slug of the page used to generate the permalink.
- ***parent:*** The title of the page that is the parent of the page.
- ***status:*** The status of the page, such as "publish", "draft", "pending", etc.
- ***order:*** The number of the order of the page.
- ***password:*** The password for page for a secured page.
- ***meta-{name}:*** A custom field / meta data for the page.  For example, to add a meta field for "profile-site-url" as a custom field for a page: "meta-profile-site-id".

###### Type: page, Action: replace

- ***required fields:*** type, action, site, title
- ***all supported fields:*** type, action, site, title, content, date, author, slug, guid, parent, status, order, password, meta-{name}

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the page.
- ***content:*** The content of the page.
- ***date:*** The creation date of the page.
- ***author:*** The login name of the author for the page.
- ***slug:*** The name/slug of the page used to generate the permalink.
- ***parent:*** The title of the page that is the parent of the page.
- ***guid:*** The guid ("Globally Unique Identifier") url used for WordPress feeds.  Needs to be a unique url.
- ***status:*** The status of the page, such as "publish", "draft", "pending", etc.
- ***order:*** The number of the order of the page.
- ***password:*** The password for page for a secured page.
- ***meta-{name}:*** A custom field / meta data for the page.  For example, to add a meta field for "profile-site-url" as a custom field for a page: "meta-profile-site-id".

###### Type: page, Action: prepend

- ***required fields:*** type, action, site, title
- ***all supported fields:*** type, action, site, title, content

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the page.
- ***content:*** Content to append to the page's content.

###### Type: page, Action: append

- ***required fields:*** type, action, site, title
- ***all supported fields:*** type, action, site, title, content

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the page.
- ***content:*** Content to append to the page's content.

###### Type: page, Action: delete

- ***required fields:*** type, action, site, title
- ***all supported fields:*** type, action, site, title

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the page.

###### Type: page, Action: rename

- ***required fields:*** type, action, site, title, new-title
- ***all supported fields:*** type, action, site, title, new-title

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the page.
- ***new-title:*** The new title for the page.

###### Type: page, Action: grep

- ***required fields:*** type, action, site, subject, regex, replace-text
- ***all supported fields:*** type, action, site, title, subject, regex, replace-text

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the page.  If the title of the page is not specified, then all pages on the site will be searched for a match to the regex.
- ***subject:*** The subject to search for a match for the regex.  Supported options are: excerpt, content.
- ***regex:*** The regular expression to used when searching for a match.
- ***replace-text:*** The text to replace the matching text with.

###### Type: page, Action: add-meta

- ***required fields:*** type, action, site, title, name, value
- ***all supported fields:*** type, action, site, title, name, value

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the page.
- ***name:*** The name of the custom field / metadata.
- ***value:*** The value of the metadata.

###### Type: page, Action: update-meta

- ***required fields:*** type, action, site, title, name, value
- ***all supported fields:*** type, action, site, title, name, value

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the page.
- ***name:*** The name of the custom field / metadata.
- ***value:*** The new value of the metadata.

###### Type: page, Action: replace-meta

- ***required fields:*** type, action, site, title, name, value
- ***all supported fields:*** type, action, site, title, name, value

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the page.
- ***name:*** The name of the custom field / metadata.
- ***value:*** The value of the metadata.

###### Type: page, Action: delete-meta

- ***required fields:*** type, action, site, title, name
- ***all supported fields:*** type, action, site, title, name

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the page.
- ***name:*** The name of the custom field / metadata.

###### Type: page, Action: copy-meta

- ***required fields:*** type, action, site, title, name, new-name
- ***all supported fields:*** type, action, site, title, name, new-name

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the page.
- ***name:*** The name of the custom field / metadata.
- ***new-name:*** The new name of the custom field.

#### Type: link

**Supported Actions:**

- ***[add](#type-link-action-add):*** Adds a new link to a site.
- ***[update](#type-link-action-update):*** Updates an existing link on a site.
- ***[replace](#type-link-action-replace):*** Adds or updates an existing link on a site.  If the link does not exist, it is added.  If the link does exist, it is updated.
- ***[delete](#type-link-action-delete):*** Deletes a link.
- ***[rename](#type-link-action-rename):*** Renames a link by changing it's name.
- ***[grep](#type-link-action-grep):*** Search through a field in a page using a regular expression.  If the title of the page is not specified, then the grep will be performed on all pages in the site.

###### Type: link, Action: add

- ***required fields:*** type, action, site, name, url
- ***all supported fields:*** type, action, site, name, url, description, target, categories

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***name:*** The name of the link.
- ***url:*** The url for the link.
- ***description:*** The description of the link.
- ***target:*** The target for the link, such as "_blank".
- ***categories:*** The category or categories for the link separated by a comma.

###### Type: link, Action: update

- ***required fields:*** type, action, site, name, url
- ***all supported fields:*** type, action, site, name, url, description, target, categories

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***name:*** The name of the link.
- ***url:*** The url for the link.
- ***description:*** The description of the link.
- ***target:*** The target for the link, such as "_blank" or "_top".
- ***categories:*** The category or categories for the link separated by a comma.

###### Type: link, Action: replace

- ***required fields:*** type, action, site, name, url
- ***all supported fields:*** type, action, site, name, url, description, target, categories

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***name:*** The name of the link.
- ***url:*** The url for the link.
- ***description:*** The description of the link.
- ***target:*** The target for the link, such as "_blank" or "_top".
- ***categories:*** The category or categories for the link separated by a comma.

###### Type: link, Action: delete

- ***required fields:*** type, action, site, name
- ***all supported fields:*** type, action, site, name

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***name:*** The name of the link.

###### Type: link, Action: rename

- ***required fields:*** type, action, site, name, new-name
- ***all supported fields:*** type, action, site, name, new-name

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***name:*** The name of the link.
- ***new-name:*** The new name for the link.

###### Type: link, Action: grep

- ***required fields:*** type, action, site, subject, regex, replace-text
- ***all supported fields:*** type, action, site, name, subject, regex, replace-text

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***name:*** The name of the link.  If not specified, then all links on the site are searched.
- ***subject:*** The subject to search for a match for the regex.  Supported options are: url, description
- ***regex:*** The regular expression to used when searching for a match.
- ***replace-text:*** The text to replace the matching text with.

#### Type: taxonomy

**Supported Actions:**

- ***[add](#type-taxonomy-action-add):*** Add new taxonomy terms to a site.
- ***[delete](#type-taxonomy-action-delete):*** Deletes taxonomy terms from a site.
- ***[rename](#type-taxonomy-action-rename):*** Renames an existing taxonomy term to a new name.

###### Type: taxonomy, Action: add

- ***required fields:*** type, action, site, name, terms
- ***all supported fields:*** type, action, site, name, terms

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***name:*** The name of the taxonomy.
- ***terms:*** The name of the terms to add.

###### Type: taxonomy, Action: delete

- ***required fields:*** type, action, site, name, terms
- ***all supported fields:*** type, action, site, name, terms

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***name:*** The name of the taxonomy.
- ***terms:*** The name of the terms to delete.

###### Type: taxonomy, Action: rename

- ***required fields:*** type, action, site, name, terms, new-terms
- ***all supported fields:*** type, action, site, name, terms, new-terms

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***name:*** The name of the taxonomy.
- ***terms:*** The name of terms that need to be renamed.
- ***new-terms:*** The new names of the terms from the terms.  If multiple terms are specified in the terms field, then the same amount of terms should be specified in this field.

#### Type: site

**Supported Actions:**

- ***[add](#type-site-action-add):*** Add a new site.  If a new site exists with that same, then the site will not be created.
- ***[update](#type-site-action-update):*** Updates an existing site.  If the site does not exist, then it will not be created.
- ***[delete](#type-site-action-delete):*** Deletes an existing site by marking as deleted.
- ***[archive](#type-site-action-archive):*** Archives an existing site by marking as archived.
- ***[grep](#type-site-action-grep):*** Search through a site using a regular expression.

###### Type: site, Action: add

- ***required fields:*** type, action, site, title, user
- ***all supported fields:*** type, action, site, title, description, domain, user, password, email, option-{name}

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the site.
- ***description:*** The description of the site.
- ***domain:*** The domain of the site if different than the default domain of the WordPress install.
- ***user:*** The admin user of the site.  If the user does not exist, if will be created.
- ***password:*** The password of the admin user.  Only used if the user needs to be created.
- ***email:*** The email of the admin user.  Only used if the user needs to be created.
- ***option-{name}:*** An option for the site.  For example, to add an option for "connection-hub-version" as an option for a site: "option-connection-hub-version".

###### Type: site, Action: update

- ***required fields:*** type, action, site, title, user
- ***all supported fields:*** type, action, site, title, description, user, password, email, option-{name}

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***title:*** The title of the site.
- ***description:*** The description of the site.
- ***user:*** The admin user of the site.  If the user does not exist, if will be created.
- ***password:*** The password of the admin user.  Only used if the user needs to be created.
- ***email:*** The email of the admin user.  Only used if the user needs to be created.
- ***option-{name}:*** An option for the site.  For example, to add an option for "connection-hub-version" as an option for a site: "option-connection-hub-version".

###### Type: site, Action: delete

- ***required fields:*** type, action, site
- ***all supported fields:*** type, action, site

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).

###### Type: site, Action: archive

- ***required fields:*** type, action, site
- ***all supported fields:*** type, action, site

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).

###### Type: site, Action: grep

- ***required fields:*** type, action, site, subject, regex, replace-text
- ***all supported fields:*** type, action, site, subject, regex, replace-text

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***subject:*** The subject to search for a match for the regex.  Supported options are: title, description
- ***regex:*** The regular expression to used when searching for a match.
- ***replace-text:*** The text to replace the matching text with.

#### Type: user

**Supported Actions:**

- ***[add](#type-user-action-add):*** Add a user to a site.  If user exists, it will not be updated.  If the site is not specified, then the user will just be added to the WordPress install, but not a WordPress site/blog.
- ***[update](#type-user-action-update):*** Updates a user.  If the user does not exist, it will not be created.  If the password or email is specified, than the user's password and email will be updated.  If a site is specified and a role, then the user's role within the site will be updated.
- ***[replace](#type-user-action-replace):*** Adds or updates an existing user.  If the user does not exist, it will be created.  If the user does exist, it will be updated.
- ***[delete](#type-user-action-delete):*** Removes a user from a site.  The user will not be removed from the WordPress install.
- ***[add-meta](#type-user-action-add-meta):*** Adds a user meta field to a user.  If the meta field already exists, it will not be updated.
- ***[update-meta](#type-user-action-update-meta):*** Updates an existing user meta field for a user.  If the meta field does not exist, it will not be created.
- ***[replace-meta](#type-user-action-replace-meta):*** Adds or updates an existing user meta field for a user.  If the meta field does not exist, it will be added.  If the meta field exists, it will be updated.
- ***[delete-meta](#type-user-action-delete-meta):*** Deletes a user meta field for a user.
- ***[copy-meta](#type-user-action-copy-meta):*** Creates a copy of the user meta with a new name.  If the user meta field does not exists, a copy will not be made.  If the new field already exists, it will be overwritten.

###### Type: user, Action: add

- ***required fields:*** type, action, user
- ***all supported fields:*** type, action, site, user, password, email, role, meta-{name}

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***user:*** The username of the user.
- ***password:*** The password for the user.
- ***email:*** The email for the user.
- ***role:*** The role of the user.
If the site is specified the role is the user's role on the site, such as "administrator", "contributor", "subscriber", "editor", or "author".
If the site is not specified, then the role is user's role on the WordPress install.  For instance a user can be added a Super Admin by specifying "superadmin".
- ***meta-{name}:*** A custom field / meta data for the user.  For example, to add a meta field for "profile-site-url" as a custom field for a page: "meta-profile-site-url".

###### Type: user, Action: update

- ***required fields:*** type, action, user
- ***all supported fields:*** type, action, site, user, password, email, role, meta-{name}

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***user:*** The username of the user.
- ***password:*** The new password for the user.
- ***email:*** The new email for the user.
- ***role:*** The role of the user.
If the site is specified the role is the user's role on the site, such as "administrator", "contributor", "subscriber", "editor", or "author".
If the site is not specified, then the role is user's role on the WordPress install.  For instance a user can be added a Super Admin by specifying "superadmin".
- ***meta-{name}:*** A custom field / meta data for the user.  For example, to add a meta field for "profile-site-url" as a custom field for a page: "meta-profile-site-url".

###### Type: user, Action: replace

- ***required fields:*** type, action, user
- ***all supported fields:*** type, action, site, user, password, email, role, meta-{name}

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***user:*** The username of the user.
- ***password:*** The password for the user.
- ***email:*** The email for the user.
- ***role:*** The role of the user.
If the site is specified the role is the user's role on the site, such as "administrator", "contributor", "subscriber", "editor", or "author".
If the site is not specified, then the role is user's role on the WordPress install.  For instance a user can be added a Super Admin by specifying "superadmin".
- ***meta-{name}:*** A custom field / meta data for the user.  For example, to add a meta field for "profile-site-url" as a custom field for a page: "meta-profile-site-url".

###### Type: user, Action: delete

- ***required fields:*** type, action, site, user
- ***all supported fields:*** type, action, site, user

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***user:*** The username of the user.

###### Type: user, Action: add-meta

- ***required fields:*** type, action, user, name, value
- ***all supported fields:*** type, action, user, name, value

*Field Descriptions*

- ***user:*** The username of the user.
- ***name:*** The name of the user meta data.
- ***value:*** The value of the user meta data.

###### Type: user, Action: update-meta

- ***required fields:*** type, action, user, name, value
- ***all supported fields:*** type, action, user, name, value

*Field Descriptions*

- ***user:*** The username of the user.
- ***name:*** The name of the user meta data.
- ***value:*** The value of the user meta data.

###### Type: user, Action: replace-meta

- ***required fields:*** type, action, user, name, value
- ***all supported fields:*** type, action, user, name, value

*Field Descriptions*

- ***user:*** The username of the user.
- ***name:*** The name of the user meta data.
- ***value:*** The value of the user meta data.

###### Type: user, Action: delete-meta

- ***required fields:*** type, action, user, name
- ***all supported fields:*** type, action, user, name

*Field Descriptions*

- ***user:*** The username of the user.
- ***name:*** The name of the user meta data.

###### Type: user, Action: copy-meta

- ***required fields:*** type, action, user, name, new-name
- ***all supported fields:*** type, action, user, name, new-name

*Field Descriptions*

- ***user:*** The username of the user.
- ***name:*** The name of the user meta data.
- ***new-name:*** The new name of the user meta data.

#### Type: option

**Supported Actions:**

- ***[add](#type-option-action-add):*** Add a site option.  If the option already exists, it is not updated.
- ***[update](#type-option-action-update):*** Updates an existing site option.  If the option does not exist, it will not be a created.
- ***[replace](#type-option-action-replace):*** Adds or updates an existing site option.  If the option does not exists, it will be added.  If the option exists, it will updated.
- ***[delete](#type-option-action-delete):*** Deletes an existing site option.
- ***[copy](#type-option-action-copy):*** Creates a copy of an existing site option with a new name.  If the option does not exists, a copy will not be made.  If the new name exists, it will be overwritten.
- ***[grep](#type-option-action-grep):*** Search through value of a site option.  If a site option name is not specified, then all site option values will be searched.

###### Type: option, Action: add

- ***required fields:*** type, action, site, name, value
- ***all supported fields:*** type, action, site, name, value

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***name:*** The name of the site option.
- ***value:*** The value of the site option.

###### Type: option, Action: update

- ***required fields:*** type, action, site, name, value
- ***all supported fields:*** type, action, site, name, value

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***name:*** The name of the site option.
- ***value:*** The value of the site option.

###### Type: option, Action: replace

- ***required fields:*** type, action, site, name, value
- ***all supported fields:*** type, action, site, name, value

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***name:*** The name of the site option.
- ***value:*** The value of the site option.

###### Type: option, Action: delete

- ***required fields:*** type, action, site, name
- ***all supported fields:*** type, action, site, name

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***name:*** The name of the site option.

###### Type: option, Action: copy

- ***required fields:*** type, action, site, name, new-name
- ***all supported fields:*** type, action, site, name, new-name

*Field Descriptions*

- ***site:*** The site's name / slug (NOT required for site level Batch Upload).
- ***name:*** The name of the site option.
- ***new-name:*** The new name of the site option.

## Type: option, Action: grep

- ***required fields:*** type, action, site, regex, replace-text
- ***all supported fields:*** type, action, site, name, regex, replace-text

*Field Descriptions*

- ***site:*** The site's name or slug.
- ***name:*** The name of the site option.  If the name is not specified, then all option values are searched.
- ***regex:*** The regular expression to used when searching for a match.
- ***replace-text:*** The text to replace the matching text with.

### List and Process Batch Items

The batch items can be viewed and processed on the List page.  The batch items table lists all of the data imported through the CSV file and an additional **Timestamp** column.  The timestamp controls the order the items will be processed.

Bulk actions can be performed on a selection of items or on all items.

- ***Remove Items:*** Remove the items from the batch list.
- ***Process Items:*** Process all the selected items.

The **Process All Items** button will perform *Process Item* on all batch items.