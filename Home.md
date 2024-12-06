# Installation Guide

## Assumptions
* This document assumes that you are at minimum, proficient with basic server, website and database administration.  The steps outlined below are all relatively basic.  So while detailed, I will not go into extreme detail.  Things like "restore database" assumes that you know how, or can google how to restore a Microsoft SQL database.

## Prerequisites
* Build out a Microsoft Windows Server.  This can be any version (2003 and up) capable of supporting the database engine you chose to run.
  * For the purpose of this document, I am using Microsoft Windows Server 2019
* Download Microsoft SQL Server Express.
  * For the purpose of this document, I am using Microsoft SQL Server Express 2019
* Download Microsoft SQL Server Management Tool.
* Download the zip file for this project.

## Steps
**1. Install Microsoft IIS**
1. Open Server Manager
1. Select "Add roles and features"
1. Under "Server Roles", select "Web Server (IIS)"
   1.  Select "Add Features" button if the Add Roles and Features Wizard prompts to install [Tools] IIS Management Console.
1. Click "Next"
1. Leave the "Features" page as default, click "Next"
1. Click "Next" at the "Web Server Role (IIS) configuration page.
1. Under "Role Services", select
   1. Basic Authentication
   1. Application Development > ASP
      1. Select "Add Features" button if the Add Roles and Features Wizard prompts to install ISAPI Extensions.
1. Click "Next"
1. Click "Install" and let the feature installation complete.
1. Close Server Manager.

**2. Configure IIS**
   1. Copy contents of the NutanixDialTaskTracker_vX.zip\wwwroot directory to C:\inetpub\wwwroot
   2. Copy DIALTASKS.xml and DIALTASKS_apppool.xml to C:\Temp
   3. Open elevated CMD prompt and navigate to C:\Temp
   4. Execute: `%windir%\system32\inetsrv\appcmd add apppool /in < DIALTASKS_apppool.xml`
   5. Execute: `%windir%\system32\inetsrv\appcmd delete site "Default Web Site"`
   6. Execute: `%windir%\system32\inetsrv\appcmd add site /in < DIALTASKS.xml`
   7. Execute: `%windir%\system32\inetsrv\appcmd start site "DIALTASKS"`
   8. At this point, if you open the website in your browser, you should land on an error "`Microsoft OLE DB Provider for ODBC Drivers error '80004005'`".  This is because we have yet to set up and configure our database connection.

**3. Install and Configure Microsoft SQL Server Express.**
   1. Download and install _en_sql_server_2019_express_x64_ (SQL Server Express)
      1. Use "New SQL Server stand-alone installation or add features to an existing installation".
      2. Accept the license terms and select "Next".
      3. Check "use Microsoft Update to check for updates (recommended)" and select "Next".
      4. Wait for the Install Rules wizard to finish checking the pre-install requirements.
      5. For "Feature Selection", leave all the default features enabled (checked).  Change install directories if desired.  Select "Next".
      6. For "Instance Configuration", leave default name and instance ID.  Or change if you need to.  Either way does not matter. Select "Next".
      7. For "Server Configuration, leave everything default. Select "Next".
      8. For "Database Engine Configuration", leave "Windows Authentication Mode" checked and select "Add Current User" (if required).  Select "Next".
      9. The installer will begin installing Microsoft SQL Server Express. Click "Close" when it is complete.
      10. Close the "Microsoft SQL Server Installation Center".
   2. Launch "Start > Microsoft SQL Server 2019 > SQL Server 2019 Configuration Manager"
      1. Expand "SQL Server Network Configuration", select Protocols for MSSQLSERVER.
      2. Double click TCP/IP, set Enabled to Yes and Listen All to No.  Click "IP Addresses" Tab.
      3. For each IP setting _except IP4 (127.0.0.1)_, change "Enabled" to No. We want _only_ IP4 to be "Enabled" = Yes.
      4. In left pane, select "SQL Server Services", then right click on "SQL Server (InstancName)" and select "Restart".
      5. After restarting, in your previously used elevated CMD prompt, type: `netstat -na | findstr 1433`
         1. You should see TCP port 1433 listening on 127.0.0.1
      6. Close the "SQL Server 2019 Configuration Manager".
   3. Download and install _SSMS-Setup-ENU.exe_ (SQL Server Management Studio)
      1. Leave the File Location default unless you're required to change it. Click "Install".
      2. Wait for installation to complete.
      3. Restart Server

**4. Restore DIALTASKS database to Microsoft SQL Server, reconfigure login security and configure user.**
   1. Copy DIALTASKS_12062024.bak to C:\Temp
   2. Launch Microsoft SQL Server Management Studio and connect to your Database Instance.
   3. Create a new database called DIALTASKS.  You can leave all defaults during creation.
   4. Restore the file copied in step 1 to the newly created DIALTASKS database.
      1. Under "Options", check "Overwrite the existing database (WITH REPLACE)".
      2. Leave everything else as default.
   5. In the left pane (Object Explorer), right click on the root SQL Instance name and select "Properties".
      1. Select "Security" and change the Server Authentication from Windows Authentication mode to "SQL Server and Windows Authentication Mode".
      2. Click "OK"
      3. Again, right click the root SQL Instance name and select "Restart" (and then select "Yes" to the pop-up prompt).
   6. Ensure proper user permissions for DIALTASKS database.
      Execute: <follow instructions here>

**5. Create 32-bit System DSN connection for Web Application**
   1. Launch: `%windir%\syswow64\odbcad32.exe`
   2. Click "System DSN" tab > "Add".
   3. Select "SQL Server" driver, click "Finish".
   4. Name the DSN "NDTT"
   5. For "Server", type 127.0.0.1, click "Next".
   6. Select "With SQL Server authentication using ID and password entered by the user"
   7. Enter Login ID: NDTT and Password: nutanix/4u and click "Next"
      1. If login to the database fails, you will get an error after clicking next.
      2. If login is good, you will proceed.
   8. Leave the following step as default. No need to change the default database for this DSN.  Click "Next".
   9. Leave the following step as default. No need to change the default language. Click "Finish".
  10. Click "Test Data Source".  If everything is correct, you should see "TESTS COMPLETED SUCCESSFULLY!".  Click "OK"
  11. Click "OK" to exit the ODBC DSN Setup dialog.
  12. Click "OK" to exit the ODBC Administrator dialog.

**6. Restart IIS and Test Web Application**
   1. Back to our open elevated CMD window, execute: `iisreset /restart`
   2. In a local web browser, navigate to the IPv4 address of your new Web Application Server.
      1. Optionally, you can use `/asp_test.asp` and/or `/dsn_test.asp` to test if ASP and the database DSN are configured correctly.

