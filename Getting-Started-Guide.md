# Introduction
This guide will, hopefully, allow you to easily download every piece of software you need and configure everything you need in order to be successful and get started on the class project.

## Step 1 - XAMPP
XAMPP is the run-time environment we’ll use for the class project.

Download here: https://www.apachefriends.org/index.html

Choose the appropriate OS and install.

After installation activate both Apache and MySQL to make sure they work.

Note: Skype uses the same ports as Apache. You need to quit Skype, activate Apache, and then bring Skype back up if you want them both running at the same time.

## Step 2 - Set Up httpd.conf File
In XAMPP, beside Apache, click on the 'Config' button and open 'httpd.conf'.

Search for DocumentRoot which should look like:

    DocumentRoot "C:/xampp/htdocs"
    <Directory "C:/xampp/htdocs">

Replace it with:

    DocumentRoot "C:\devel\web\"
    <Directory "C:\devel\web\">

Then search for `<IfModule alias_module>` and replace the whole thing with the following:

    <IfModule alias_module>
        #
        # Redirect: Allows you to tell clients about documents that used to 
        # exist in your server's namespace, but do not anymore. The client 
        # will make a new request for the document at its new location.
        # Example:
        # Redirect permanent /foo http://www.example.com/bar
        #
        # Alias: Maps web paths into filesystem paths and is used to
        # access content that does not live under the DocumentRoot.
        # Example:
        # Alias /webpath /full/filesystem/path
        #
        # If you include a trailing / on /webpath then the server will
        # require it to be present in the URL.  You will also likely
        # need to provide a <Directory> section to allow access to
        # the filesystem path.
        #
        # ScriptAlias: This controls which directories contain server scripts. 
        # ScriptAliases are essentially the same as Aliases, except that
        # documents in the target directory are treated as applications and
        # run by the server when requested rather than as documents sent to the
        # client.  The same rules about trailing "/" apply to ScriptAlias
        # directives as to Alias.
        #
        ScriptAlias /cgi-bin/ "C:/xampp/cgi-bin/"
	    Alias /nhvbsr "C:\devel\web\nhlakes_unhm\trunk\php"
            <Directory "C:\devel\web\nhlakes_unhm\trunk\php">
            Options Indexes FollowSymLinks Includes ExecCGI
            AllowOverride All
            Order allow,deny
            Allow from all
            Require all granted
        </Directory>
    </IfModule>

### Testing the Alias
Without source files downloaded, we won't know if the alias works unless we create a file.  If you haven't already, create a folder at C:\devel\web.  From there, create the folders to complete this path:

C:\devel\web\nhlakes_unhm\trunk\php

In the directory, create a text file called index.html.  The contents of the file can be:

***

``Hello There!``

***


Now open a browser and point it to localhost/nhvbsr.  You know you set everything up successfully when you see "Hello There!" in your browser.

## Step 3 - Tortoise SVN
Now that XAMPP is configured properly, you need to download the actual source files.

Download and install Tortoise SVN - http://tortoisesvn.net/downloads.html

If you haven't yet, create this folder: "C:/devel/web". Right click this folder and use the Tortoise SVN's Checkout ability. It will ask for a URL, use the following:

https://github.com/ChromeTemplar/nhlakes_unhm

For the check out directory, use "C:\devel\web\nhlakes_unhm".

You may need to create an account. Work with Professor Nelson if you have issues viewing and downloading the files.


## Step 4 - Installing the Database
The database is already a part of the files you downloaded, it simply needs to be installed into the XAMPP MySQL server.

Make sure Apache and and MySQL are activated and running on XAMPP before continuing.

In XAMPP, click on the 'Shell' button to open up a command prompt ready for MySQL commands.

Type the following, ignoring anything with a # in front of it:

    mysql -u root

The above command activates mysql and gives you the appropriate permissions to do what you're about to do.

Next, you need to bring in the database, create the tables and populate them. Use this mySql command:

    source C:\devel\web\nhlakes_unhm\trunk\php\DB\FINALinCLASS.sql

Type "show tables" to see the tables added.  

    +------------------+
    | Tables_in_nhvbsr |
    +------------------+
    | boatramp         |
    | invasivesurvey   |
    | lakehostgroup    |
    | lakehostmember   |
    | role             |
    | sessiondetail    |
    | summary          |
    | town             |
    | user             |
    | waterbody        |
    +------------------+
    10 rows in set (0.00 sec)

## Step 5 - Quick Test
We now have completed enough steps to actually test it. In your web browser, type in 'localhost\nhvbsr' with Apache and MySQL running.

If you've done everything correctly, that should take you into a login screen.  Login using jSmith and password.

## Step 6 - Eclipse
In order to view the code, we will use Eclipse for PHP. You can download that here:

http://www.eclipse.org/downloads/packages/eclipse-php-developers/lunasr1
Again, make sure you install the correct version for your OS.

Once Eclipse is installed, you need to designate a workspace. Use the following:

    c:/devel/web/php/unhm_nhvbsr/php

1. To create the project files, go to File=>New.  In the pop-up menu, select PHP project.
1. Use nhvbsr as the project name
1. Under contents, select the "Create project at existing location (from existing source)"
1. Browse to where the source files are: C:\devel\web\nhlakes_unhm
1. Click the "Finish" button

To run the application inside Eclipse, navigate to index.php in the C:\devel\web\nhlakes_unhm\trunk\php folder.  Right click on it.  From the pop-up menu select "Run As..", and select "PHP Web Application".

## Step 7 - Debugging Local PHP Files

Files can be debugged using PDT 's internal debugger.

This procedure demonstrates how to debug a file using the internal debugger or your server's debugger:

1.Inside a PHP project, create a PHP file, called "debug", and copy-paste the example code into it (use link)

http://www.eclipse.org/pdt/help/html/debugger_code_.htm


2.Set a breakpoint at line 103 by double-clicking the marker bar to the left of the editor window.
 A blue ball will appear.


3.Save the file.


4.Click the arrow next to the debug button debug_icon.png on the toolbar and select Debug Configurations... -or- select Run | Debug Configurations from the main menu -or- right-click the file in PHP Explorer view and select Debug Configurations....
 A Debug dialog will appear.


5.Double-click the PHP Script option to create a new debug configuration.



6.Enter a name for the new configuration.


7.To debug the file using your PHP Executable debugger, select the PHP Executable option in the Debugger Location category. 


8.Under PHP File, click Browse and select the "debug" file.


9.Ensure that the 'Break at First Line' Breakpoint checkbox is selected.


9.Click Apply and then Debug.


10.Click Yes if asked whether to open the PHP Debug Perspective.


11.A number of views will open with information about your script.


12.The Debug View is where the debug stack trace is displayed and the debugging process can be monitored and controlled.The debugging process will currently have stopped where your first <?php label appears.

13.Click the Resume icon resume_icon.png to continue to the breakpoint.


14.Click Step Into step_into_icon.png. The Debugger goes into the function defined in line 103 and advances to line 77.


15.The Variable view will now display various information about the relevant variables and parameters through which the function was reached.


16.In the editor window, place and hold the cursor over $worker_name, $worker_address, and $worker_phone. A tooltip appears displaying the variable values.


17.Click Step Return. debug_step_return_icon.png The cursor returns to line 103.
 The Debug Output view will display the HTML output created up until the breakpoint, while the Browser Output view will show the current output to a browser.


18.In the Debug view, click Resume resume_icon.png  until the debugging process is terminated.
 Notice that as the debugging process progresses, the Debug Output and Browser Output displays are updated.


19.The console view will display any errors or warnings about your script. In this case, it will display a Notice about an undefined variable on line 105.


20.Click on the PHP Perspective icon to return to normal editing mode.


21.To run the debugging process again, click the arrow next to the debug icon debug_icon.png on the toolbar and select your configuration -or- select Debug Configurations... and double-click your configuration from the "Debug" dialog.
 Clicking the debug icon will debug the last executed launch configuration.

 

 
 






