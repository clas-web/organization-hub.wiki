The Users page allows a network administrator manage the user's for their organization along with their associated profile site and Connections post(s), if needed.  The users are uploaded via a CSV file on the [Upload](#upload-users) tab, then users can be viewed or processed in the [List](#list-and-process-users) tab.

#### Upload Users

The list of users are managed by the upload of a CSV file.  The uploaded CSV file is considered the master copy of all the users that should exist within Organization Hub.  If a user is missing in Organization Hub, that user is added and marked as *new*, but no other actions are preformed.  If a user exists in Organization Hub, but is missing from the CSV file, the user is label as *inactive*, but no other actions are performed.  Examples of users CSV files can be found in the [examples/users](https://github.com/clas-web/organization-hub/tree/master/examples/users) folder.

**CSV File Fields**

- ***required fields:*** username, first\_name, last\_name, email, type, description, category
- ***all supported fields:*** username, first\_name, last\_name, email, type, description, category, site\_domain, site\_path, connections\_sites

- ***username:*** WordPress username.
- ***first_name:*** The first name.
- ***last_name:*** The last name.
- ***email:*** The email.
- ***type:*** The type of employee: manager, faculty, staff, student, etc.  Multiple types can be defined by using a comma-separated list.
- ***description:*** The position title.
- ***category:*** The department, unit or program.  Multiple categories can be defined by using a comma-separated list.
- ***site_domain:*** The domain of the profile site.
- ***site_path:*** The path to the profile site.  Leave blank if no profile site should be created.
- ***connections_sites:*** A list of Connections sites name to create Connections post in.  Multiple sites can be defined by using a comma-separated list.  Leave blank if no Connections posts should be created.

#### List and Process Users

The users can be viewed and processed on the List page.  The user table lists all of the data imported through the CSV file and an additional **Status** column.

- ***new:*** New users have been added, but have no WordPress username.
- ***active:*** Active users are current users that have given a WordPress username.
- ***inactive:*** Inactive users are not longer active within the organization so their profile site should be archived and their connections posts drafted when processed.

The current list of viewed users can be filtered using a variety of filters:  Status, Type, Category, Domain, Connection Sites, Profile Sites, and Errors.  Bulk actions can be performed on a selection of users or on all users.

- ***Create User Accounts:*** If a user's username doesn't exist, then the WordPress user is created.
- ***Create Profile Sites:*** Creates a profile site for the user if the WordPress user and site_path is set.
- ***Create Connections Posts:*** Creates a Connections post at each site in connections_sites if WordPress user is set. 
- ***Archive Sites:*** Archive the profile site.
- ***Draft Connections Posts:*** Draft all Connections posts.
- ***Process User:*** Process the user based on the status.
	- ***new:*** Create WordPress user, profile site, and Connections posts.
	- ***active:*** Same as new, but WordPress user should already be created and set.
	- ***inactive:*** Archive the profile site and draft all the Connections posts.

The **Process All Users** button will perform *Process User* on all users in Organization Hub.

When a WordPress user is created, the type of user that is created is controlled by a setting in the the **Settings** admin page.  Currently, the options are local or wpmu-ldap, if the plugin is installed.  More options can be added using the following filters:

- ***orghub\_create\_users\_types:***
	- ***File:*** admin-pages/pages/settings.php
	- ***Function:*** display
	- ***Input:***
		- ***$user_types:*** An array of valid options to create a user in addition to local.
	- ***Output:*** An array of valid options to create a user in addition to local.

- ***orghub\_create\_user-{create\_user\_type}:***
	- ***File:*** classes/model/model.php
	- ***Function:*** create_user
	- ***Input:*** 
		- ***$user:*** WP_User object, if the user exists.
		- ***$username:*** The username.
		- ***$password:*** The password, but may be blank if one was not specified.
		- ***$email:*** The user's email.
	- ***Output:*** The WP_User object for the created user. 