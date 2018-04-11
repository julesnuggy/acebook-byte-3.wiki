# Set Up Rails Project On Heroku
If you're the one going to set up an app on Heroku, the best thing is to just follow the formal documentation - it's clear and thorough:

https://devcenter.heroku.com/articles/getting-started-with-rails5


# Whilst Working on Existing Project 
Checkout full documentation here: https://devcenter.heroku.com/articles/git

## Connecting to Heroku App Set Up by Someone Else
Run the following commands in your Terminal.

1. Login in to your Heroku account locally: 

`heroku login`

2. Set up remote: 

`heroku git:remote -a splendaberg-acebook`

3. Push to Heroku (to deploy to production): 

`git push heroku master`

## Accessing Heroku Database
To view the database from your Terminal using the pg gem: 

`heroku pg:psql -a splendaberg-acebook`

## Updating Heroku Database
If you create or modify tables in the app during development, then you'll need to manually update the Heroku database too after you have pushed to Heroku:

`heroku run rake db:migrate`

If you don't do this, the app will likely not work!

You potentially also need to add `config.assets.initialize_on_precompile = false` to the **application.rb** file, but not 100% certain...