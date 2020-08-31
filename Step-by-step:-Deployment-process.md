**I can and will not guarantee the integrity of sensible data or caused data loss. Always make a backup before testing a pre-releasep!**

## The main menu

In this view you can navigate to the deploy screen (if there is any configuration present) or navigate to the configuration list view. You also can change the Internet Information Services (IIS) system folder path in the settings.

![Main menu](https://imgur.com/a/YN5C7iq)

## Creating new configurations and editing existing ones

Navigate to "Manage Deploys". A screen showing all available configurations should appear. Click on "New" and a dialog consisting of serveral fields will open.

![The deploy configuration](https://imgur.com/a/ksbaSXq)

(1) The default folder where to deploy the app to
(2) The path where to save backups (files and database backups)
(3) Which database adapter to use
(4) The connection string for connecting with the application
(5) Check this if you use IIS for hosting a website/web application (you have to fill in (6) and (7) then)
(6) The IIS website name like shown in the website tab
(7) The IIS application pool name like shown in the application pool tab
(8) Determine whether the app needs to run specific commands after each deploy in general (can be configured in the respective deploy by itself)
(9) These paths won't be overwritten by the deployment process
(10) These paths won't be part of the file backups

Press (11) "Save" if you are finished.

## Deploying

Navigate back to the main menu and hit the "Manual Deploy" button. A new window will appear in front of you asking you which configuration to use for the deploy (1).

![Deployment](https://imgur.com/a/5E6Xp5B)

Choose the right configuration and determine whether there are any SQL changes (2). If the application has to process something (like updating the database) after restarting after the update, consider checking the "Has database changes"-checkbox (3). You can give the backup a custom name (e.g. the version of the previous version) and insert SQL commands to run after the update (5). Drop a .zip-file (6) and start the deployment process.

![Deployment completed](https://imgur.com/a/aRUOHz2)

The application will tell you if something went wrong and could possibly rollback the changes. Always check for yourself since this is still an experimental build and prone to bugs!

I can and will not guarantee the integrity of sensible data or caused data loss. Always make a backup before testing a pre-release!