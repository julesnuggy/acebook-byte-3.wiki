This page describes how to quickly set up user registration and log in / out functionality for your app using the Devise Ruby gem.

Devise Github Page: https://github.com/plataformatec/devise

## Devise Setup / Install
First, follow the Github page's instructions in the https://github.com/plataformatec/devise#getting-started section, up to the part where you run `rails db:migrate`.

This sets **everything** up for you - creates the database, the views, the model, etc.

To access the page, boot your local server (`rails server`), and visit http://localhost:3000/users/sign_up. This will show you the sign up page. If you submit a registration, it will update the **Users** table your **pgapp_development** database.

## Add Functions to Views
To add these functionalities into your app, follow the instructions here: https://github.com/plataformatec/devise/wiki/How-To:-Add-sign_in,-sign_out,-and-sign_up-links-to-your-layout-template.

This uses "partial files", which have filenames beginning with an underscore, which are pure embedded Ruby code. These then get called in your main views files using the `<%= render ... %>` command