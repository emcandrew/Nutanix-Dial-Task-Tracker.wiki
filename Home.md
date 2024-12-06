# Installation Guide

## Prerequisites
* Build out a Microsoft Windows Server.  This can be any version (2003 and up) capable of supporting the database engine you chose to run.
  * For the purpose of this document, I am using Windows Server 2019
* Download Microsoft SQL Server Express.
* Download Microsoft SQL Server Management Tool.
* Download the zip file for this project.

## Steps
1. Install Microsoft IIS
    1. Open Server Manager
    2. Select "Add roles and features"
    3. Under "Server Roles", select "Web Server (IIS)"
        1. Select "Add Features" button if the Add Roles and Features Wizard prompts to install [Tools] IIS Management Console.
    4. Click "Next"
    5. Leave the "Features" page as default, click "Next"
    6. Click "Next" at the "Web Server Role (IIS) configuration page.
    7. Under "Role Services", select
        1. Basic Authentication
        2. Application Development > ASP
            1. Select "Add Features" button if the Add Roles and Features Wizard prompts to install ISAPI Extensions.
    8. Click "Next"
    9. Click "Install" and let the feature installation complete.
2. Configure IIS
    1. Copy contents of the NutanixDialTaskTracker_vX.zip\wwwroot directory to C:\inetpub\wwwroot
    2. Copy DIALTASKS.xml and DIALTASKS_apppool.xml to C:\Temp
    3. Open elevated CMD prompt and navigate to C:\Temp
    4. Execute: `%windir%\system32\inetsrv\appcmd add apppool /in < DIALTASKS_apppool.xml`
    5. Execute: `%windir%\system32\inetsrv\appcmd delete site "Default Web Site"`
    6. Execute: `%windir%\system32\inetsrv\appcmd add site /in < DIALTASKS.xml`
    7. Execute: `%windir%\system32\inetsrv\appcmd start site "DIALTASKS"`
    8. At this point, if you open the website in your browser, you should land on an error "`Microsoft OLE DB Provider for ODBC Drivers error '80004005'`".  This is because we have yet to set up and configure our database connection.
3. Install and Configure Microsoft SQL Server Express.
    1. Download and install _en_sql_server_2019_express_x64_ (SQL Server Express)
        1. Use "New SQL Server stand-alone installation or add features to an existing installation".
        2. Accept the license terms and select "Next".
        3. Check "use Microsoft Update to check for updates (recommended)" and select "Next".
        4. Wait for the Install Rules wizard to finish checking the pre-install requirements.
        5. For "Feature Selection", leave all the default features enabled (checked).  Change install directories if desired.  Select "Next".
        6. For "Instance Configuration", leave default name and instance ID.  Or change if you need to.  Either way does not matter. Select "Next".
        7. For "Server Configuration, leave everything default. Select "Next".
        8. For "Database Engine Configuration", leave "Windows Authentication Mode" checked and select "Add Current User" (if required).  Select "Next".
        9. The installer will begin installing Microsoft SQL Server Express.
    2. Download and install _SSMS-Setup-ENU.exe_ (SQL Server Management Studio)






