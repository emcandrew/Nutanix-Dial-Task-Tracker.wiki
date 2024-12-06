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
2. Main item 2
    1. Sub-item 2.1
        1. Sub-sub-item 2.1.1



