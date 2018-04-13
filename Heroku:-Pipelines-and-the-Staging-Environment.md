# Pipeline

A pipeline is a grouping system in Heroku which enables you to categorise and manage your app-stack. There are two key categories that we need to be aware of: Staging and Production. You should generally have at least one app in Staging and one in Production. You may sometimes have two apps in a category for a given pipeline (e.g. in Production you may have a User app and an Admin app, which are identical except for the Admin app's level of control).

To create a Pipeline, go to your Dashboard and select "Create new Pipeline". Give it a name (e.g. **acebook-pipeline**). You will then need to add apps to the necessary categories. In our case, **splendaberg-acebook** already existed and is our Production app, so I could select it from the dropdown list to add to the Production environment.

# Create A Staging App

An app in Production should have an identical version in Staging. This is the version which we should push to in the first instance once we have made a merge to the master branch in Git. The Staging app acts as a preliminary test in a live but isolated environment, to verify that our hosted version works fine.

As an example of why this may is important, when we create a new table in the database during development, once we push to Heroku, the new table is not automatically created. If we do not run the `heroku run rake db:migrate` command immediately after we push to Heroku, the app will break in the real hosted environment. This is bad. So the Staging environment allows us to discover this as we should test the app once it is deployed, before promoting it to Production.

As we already had a Production app, we needed to create a new app in Heroku and push our Git repo up to that app's remote Heroku repo. The steps to do this were:
1) In the pipeline, under Staging, click the "Create new app" button and give it a name ending in "-staging" (e.g. **splendaberg-acebook-staging**)
2) In your Terminal, change to your project directory and ensure you have pulled the most up to date master
3) Clone the empty Staging app to your local repo by running `heroku git:clone -a <app-name>`
4) Set up the remote to this app: `heroku git:remote -a <app-name>`
5) Check that the app has been added to your git remote list: `git config --list | grep heroku`
6) Push your app code to the Staging app: `git push heroku master`
7) Migrate the app databases to the Heroku database: `heroku run rake db:migrate -a <app-name>`

Your Staging app will now be set up to be identical to your current Git master branch code. Now, whenever your push your code to Heroku, it will first go to the Staging environment.

Back in your Heroku dashboard, in the Pipeline, you will see a button which will either say:
* "No changes to promote" if your Staging and Production apps are the same; or 
* "Promote to Production" if your Staging app is newer than your Production app

For the latter, pushing the button will copy the code from Staging to Production, which should only be done once you've tested it works. 

# Continuous Deployment

There is a setting in the Staging app which will allow you to set up continuous deployment. 

Click on the up-down-arrow button in the top-right hand corner of the app, then click "Configure automatic deploys". By enabling this option, every push to the branch you specify will deploy a new version of the app from Git to Heroku. The master branch is selected by default.

It would be wise to also select the "Wait for CI to pass before deploy" option, which means this auto-deploy will only happen if the Continuous Integration tool (such as Travis) passes first.

Click "Enable Automatic Deploys" when ready. This can be deactivated as well via the same setting area.