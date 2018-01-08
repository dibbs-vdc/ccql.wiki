## Model Modifications

I augmented the model based off the Devise wiki in order to require admin approval before users could log in.
* The work was based on this Devise wiki page: https://github.com/plataformatec/devise/wiki/How-To:-Require-admin-to-activate-account-before-sign_in
* Modified Model: https://github.com/dibbs-vdc/ccql/blob/feature/59/hyrax-2-migration/app/models/user.rb#L46-L58
* DB schema migration: https://github.com/dibbs-vdc/ccql/blob/feature/59/hyrax-2-migration/db/migrate/20170721132123_add_approved_to_user.rb

I also added many fields to the user table to store registration information.
* DB schema migration: https://github.com/dibbs-vdc/ccql/blob/feature/59/hyrax-2-migration/db/migrate/20170720133331_add_registration_fields_to_user.rb

## Controller Modifications

I created and modified controllers and routing to support different admin and non-admin capabilities.

### For Allowing Non-admin Users to Register
* I modified the routes to only allow new, create, cancel: https://github.com/dibbs-vdc/ccql/blob/feature/59/hyrax-2-migration/config/routes.rb#L20-L24
* I created a new controller to allow users to register (inheriting from the Devise version): https://github.com/dibbs-vdc/ccql/blob/feature/59/hyrax-2-migration/app/controllers/vdc/registrations_controller.rb
* Other routes were intentionally turned off for non-admin users.

### Omniauth Callback

I used a slightly modified version of Chuck's work to create an Omniauth Callback Controller. This will be called after obtaining the `HTTP_EPPN` information in the request environment if Shibboleth authentication has been successful.
* Routes Modification: https://github.com/dibbs-vdc/ccql/blob/feature/59/hyrax-2-migration/config/routes.rb#L14
* Controller: https://github.com/dibbs-vdc/ccql/blob/feature/59/hyrax-2-migration/app/controllers/vdc/omniauth_callbacks_controller.rb Once authenticated, a new user will be directed to register, and an already existing user will be directed to a typical sign in.

### Non-admin User Controller Functionality

I turned off some non-admin user functionality compared to the vanilla Hyrax for this application. Non-admin users can still view users, but they are not allowed to edit/update. Also, I added some basic content negotiation for users, but the .ttl and .jsonld versions are generated after finding the user directly from Hyrax, which is not as ideal as accessing via Solr.
* https://github.com/dibbs-vdc/ccql/blob/feature/59/hyrax-2-migration/app/controllers/hyrax/users_controller.rb

### Admin User Controller Functionality

I added some admin-level functionality for modifying user information. Admin users can update/edit, but cannot create a new user. 

* https://github.com/dibbs-vdc/ccql/blob/feature/59/hyrax-2-migration/app/controllers/hyrax/admin/users_controller.rb

### Pending Registrations Controller

I added a separate controller specifically for allowing approving pending registrations.

* Controller: https://github.com/dibbs-vdc/ccql/blob/feature/59/hyrax-2-migration/app/controllers/hyrax/admin/vdc/pending_registrations_controller.rb

### People Controller

Finally, this controller was created more for educational purposes, and it shouldn't be in use outside of development.  This one is for controlling the Person data within Fedora.  The Person data is mapped to 
* https://github.com/dibbs-vdc/ccql/blob/feature/59/hyrax-2-migration/app/controllers/hyrax/admin/vdc/people_controller.rb

## Views

[TODO: Flesh out more]

* https://github.com/dibbs-vdc/ccql/blob/v0.2/app/views/devise/registrations/new.html.erb
  * https://github.com/dibbs-vdc/ccql/blob/v0.2/app/views/application/_registration_form.html.erb