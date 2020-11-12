**Default User Profile Creation**

Overview:

This documentation explains how to create DEFAULT USER profiles in Window 10 Systems\ 
The creation of Default User Profiles allows the Administrator to set a base profile for all new users\
Performing this will assist in Default Profile Creation on Home Windows 10 Systems as well as concepts for Enterprise\
I am explaining the process on a Windows 10 VMWare image and will assume you have an image ready although this is not needed\

I go through these main steps in my documentation:

Prelims: This step is not needed but I added it for practice. If you are browsing for more specific answers please skip. This prelim assumes you have a test Windows 10 image in a virtual machine 

Tasks: Configure for the default user profile a Wallpaper, Desktop Icons, Removal of Icons desktop and taskbar (Edge and chrome) is the example here, configure the start menu and Configure the taskbar

Procedure: Group Policy for the Desktop background, Utilizing default and Public Profile (why we show hidden files), Modifying Registry settings (Edge Removal), Removal of Chrome on the Desktop (Script, Loading / Unloading DAT hive), Start Menu and Taskbar Settings in the XML file

Sources: Places of interest to explore more and get a better understanding

Prelim:

    1. Show Hidden File Setting
	2. Make sure your profile is in the Administrators Group
	3. Delete All Profiles except Your Admin User ( NOTE: KEEP THE Administrator, Guest, DefaultAccount and WDAGUtilityAccount)
	4. Create TestUser1 (Will be used as default user to test) and TestAdmin1 (Will configure Settings for TestUser1) and add to proper groups
	5. Review how to Delete TestUser Profiles for testing (The Default Profiles, Run Once Can only be tested on first log on of user)

Tasks:

	1. Make the corporate logo the default background for all users
	2. Set the Desktop icons
	3. Remove the Microsoft Edge icon
	4. Remove the Chrome desktop shortcut
	5. Configure the Start Menu with important links for employees
    6.Configure the taskbar with important links for employees



Procedure:

	1. Group policy will be used to set the desktop background
	2. Desktop shortcuts will be configured by adding or deleting them from either 
        the default or public profile
	3. The Edge desktop shortcut will be removed by modifying a registry setting
	4. The Chrome desktop icon will be removed by writing a PowerShell script 
        that will run when the user first logs in
	5. The start menu will be configured by using a PowerShell command that creates a an XML configuration file
        The taskbar will be configured by modifying the XML configuration file

Sources:

Wallpaper: https://www.smartdeploy.com/blog/customize-default-profiles/ \
Removing Microsoft Edge: https://superuser.com/questions/1323943/prevent-edge-desktop-shortcut-on-new-profiles \
Load Default User Registry Settings: https://chadschultz.azurewebsites.net/2012/04/25/tip-49-how-do-you-set-default-user-profile-registry-settings/ \
RunOnce registry key: https://cmatskas.com/configure-a-runonce-task-on-windows/ \
Configure the Start Menu: https://www.smartdeploy.com/blog/customize-default-profiles/ \
Taskbar sample configuration: https://docs.microsoft.com/en-us/windows/configuration/configure-windows-10-taskbar#remove-default-apps-and-add-your-own \
How to customize the Taskbar: https://www.smartdeploy.com/blog/customize-default-profiles/ 


** Prelims (Assume you already have a VM with Windows 10 installed and with a backup snap shot**

**1. Show Hidden Files**

We need to see the C:\Users\Default & C:\Users\Public Folder to add Items via the GUI.\
I like to unhide and see as much as I can so my setting are usually:

![image](https://user-images.githubusercontent.com/74334265/98891940-dbecf080-2464-11eb-8e52-b7ea5d888dd6.png)


Show Hidden files Completion Path:
File Explorer > View > Options > Folder Options > View

-	Show hidden files folders and drives



**Creating User & Group Profiles** 

You will want to be Administrator or Add your profile to the Administrator Group  


Control Panel > Administrative Tools > Computer Management > Local Users and Groups > In Groups make sure your Current profile is admin

Create New user or Group

Create User and Add User to Group: 

Control Panel > Administrative Tools > Computer Management > Local Users and Groups > Right Click Users Create New user or Group

Right click on Group and enter user to add

Deleting User Profiles:

![image](https://user-images.githubusercontent.com/74334265/98891902-c5469980-2464-11eb-9a73-10b34fc3decd.png)

NOTE: This deletes the profile created for the user not the user to delete user do that through computer management

Right-click Computer->Properties->Advanced System Settings->Advance Tab->User Profiles->Settings Button OR Control Panel > System > Advanced System Settings > Advance tab > User Profiles > Settings Button
Select the profile you want to delete (if you’ve already deleted the user, the profile will show up as “Unknown Account”) and click the delete button.
If you can’t delete a user, check to make sure you are not logged in as that user.

Testing:

To test delete user profile and sign in as the user again



1.	Setting Up the Wallpaper

2.	Choose the .png (Picture for the background) C:\Users\Public\Pictures Save in Public Pictures Folder
3.	Enable the Desktop wall paper policy
-	Run gpedit.msc > User Configuration > Administrative Template > Desktop > Desktop Wallpaper > Enabled 
-	In the wall paper name add the location to the .PNG you choose (C:\Users\Public\Pictures\picture.png)
4.	Update the policy 
-	Administrator Powershell run the command gpupdate /force


2. Setting Up the Desktop Icons
Locations:

Default Profile Desktop: C:\Users\Default\Desktop\ (add wireshark, powershell, edge, chrome here for example)
Public Desktop Folder: C:\Users\Public\Desktop (add MS Paint here for example) 

.lnk Files (Link Files)

 (Need Admin to Complete these steps)

1.	Find the .lnk files for the programs you want to add
-	Right click program from your machine > choose File location (or copy the link)
-	Copy .lnk file and paste in C:\users\default\Desktop

2a. Removing Microsoft Edge

Microsoft Edge does not have a .lnk to delete (Often)

1.	Open the  Registry > Regedit.exe (from powershell) 
2.	Browse to HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer
3.	Right-click on the Key (folder) and choose "New->DWORD (32-bit) Value"
4.	Name it "DisableEdgeDesktopShortcutCreation"
5.	Double click on the entry and change the value to "1"

3.	Configure the Default user's start menu

Locations:

Store XML file for defaultUser Configuration: C:\Users\Default\AppData\Local\Microsoft\Windows\Shell

1.	Set up the start menu on your (Admin Machine as you want it) Drag and drop or reference the link above
2.	When complete export the .xml (holds the settings)
-	Administrator Powershell type
o	Export-StartLayout LayoutModifiction.xml
3.	Copy the file to C:\Users\Default\AppData\Local\Microsoft\Windows\Shell

4.	Configure Taskbar

1.	Understand the XML from above (we are using that XML to modify the taskbar)
-	Powershell > notepad.exe LayoutModification.xml
2.	Below is a copy of a default Windows xml file I will highlight what is added and note with a <-
a.	Add the Taskbar option in the Template (By default it is not there)
b.	Add tags 
c.	Add Icons for the Taskbar and Programs\
Note taskbar:UWA App user model ID for Edge and Word
Note paths in percentage signs for locations of file explorer %APPDATA%
Note %ALLUSERPROFILES% should point to the lnk files from the start menu

** Important to open the XML with Admin Powershell

Notepad C:\Users\Default\AppData\Local\Microsoft\Windows\Shell\LayoutModifaction.xml


<LayoutModificationTemplate 

xmlns:defaultlayout="http://schemas.microsoft.com/Start/2014/FullDefaultLayout" xmlns:start="http://schemas.microsoft.com/Start/2014/StartLayout" Version="1" xmlns="http://schemas.microsoft.com/Start/2014/LayoutModification"

xmlns:taskbar=http://schemas.microsoft.com/Start/2014/TaskbarLayout  Added task Bar option

    Version="1">


<CustomTaskbarLayoutCollection PinListPlacement="Replace">   <-Added Tags 
    <defaultlayout:TaskbarLayout>
      <taskbar:TaskbarPinList>
# Adding ICONS for task Bar below | Edge, Word built in MS are UWA as noted and File explorer is located in app data as shown below#

<taskbar:UWA AppUserModelID="Microsoft.MicrosoftEdge_8wekyb3d8bbwe!MicrosoftEdge" /> <-Add the ICONS for the programs

<taskbar:DesktopApp DesktopApplicationLinkPath="%APPDATA%\Microsoft\Windows\Start Menu\Programs\System Tools\File Explorer.lnk" /> <-Added Icons for the programs

<taskbar:DesktopApp DesktopApplicationLinkPath="%ALLUSERSPROFILE%\Microsoft\Windows\Start Menu\Programs\Accessories\Paint.lnk" /> Added Icons for the Programs

<taskbar:DesktopApp DesktopApplicationLinkPath=" ="%ALLUSERSPROFILE%\Microsoft\Windows\Start Menu\Programs \ wireshark.lnk" />Added Icons for the program
      
</taskbar:TaskbarPinList>
    </defaultlayout:TaskbarLayout>
  </CustomTaskbarLayoutCollection>

  <LayoutOptions StartTileGroupCellWidth="6" />
  <DefaultLayoutOverride>
    <StartLayoutCollection>
      <defaultlayout:StartLayout GroupCellWidth="6">
        <start:Group Name="Productivity">
          <start:Folder Name="" Size="2x2" Column="2" Row="0">
            <start:DesktopApplicationTile Size="2x2" Column="0" Row="2" DesktopApplicationLinkPath="%APPDATA%\Microsoft\Windows\Start Menu\Programs\OneDrive.lnk" />
            <start:Tile Size="2x2" Column="2" Row="2" AppUserModelID="Microsoft.Office.OneNote_8wekyb3d8bbwe!microsoft.onenoteim" />
            <start:DesktopApplicationTile Size="2x2" Column="0" Row="0" DesktopApplicationLinkPath="%APPDATA%\Microsoft\Windows\Start Menu\Programs\Outlook.lnk" />
            <start:DesktopApplicationTile Size="2x2" Column="2" Row="4" DesktopApplicationLinkPath="%APPDATA%\Microsoft\Windows\Start Menu\Programs\PowerPoint.lnk" />
            <start:DesktopApplicationTile Size="2x2" Column="4" Row="0" DesktopApplicationLinkPath="%APPDATA%\Microsoft\Windows\Start Menu\Programs\Excel.lnk" />
            <start:DesktopApplicationTile Size="2x2" Column="2" Row="0" DesktopApplicationLinkPath="%APPDATA%\Microsoft\Windows\Start Menu\Programs\Word.lnk" />
            <start:Tile Size="2x2" Column="0" Row="4" AppUserModelID="Microsoft.SkypeApp_kzf8qxf38zg5c!App" />
          </start:Folder>
          <start:Tile Size="2x2" Column="4" Row="0" AppUserModelID="microsoft.windowscommunicationsapps_8wekyb3d8bbwe!Microsoft.WindowsLive.Mail" />
          <start:Tile Size="2x2" Column="0" Row="0" AppUserModelID="Microsoft.MicrosoftOfficeHub_8wekyb3d8bbwe!Microsoft.MicrosoftOfficeHub" />
        </start:Group>
        <start:Group Name="Explore">
          <start:Folder Name="Play" Size="2x2" Column="4" Row="2">
            <start:Tile Size="2x2" Column="4" Row="0" AppUserModelID="828B5831.HiddenCityMysteryofShadows_ytsefhwckbdv6!App" />
            <start:Tile Size="2x2" Column="4" Row="2" AppUserModelID="DolbyLaboratories.DolbyAccess_rz1tebttyb220!App" />
            <start:Tile Size="2x2" Column="0" Row="2" AppUserModelID="Facebook.317180B0BB486_8xx8rvfyw5nnt!App" />
            <start:Tile Size="2x2" Column="0" Row="0" AppUserModelID="Microsoft.MicrosoftSolitaireCollection_8wekyb3d8bbwe!App" />
            <start:Tile Size="2x2" Column="2" Row="0" AppUserModelID="HuluLLC.HuluPlus_fphbd361v8tya!App" />
            <start:Tile Size="2x2" Column="2" Row="2" AppUserModelID="AdobeSystemsIncorporated.AdobePhotoshopExpress_ynb6jyjzte8ga!App" />
          </start:Folder>
          <start:Tile Size="2x2" Column="2" Row="0" AppUserModelID="Microsoft.BingWeather_8wekyb3d8bbwe!App" />
          <start:Tile Size="2x2" Column="2" Row="2" AppUserModelID="SpotifyAB.SpotifyMusic_zpdnekdrzrea0!Spotify" />
          <start:Tile Size="2x2" Column="4" Row="0" AppUserModelID="Microsoft.BingNews_8wekyb3d8bbwe!AppexNews" />
          <start:Tile Size="2x2" Column="0" Row="0" AppUserModelID="Microsoft.WindowsStore_8wekyb3d8bbwe!App" />
          <start:Tile Size="2x2" Column="0" Row="2" AppUserModelID="Microsoft.ZuneVideo_8wekyb3d8bbwe!Microsoft.ZuneVideo" />
        </start:Group>
        <start:Group Name="">
          <start:DesktopApplicationTile Size="2x2" Column="0" Row="0" DesktopApplicationLinkPath="%ALLUSERSPROFILE%\Microsoft\Windows\Start Menu\Programs\Accessories\Snipping Tool.lnk" />
          <start:Tile Size="2x2" Column="3" Row="0" AppUserModelID="Microsoft.WindowsCalculator_8wekyb3d8bbwe!App" />
        </start:Group>
      </defaultlayout:StartLayout>
    </StartLayoutCollection>
  </DefaultLayoutOverride>
</LayoutModificationTemplate>



5.	Remove Chrome Icon from desktop

You can not delete this short cut and everytime a user signs on chrome automatically check to see if it is there and if it is not it will create the short cut. Sometimes you do not want to use chrome


1.	Add "Authenticated Users" to the C:\users\public\desktop" folder ACL
-	With Admin rights or access go to C:\users\public\desktop
-	Right Click Public Desk Top > Properties > Security tab > edit > Add authenticated Users
2.	Give Authenticated users MODIFY permissions 
-	Highlight Authenticated Users and Check the modify box below > Click Apply > Click Ok

3.	Create a powershell script (I use ISE) The script is below

# Set location to public Desktop

Set-location -Path C:\Users\Public\Desktop

# Test the location to see if it has the Chrome Short cut

If (Test-Path “C:\Users\Public\Desktop\Google Chrome.lnk”){

#Delete the chrome link

Remove-Item -Path “C:\Users\Public\Desktop\Google Chrome.lnk”

}

# In case it removes from folder but not desktop which it may 

# Set Location to home desktop

Set-Location -Path $home\Desktop

# Test the Path for the lnk file

If (Test-Path “Google Chrome.lnk”){

#Delete the chrome lnk file

Remove-Item “Goolge Chrome.lnk”

}



4.	Save the above file in C:\Users\Public\Documents as a ps1 (removechrome.ps1)
5.	Enable scripts on the system with powershell (Admin)

Set-ExecutionPolicy RemoteSigned
6.	Load the NTUSER.DAT (it will create a hive so you can change it)
-	Admin powershell run regedit.exe
-	Locate the HKEY_USERS key and highlight it
-	On the top corner of the regedit choose file > load hive
-	Point it to C:\Users\Default\NTUSER.DAT
-	Name it whatever
-	Under the loaded hive above navigate to Software > Microsoft > Windows > CurrentVersion > RunOnce
-	Right Click Run Once > New > String Value 
-	Name it Remove Chrome
-	Enter in the value  powershell.exe C:\Users\Public\Documents\removechrome.ps1
7.	UNLOAD THE HIVE : Highlight hive and unload it 
