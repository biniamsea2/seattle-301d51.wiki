Set up:
In this step you’ll install the Heroku Command Line Interface (CLI). You use the CLI to manage and scale your applications, provision add-ons, view your application logs, and run your application locally.
npm is installed with Node, so check that it’s there. If you don’t have it, install a more recent version of Node:

Prepare the app:
In this step, you will prepare a sample application that’s ready to be deployed to Heroku.

Deploy the app:
In this step you will deploy the app to Heroku.
Create an app on Heroku, which prepares Heroku to receive your source code.
When you create an app, a git remote (called heroku) is also created and associated with your local git repository.
Heroku generates a random name (in this case sharp-rain-871) for your app, or you can pass a parameter to specify your own app name.

View logs:
Heroku treats logs as streams of time-ordered events aggregated from the output streams of all your app and Heroku components, providing a single channel for all of the events.
View information about your running app using one of the logging commands, heroku logs --tail:
Visit your application in the browser again, and you’ll see another log message generated.
Press Control+C to stop streaming the logs.

Get a more detailed version and list of steps at: https://devcenter.heroku.com/articles/getting-started-with-nodejs?singlepage=true#prepare-the-app