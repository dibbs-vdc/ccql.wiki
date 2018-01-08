Model

* I augmented the model based off the Devise wiki in order to require admin approval before users could log in.
  * The work was based on this Devise wiki page: https://github.com/plataformatec/devise/wiki/How-To:-Require-admin-to-activate-account-before-sign_in
  * Modified Model: https://github.com/dibbs-vdc/ccql/blob/feature/59/hyrax-2-migration/app/models/user.rb#L46-L58
  * DB schema migration: https://github.com/dibbs-vdc/ccql/blob/feature/59/hyrax-2-migration/db/migrate/20170721132123_add_approved_to_user.rb

Controllers

* https://github.com/dibbs-vdc/ccql/blob/v0.2/app/controllers/vdc/registrations_controller.rb
* https://github.com/dibbs-vdc/ccql/blob/v0.2/app/controllers/vdc/omniauth_callbacks_controller.rb
* https://github.com/dibbs-vdc/ccql/blob/v0.2/app/controllers/hyrax/users_controller.rb
* https://github.com/dibbs-vdc/ccql/blob/v0.2/app/controllers/hyrax/admin/users_controller.rb
* https://github.com/dibbs-vdc/ccql/blob/v0.2/app/controllers/hyrax/admin/vdc/pending_registrations_controller.rb
* https://github.com/dibbs-vdc/ccql/blob/v0.2/app/controllers/hyrax/admin/vdc/people_controller.rb

Views

* https://github.com/dibbs-vdc/ccql/blob/v0.2/app/views/devise/registrations/new.html.erb
  * https://github.com/dibbs-vdc/ccql/blob/v0.2/app/views/application/_registration_form.html.erb
