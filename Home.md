# Installation Guide

## Assumptions
* This document assumes that you are at minimum, proficient with basic server, website and database administration.  The steps outlined below are all relatively basic.  So while detailed, I will not go into extreme detail.  Things like "restore database" assumes that you know how, or can google how to restore a Microsoft SQL database.

## Prerequisites
* Build out a Microsoft Windows Server.  This can be any version (2003 and up) capable of supporting the database engine you chose to run.
  * For the purpose of this document, I am using Microsoft Windows Server 2019
* Download Microsoft SQL Server Express.
  * For the purpose of this document, I am using Microsoft SQL Server Express 2019
* Download Microsoft SQL Server Management Tool.
* Download the "Dial Conversion Task Tracker v1.0.xx Install.zip" file for this project.

## Steps
**1. Create Temp Directory**
   1. Create `C:\Temp`
   2. Extract NutanixDialTaskTracker_v1.0.33.zip to C:\Temp\NutanixDialTaskTracker_v1.0.33
      1. The zip password is `nutanix/4u`

**2. Install Microsoft IIS**
   1. Open Server Manager
   1. Select `Add roles and features`
   1. Under `Server Roles`, select `Web Server (IIS)`
      1.  Select `Add Features` button if the Add Roles and Features Wizard prompts to install [Tools] IIS Management Console.
   1. Click `Next`
   1. Leave the "Features" page as default, click `Next`
   1. Click `Next` at the "Web Server Role (IIS) configuration page.
   1. Under `Role Services`, select
      1. Application Development > `ASP`
         1. Select `Add Features` button if the Add Roles and Features Wizard prompts to install ISAPI Extensions.
   1. Click `Next`
   1. Click `Install` and let the feature installation complete.
   1. Close Server Manager.

**3. Configure IIS**
   1. Delete `C:\inetpub\wwwroot\iisstart*` if they exist.
   2. Copy contents of the C:\Temp\NutanixDialTaskTracker_v1.0.33\install\wwwroot directory to C:\inetpub\wwwroot
   3. Open elevated CMD prompt and navigate to C:\Temp\NutanixDialTaskTracker_v1.0.33\install\
   4. Execute: `%windir%\system32\inetsrv\appcmd add apppool /in < DIALTASKS_apppool.xml`
   5. Execute: `%windir%\system32\inetsrv\appcmd delete site "Default Web Site"`
   6. Execute: `%windir%\system32\inetsrv\appcmd add site /in < DIALTASKS.xml`
   7. Execute: `%windir%\system32\inetsrv\appcmd start site "DIALTASKS"`
   8. If you get a PowerShell error with any of the above commands, type "cmd" at the PowerShell prompt (and re-execute).  These are not PowerShell commands.
   9. **At this point, if you open the website in your browser, you should land on an error:**
      **"An error occurred on the server when processing the URL. Please contact the system administrator.**
      **If you are the system administrator please click here to find out more about this error."**
      **_This is because we have yet to set up and configure our database connection._**

**4. Install and Configure Microsoft SQL Server Express.**
   1. Download and launch _en_sql_server_2019_express_x64_ (SQL Server Express)
      1. Click `New SQL Server stand-alone installation or add features to an existing installation`.
      2. Accept the license terms and click `Next`.
      3. Check `Use Microsoft Update to check for updates (recommended)` and click `Next`.
      4. Wait for the Install Rules wizard to finish checking the pre-install requirements and then click `Next`.
      5. For "Feature Selection", leave all the default features enabled (checked).  Change install directories if desired.  Click `Next`.
      6. For "Instance Configuration", leave default name and instance ID.  Or change if you need to.  Either way does not matter. Click `Next`.
      7. For "Server Configuration, leave everything default. Click `Next`.
      8. For "Database Engine Configuration", leave `Windows Authentication Mode` checked and click `Add Current User` (if required).  Click `Next`.
      9. The installer will begin installing Microsoft SQL Server Express. Click `Close` when it is complete.
      10. Close the "Microsoft SQL Server Installation Center".
   2. Launch `Start` > `Microsoft SQL Server 2019` > `SQL Server 2019 Configuration Manager`
      1. Expand "SQL Server Network Configuration", Click Protocols for SQLEXPRESS.
      2. Double click TCP/IP, set Enabled to `Yes` and Listen All to `No`.  Click `IP Addresses` Tab.
      3. For each IP setting _except IP4 (127.0.0.1)_, change "Enabled" to `No`. We want _only_ IP4 to be "Enabled" = `Yes`.
      4. Additionally, make sure that the TCP Port for IP4 is set to `1433`. Click "OK" when done.
      5. In left pane, click "SQL Server Services", then right click on "SQL Server (Instance Name)" and click `Restart`.
      6. After restarting, in your previously used elevated CMD prompt, type: `netstat -na | findstr 1433`
         1. You should see TCP port 1433 listening on 127.0.0.1
         2. Don't continue until you do see port 1433 listening on 127.0.0.1
      7. Close the "SQL Server 2019 Configuration Manager".
   3. Download and install _SSMS-Setup-ENU.exe_ (SQL Server Management Studio)
      1. Leave the File Location default unless you're required to change it. Click `Install`.
      2. Wait for installation to complete.
      3. Restart Server

**5. Restore DIALTASKS database to Microsoft SQL Server, reconfigure login security and configure user.**
   1. Launch Microsoft SQL Server Management Studio and connect to your Database Instance.
   2. In the left pane (Object Explorer), right click on the root SQL Instance name and click `Properties`.
      1. Click `Security` and change the Server Authentication from Windows Authentication mode to `SQL Server and Windows Authentication Mode`.
      2. Click `OK`
      3. Again, right click the root SQL Instance name and click `Restart` (and then click `Yes` to the pop-up prompt).
   3. Create a new database called `DIALTASKS`. You can leave all defaults during creation.
   4. Restore the C:\Temp\Dial Conversion Task Tracker v1.0.33 Install\install\DIALTASKS_02042025.bak to the newly created DIALTASKS database.
      1. Right click on the newly created DIALTASKS database and choose `Tasks` > `Take Offline".
         1. Click `Drop All Active Connections` and click `OK`.
      2. Right click on the newly created DIALTASKS database and choose `Tasks` > `Restore` > `Database`.
         1. Change "Source" to `Device` and click the `...` to the right.
         2. For "Select backup devices", leave "Backup media type" as "File" and click `Add`.
         3. Navigate to "C:\Temp\Dial Conversion Task Tracker v1.0.33 Install\install" and select `DIALTASKS_12062024.bak`.
         4. Click `OK` after your selection and `OK` again to close the "Select backup devices" dialog.
         5. Under "Options", check `Overwrite the existing database (WITH REPLACE)`.
         6. Leave everything else as default and click `OK` to immediately start the restoration.
         7. After completion of the restoration, click `OK` to the confirmation dialog.
      3. The DIALTASKS should now be restored and in an online state
   5. Ensure proper user permissions for DIALTASKS database.
      1. Click `File` > `Open` > `File` and navigate to `C:\Temp\Dial Conversion Task Tracker v1.0.33 Install\install\SQLMGMT_RecreateDSNUser.sql`
      2. Execute the SQL procedure.  This will delete and recreate the required user with the correct permissions.
         1. You may see 2x errors stating "Cannot drop the login" and "Cannot drop the user".  These would be normal if I did my job right and cleaned the database properly before distributing it.

**6. Create 32-bit System DSN connection for Web Application**
   1. Navigate to the C:\Temp\Dial Conversion Task Tracker v1.0.33 Install\install directory and `double-click the ODBC_DSN.reg` file.
   2. Click `Yes` to the Registry Editor warning prompt. This will import the DSN connection into the registry.
      1. Click `OK` to the completion pop-up dialog.

**7. Restart IIS and Test Web Application**
   1. Open elevated CMD prompt window, execute: `iisreset /restart`
   2. Execute: `%windir%\system32\inetsrv\appcmd start site "DIALTASKS"`
   3. In a web browser, navigate to the IPv4 address of your new Web Application Server.
      1. Optionally, you can use `/asp_test.asp` and/or `/dsn_test.asp` to test if ASP and the database DSN are configured correctly.
      2. The default login credentials should be `nutanix` and `Nutanix/4u`

**8. Secure the Web Application**
   1. Using corporate policy, apply appropriate site hardening as required.  But make sure that you test the web application for each change you make.
   2. This web application should have no problems with running SSL.  I just didn't want to go into those steps.  But feel free to generate a cert and configure the web application to use SSL.
   2. Optionally, delete the `C:\Temp\NutanixDialTaskTracker_v1.0.33` directory
      1. Make sure to save them somewhere first. There are other .sql files that may become useful down the road.
