##Set up

Two Virtual Machines on the same network

##What is covered

1. Create Folder Struture and content with powershell
2. Create Users and Groups Powershell and GUI
3. ICACLS NTFS permissions and ACE's
4. Share a folder and set share permissions
5. Map a drive using Net Use via powershell
6. Setting Group Policies 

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