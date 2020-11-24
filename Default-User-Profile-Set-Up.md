# Default User Profile Configuration

---

## Overview

This documentation explains how to create DEFAULT USER profiles in Window 10 Systems. 
The creation of Default User Profiles allows the Administrator to set a base profile for all new users at first log on.
This is most useful for Windows 10 Systems with users who do not want to primarily use an admin for security concerns, users who share devices and Concepting of Enterprise Default User Profiles

The main subject matter I want to focus on is loading and loading a NTUSER.DAT hive and configuring it for a RunOnce (script) on the initial log in, XML Configuration for Taskbar and Start Menu and Adding or deleting the unusual resource

My Documentation is in order:

1. Preliminary (Using a test Windows VM, you can skip this step if you wish)
2. Tasks
3. Procedure
4. Resources


---

### Preliminary (Used to Test Setting of Default User Profile on First login, can skip ahead if you wish)

1. Show Hidden File Setting
2. Make sure your profile is in the Administrators Group
3. Clean Profiles only keep Administrator, Guest, DefaultAccount and WDAGUtilityAccount
4. Create TestUser1 (Will be used as default user to test) and TestAdmin1 (Will configure Settings for TestUser1) and add to proper groups



### 1. Show Hidden Files

We need to see the C:\Users\Default\* & C:\Users\Public\* Folders

Change the view settings in File Explorer
1. Open file explorer
2. Click on view, then "options"
3. Click on the view ta
4. Select "Display full path in the title bar," and "Show hidden files, folders and drives"
5. Deselect "Hide extensions for known file types," and "hide protected operating system files"
6. Click "Yes" on the warning message


<!-- Add Show hidden Image here -->

### 2. Make Sure Your Profile Is in the Admin Group 
1. From Powershell type *compmgmt*
2. OK the MMC Console prompt
3. System Tools > Local Users and Groups, Open the Groups Folder and Open the Administrators Folder Verify you are there

<!-- Add Groups Admin Here -->

### 3. Clean Profiles (Follow this or you can delete a needed profile)

1. Delete profiles other than Default Profile or Your current admin profile
		* Right-click Computer->Properties->Advanced System Settings->Advance Tab->User Profiles->Settings Button
		* Select the profile you want to delete (if you’ve already deleted the user, the profile will show up as “Unknown Account”) and click the delete button.
		* If you can’t delete a user, check to make sure you are not logged in as that user.
		* WARNING: Do not delete the Admin or Default Profile
2. Delete all local users other than Administrator, Guest, ITUser, DefaultAccount and WDAGUtilityAccount
<!-- Picture of Deleting Accounts -->

### 4. Create Test Users
1. ConfigUser add to local administrator account this User will configure Default Profiles
2. TestUser This user will sign in and be deleted often to test first log on settings
To Create Users and Add to the Groups
1. From Powershell type compmgmt
2. OK the MMC Console prompt
3. System Tools > Local Users and Groups, Right Click the Users Folder > Create New User (to make it easy no need to change password at sign in) > Open Groups and add user to the group (Double click group, click add and typr in user name (one it is underlined it has accepted the spelling) Apply and OK

<!-- Picture of User Creation and Adding to a Group -->
---
## Tasks
1. Make the corporate logo the default background for all users
2. Set the Desktop icons
3. Remove the Microsoft Edge icon
4. Remove the Chrome desktop shortcut
5. Configure the Start Menu with important links for employees
6. Configure taskbar with important links for employees
---
## Procedure Task 1: Use Group Policy to Set the Background Wallpaper
1. Choose a PNG File for the Desktop Back Ground
2. Add the Ping file to C:\users\public\downloads
3. Open the local group policy editor
*Powershell > *gpedit.msc*
4. Enable the desktop wallpaper policy and point the location to the yourlogo.png file in the public downloads folder
5. Update the policy
*Open a PowerShell window as administrator
Run the command, *gpupdate /force*

<!-- Add Picture of group policy location here -->
---
## Procedure Task 2: Set the Desktop ICONs
1. In your main user account (Configure User Account) Find the link files to programs (Right click show file location gets many .lnk files)
2. Add those .lnk files to the default desktop (C:\users\default\Desktop)

<!-- Add Picture of group policy for wallpaper here location here -->

## Procedure Task 3: Remove Microsoft Edge Icon From the Desktop

*The Microsoft Edge shortcut is not located in either the Default profile's desktop folder or the public folder.  In fact, it doesn't exist anywhere.  There is no .lnk file to delete.  You can delete it after you log on, but you can't remove it from the profile in the way we added the other shortcuts to the profile.  We can however modify the registry to keep it from showing up.  See the resource link for how to do this from the command line if you are interested*

1. open the registry
* Regedit.exe
2. Browse to HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer
* Right-click on the Key (folder) and choose "New->DWORD (32-bit) Value"
3.  Name it "DisableEdgeDesktopShortcutCreation"
*Double click on the entry and change the value to "1"

<!-- Add caption of Registry MS Edge Dword Location -->

## Procedure Task 4: Remove Chrome Desktop Shortcut

*Chrome is another shortcut that you can't just delete from the default or public profile.  When a user logs in for the first time, Chrome checks to see if there is a Chrome icon in the public desktop folder, if there isn't, it creates one.  Our solution will be two-fold.  We will create a PowerShell script that has two commands.  One command will set the location as the public desktop folder and the other command will delete the .lnk file.  The second step is to add the location of this script to the registry in a location where the script will only run the first time the user logs on.*

0. Getting the permissions right:
1. Add "Authenticated Users" to the C:\users\public\desktop" folder ACL (This is adding and setting NTFS permissions)
2. Give Authenticated Users modify permissions
3. Create script

```
Set-Location -Path C:\Users\Public\Desktop

	if (Test-Path "C:\Users\Public\Desktop\Google Chrome.lnk"){

Remove-Item "Google Chrome.lnk"

}
Set-Location -Path $home\Desktop

If (Test-Path “Google Chrome.lnk”){

Remove-Item “Goolge Chrome.lnk”

}

```

4. Save the file as "RemoveChrome.ps1" in the public documents folder
5. Enable scripts on the system by running the following command
		
`Set-ExecutionPolicy RemoteSigned`


## Procedure Task 5: Configure the Start Menu with important links for employees

1. As an Authenticated User customize your start menu (If you need help customize start menu in resources, its as easy as dragging dropping in most cases)
2. When you have completed the configuration, export the configuration to an XML file named "LayoutModification.xml"

`Export-StartLayout "LayoutModification.xml"`

3. Copy the file to the Default User's profile C:\Users\Default\AppData\Local\Microsoft\Windows\Shell

`Copy-Item "LayoutModification.xml" -Path C:\Users\Default\AppData\Local\Microsoft\Windows\Shell`


### Procedure Task 6: Configure taskbar with important links for employees

1. Use notepad from powershell to open LayoutModification.xml THIS IS IMPORTANT AS SAVING IT THIS WAY AS ADMIN SHELL WE CAN MAKE CHANGES 

`notepad C:\Users\Default\AppData\Local\Microsoft\Windows\Shell`

2. A Look at the XML file

```xml
# Schemas Start Menu (Startlayout), Taskbar (tasklayout) the line you do not have if you don't have it

<?xml version="1.0" encoding="utf-8"?>
<LayoutModificationTemplate
    xmlns="http://schemas.microsoft.com/Start/2014/LayoutModification"
    xmlns:defaultlayout="http://schemas.microsoft.com/Start/2014/FullDefaultLayout"
    xmlns:start="http://schemas.microsoft.com/Start/2014/StartLayout"
    xmlns:taskbar="http://schemas.microsoft.com/Start/2014/TaskbarLayout"
    Version="1">

 # Below is where the customizing begins (TASKBAR LAYOUT)  [Patter is taskbar:UWA  AppUserModelID = "location of application or .lnk" 

 <CustomTaskbarLayoutCollection PinListPlacement="Replace">
    <defaultlayout:TaskbarLayout region="US">
      <taskbar:TaskbarPinList >

        <taskbar:UWA AppUserModelID="Microsoft.MicrosoftEdge_8wekyb3d8bbwe!MicrosoftEdge" />
        <taskbar:DesktopApp DesktopApplicationLinkPath="%APPDATA%\Microsoft\Windows\Start Menu\Programs\System Tools\File Explorer.lnk" />
        <taskbar:UWA AppUserModelID="Microsoft.Office.Word_8wekyb3d8bbwe!microsoft.word" />
        <taskbar:DesktopApp DesktopApplicationLinkPath="%ALLUSERSPROFILE%\Microsoft\Windows\Start Menu\Programs\Accessories\Paint.lnk"/>
        <taskbar:UWA AppUserModelID="Microsoft.Reader_8wekyb3d8bbwe!Microsoft.Reader" />

      </taskbar:TaskbarPinList>
    </defaultlayout:TaskbarLayout>
</CustomTaskbarLayoutCollection>

# Here we are starting the Start:tile options 


<LayoutOptions StartTileGroupCellWidth="6" StartTileGroupsColumnCount="1" />
  <DefaultLayoutOverride>
    <StartLayoutCollection>
      <defaultlayout:StartLayout GroupCellWidth="6" xmlns:defaultlayout="http://schemas.microsoft.com/Start/2014/FullDefaultLayout">


        <start:Group Name="Life at a glance" xmlns:start="http://schemas.microsoft.com/Start/2014/StartLayout">
          <start:Tile Size="2x2" Column="0" Row="0" AppUserModelID="Microsoft.MicrosoftEdge_8wekyb3d8bbwe!MicrosoftEdge" />
          <start:Tile Size="2x2" Column="4" Row="0" AppUserModelID="Microsoft.Windows.Cortana_cw5n1h2txyewy!CortanaUI" />
          <start:Tile Size="2x2" Column="2" Row="0" AppUserModelID="Microsoft.BingWeather_8wekyb3d8bbwe!App" />


        </start:Group>        
      </defaultlayout:StartLayout>
    </StartLayoutCollection>
  </DefaultLayoutOverride>



</LayoutModificationTemplate>
```
3. What we are modifying

* Adding Schema for Taskbar if needed in area listed above: xmlns:taskbar="http://schemas.microsoft.com/Start/2014/TaskbarLayout" in the schema area

* Modifying what taskbar shows: <taskbar:DesktopApp DesktopApplicationLinkPath="%APPDATA%\Microsoft\Windows\Start Menu\Programs\System Tools\File Explorer.lnk" /> (this adds filexplorer)


---

## Resources

[Wallpaper](https://www.smartdeploy.com/blog/customize-default-profiles/)

[Removing Microsoft Edge](https://superuser.com/questions/1323943/prevent-edge-desktop-shortcut-on-new-profiles)

[Load Default User Registry Settings](https://chadschultz.azurewebsites.net/2012/04/25/tip-49-how-do-you-set-default-user-profile-registry-settings/)

[RunOnce registry key](https://cmatskas.com/configure-a-runonce-task-on-windows/)

[Configure the Start Menu](https://www.smartdeploy.com/blog/customize-default-profiles/)

[Taskbar sample configuration](https://docs.microsoft.com/en-us/windows/configuration/configure-windows-10-taskbar#remove-default-apps-and-add-your-own)

[How to customize the Taskbar](https://www.smartdeploy.com/blog/customize-default-profiles/)