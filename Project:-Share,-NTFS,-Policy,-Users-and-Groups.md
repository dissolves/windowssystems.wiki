## Set up

Two Windows 10 Virtual Machines on the same network
Admin user access to both 

## Main Points

Showing share permissions VS NTFS permissions
Showing Explict vs Inheritied NTFS permission
Mapping Share Drives with netuse
Setting Permissions with ICACLS  

## What is covered

1. Create Folder Struture and content with powershell
2. Create Users and Groups Powershell and GUI
3. ICACLS NTFS permissions and ACE's
4. Share a folder and set share permissions
5. Map a drive using Net Use via powershell
6. Setting Group Policies 

## Machine 1

### Create folder structure using Powershell

Create the Directories 

``` 
New-Item -ItemType Dir C:\Dir1\Dir2\Dir3\user1
New-Item -ItemType Dir C:\Dir1\Dir2\Dir3\user2
```

Create files with content

```
New-Item -ItemType File C:\Dir1\Dir2\Dir3\user1\User1-file.txt -Value "User1 info"
New-Item -ItemType File C:\Dir1\Dir2\Dir3\user2\User2-file.txt -Value "User2 info"
```

### Create User with net user in powershell

```
net user user1 password /ADD
net user user2 password /ADD
```

### Create a Group with Local Users and Group and add the Users
 
Open Computer Management (Control Panel > Administrative Tools > Local Users and Groups, right click Groups folder and choose new Group. Name it Group1

Click on the ADD radio button and enter the Users 1 and 2 to the Group

### Setting User Permissions with ICACLS in powershell

View the current permissions on Dir3

```
icacls C:\Dir1\Dir2\Dir3
```

Break inheritance on Dir3 keep the Explict permissions to make this easier

```
icacls C:\Dir1\Dir2\Dir3 /inheritance:d 
```

Set Read and Execute Permission for Group1 on Dir3

```
icacls C:\Dir1\Dir2\Dir3 /grant "Group1:rx"
```

Give your currentuser full control

```
icacls C:\Dir1\Dir2\Dir3 /grant "currentuser:f"
```

Give Administrators Group full control (not the administrator)

```
icacls C:\Dir1\Dir2\Dir3 /grant "currentuser:f"
```

Remove all other accounts

```
icacls C:\Dir1\Dir2\Dir3 /remove System
```
```
icacls C:\Dir1\Dir2\Dir3 /remove "Authenticated Users"
```
```
icacls C:\Dir1\Dir2\Dir3 /remove Users
```
Give Group1 and curretuser permissions on user1 and user2 directory
```
icacls C:\Dir1\Dir2\Dir3\user1 /grant "Group1:rx"
icacls C:\Dir1\Dir2\Dir3\user2 /grant "Group1:rx"
icacls C:\Dir1\Dir2\Dir3\user1 /grant "currentuser:F"
icacls C:\Dir1\Dir2\Dir3\user2 /grant "currentuser:F"
```

### Set NTFS permissions on the user1 directory through GUI properties

Right Click on user1 directory > Properties > Security tab, Add user1 

Give user1 read execute, change but not delete NTFS permissions

Click the advanced radio button, double click user1 and check 

Traverse, List/Read, Read Attributes, Read Permissions, Create/Write Data, Write Attributes, write extended atttributes  

Click Apply

### Set NTFS Permissions for user2 directory through GUI properties

Right Click on user1 directory > Properties > Security tab, Add user2

Give user2 read, execute change and delete NTFS permissions

Click user name and choose modify

### Test the NTFS Permissions (Still Machine 1)

Sign in as user1 and determine permissions are correct via NON ADMIN Powershell 

Go to the directory

```
Set-Location C:\Dir1\Dir2\Dir3\user1
```

Determine you are user1
```
whoami
```

Make a change to the file user1-file.txt

```
Add-Content user1-file.txt -Value "Made a Change"
```

Read Contents of the file

```
Get-Content user1-file.txt
```

Try to delete the file (should error) 

```
Remove-Item user1-file.txt
```
Sign in as user2 and determine permissions are correct via NON ADMIN Powershell 

Go to the directory

```
Set-Location C:\Dir1\Dir2\Dir3\user2
```

Determine you are user2
```
whoami
```

Make a change to the file user2-file.txt

```
Add-Content user2-file.txt -Value "Made a Change"
```

Read Contents of the file

```
Get-Content user2-file.txt
```

Try to delete the file (should remove) 

```
Remove-Item user2-file.txt
```

## Share A File and Set Share Permissions

On dir3 right click > properties > sharing tab,
Advanced Sharing Add group3 and choose only read permissions

#### On Machine 2

## Map a Share Drive Via Net Use 

Map a drive on Machine 2 to dir user1 as user1, Choosing the next open drive
From an admin powershell

```
net use /Home * \\<ip address of Machine1>\dir3\user1 /User:user1 password /persistent:Yes
```
Verify the share
```
net use
```
Sign into the Drive the share is mapped to
```
Set-Location Z:
```
Test the Share & NTFS permissions on the user1-file.txt

Testing this allows us to see the hierarch of permissions between Shares and NTFS permissions

Remove the share

```
net use /delete z:
```

Do the same and test with user2