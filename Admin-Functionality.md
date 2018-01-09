Admin Users have two additional 'TASKS' on the dashboard sidebar.

1. Manage Registered Users
2. Approve Pending Users

## Approve Pending Users

Administrators can update user information and approve users that have registered. Once an administrator approves, the user's information is used to automatically create a Person entry within Fedora.
 
## Manage Registered Users

Administrators can update user information and sync the updated registration with the Person information in Fedora.

To update the user's information, click on 'Update Registration', edit fields as necessary, and click 'Update.

To synchronize the user's information in Fedora, click on 'Sync Person'

Registration information is stored within the application's DB (currently sqlite3).  Person information is stored within Fedora.  By updating registration, the current functionality of the application is to only update the application's DB record for the user.  In order to synchronize the DB information with Fedora, the administrator needs to click on 'Sync Person', which will use the user information to update the Person information in Fedora.

In the future, this should be more seamless, and the "Sync Person" functionality should automatically be performed after updating registration.  However, it is not currently this way.  It was easier to test functionality as separate options while developing the prototype, and that's why it is this way.

Also, in the future, it would be good to implement functionality that will delete a user.  This will need to be worked out more, as it's not clear what should happen to Person information once a person has been removed from the VDC.