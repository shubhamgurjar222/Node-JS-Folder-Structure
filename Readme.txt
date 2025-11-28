1.  Initialise node directory first using "npm init" command.

2.  For rename existing branch name in git using terminal command is "git branch -M "New Branch name".

3.  Git track files not folder so if you created a folder in your project and if you want to track your that 
    empty folder too then you need create an file called ".gitkeep" which just follow standard practice by 
    git. It's make an empty file in that new folder soo git just start tracking your folder using that .gitkeep
    file.

4.  There are .gitignore generators which like templates which already known that which should be ignore
    we can use that to save our time for copy and paste that pre-buil that git ignore file.

5.  Now we are going to make .env file which basically system envirnoment file that have all info about secrets
    and keys.

6.  When we create an .env file we also create an .evn.sample for getting things up that during deploying this
    we gonna need this all envirnoments for running our project on production server. This sample file will be
    exclude form .gitignore file.

7.  In Source folder we are going to create our all backend files. it gonna more organized in that folder.

8.  Now we gonna create a important files which we gonna need for node.js project. files will be index.js constants.js
    app.js.

9.  In this project we gonna make some changes for package.json which will be import module we have just added
    an extra key called "type": "module" this code will use import library code for importing other library.

10. We are also going to install dev dependancy nodemon to save our time from start stop node.js server again and again.

11. now we gonna add this a small script code in package.json in "script" scope called "dev": "nodemon src/index.js".
    which whill reload your files after any changes detected.

12. Now we gonna create some imp. folder called db, middlewares, controllers, models, routes, utils.

13. We also going to install prettier for code structure.


 