# Intro
* Travis is a tool to enable Continuous Integration (CI) for your app. That means making and deploying small but frequent changes to your code, instead of just pushing/deploying one big commit. 
* Travis automatically builds and tests code using its own test suite - we don't need to set up any tests, though we need to include some small set up code.
* Travis can also automate deployment to host platforms (like Heroku) if all your tests pass.
* Travis "clones" your code from the Github repo into a virtual environment to run its tests.

# Set Up
* Go to travis.org and sign up by linking your Github account to it. N.B. travis.org is for public projects - there is another site - travis.com - which is for private projects.
* Your dashboard will display all of your public Github repos that you can choose to synch with Travis if you want. Find the relevant project and toggle the switch to synch with Travis.
* Create a **.travis.yml** file in your project root directory and add the following code (relevant only for projects in Ruby which use PostgreSQL database):
```Ruby
language: ruby
rvm:
  - 2.5.0
before_script:
  - psql -c 'create database travis_ci_test;' -U postgres
script:
  - bundle exec rake db:create
  - bundle exec rake db:migrate
  - bundle exec rspec
```

# How to Use
* Push your latest code to Github master branch.
* From your Travis profile / dashboard, click on the settings icon next to the project and view the Travis report (which may take a few minutes to complete...).
* Every time you make a Pull Request or push your code, Travis will automatically re-run.
* You can also link Travis to something like Code Climate to view the results (covered in another Wiki).