## Network Diagram :

<img width="1162" height="697" alt="image" src="https://github.com/user-attachments/assets/7a5a33b4-8fe0-423f-85ea-9ec61a234236" />

## Task 1 : Why AD Enumeration 

### AD Enumeration -

After we have our first set of valid Active Directory (AD) credentials, we will explore the different methods that can be used to enumerate AD.

<img width="920" height="410" alt="image" src="https://github.com/user-attachments/assets/74e7eb41-fc28-499b-b0d2-939223def437" />

### Techniques to enumerate AD in this room -

- The AD snap-ins of the Microsoft Management Console.
- The net commands of Command Prompt.
- The AD-RSAT cmdlets of PowerShell.
- Bloodhound

### Scope :

> SSH access - `ssh za.tryhackme.com\\<AD Username>@thmjmp1.za.tryhackme.com`

Assuming we breached the AD, the credentials which can be used for **SSH** & **RDP** are given at this page - http://distributor.za.tryhackme.com/creds

<img width="750" height="178" alt="image" src="https://github.com/user-attachments/assets/a7d8d4b8-3fe2-454a-aded-ff7b665749ca" />

`THMJMP1` - Jump host simulating our foothold.

## Task 2 : Credential injection

### Runas.exe -
If we have the AD credentials in the format of `<username>:<password>`, we can use Runas, a legitimate Windows binary, to inject the credentials into memory. The usual Runas command would look something like this:
```
runas.exe /netonly /user:<domain>\<username> cmd.exe
```

> You're doing an engagement from your own Kali/Windows attack box, which isn't part of za.tryhackme.com. During enumeration you found > valid creds: bob:Password123!. You have no way to log into a domain machine directly, but you want to use those creds to query the DC.
> 
> runas.exe /netonly /user:za.tryhackme.com\bob cmd.exe
> 
> A new cmd.exe window opens. Here's the key part:
> 
> Type whoami inside that new window → it still shows your local machine account, not bob. That's expected — Windows didn't actually validate bob's password against anything yet, because /netonly skips domain authentication at logon time.
Now run something that talks to the network, like:
dir \\thmdc.za.tryhackme.com\sysvol
> 
> or
> 
> net view \\thmdc.za.tryhackme.com
> This request goes out over SMB using bob's credentials. If bob:Password123! is correct, it works. If the password is wrong, you'll only find out now — at the point a network connection is attempted — because that's the first time Windows actually checks the credential against the DC.
net view \\thmdc.za.tryhackme.com

This request goes out over SMB using bob's credentials. If bob:Password123! is correct, it works. If the password is wrong, you'll only find out now — at the point a network connection is attempted — because that's the first time Windows actually checks the credential against the DC.

### SYSVOL directory -

- **Any AD account, no matter how low-privileged, can read the contents of the SYSVOL directory & it exists on all Domain Controllers**
- It is a shared folder for storing & delivering  Group Policy Objects (GPOs) to all computers in the domain.

<img width="1443" height="486" alt="image" src="https://github.com/user-attachments/assets/7f74abd0-dd1a-40f2-afc2-8c527cb34f5e" />


| Aspect              | `\\za.tryhackme.com\SYSVOL` (Hostname) | `\\<DC IP>\SYSVOL` (IP Address)       |
|---------------------|------------------------------------------|----------------------------------------|
| Auth attempted first | Kerberos                                 | NTLM (forced)                          |
| Why                 | Kerberos tickets have hostnames embedded | No hostname available → Kerberos fails → falls back to NTLM |
| Requires DNS        | Yes                                       | No                                      |
| Stealth use case    | Normal/default behavior                  | Useful to evade detection of Kerberos-specific attacks (e.g. Overpass-the-Hash, Pass-the-Ticket) |
| Red team relevance  | Standard operations                      | Can intentionally force NTLM to avoid triggering Kerberos-abuse alerts |


> 1. What native Windows binary allows us to inject credentials legitimately into memory? - `runas.exe`
>
> 2. What parameter option of the runas binary will ensure that the injected credentials are used for all network connections? - `/netonly`
>
> 3. What network folder on a domain controller is accessible by any authenticated AD account and stores GPO information? - `SYSVOL`
> 
> 4. When performing dir \\za.tryhackme.com\SYSVOL, what type of authentication is performed by default? - `Kerberos authentication`

## Enumerating thorugh Microsoft Management Console 

### Microsoft Management Console with RSAT snap-ins-

On the THM jump box, RSAT is already installed. When you open MMC with RSAT, its connections use the AD credentials injected via runas

In MMC, we can now attach the AD RSAT Snap-In:

```
Click File -> Add/Remove Snap-in
Select and Add all three Active Directory Snap-ins
Click through any errors and warnings
Right-click on Active Directory Domains and Trusts and select Change Forest
Enter za.tryhackme.com as the Root domain and Click OK
Right-click on Active Directory Sites and Services and select Change Forest
Enter za.tryhackme.com as the Root domain and Click OK
Right-click on Active Directory Users and Computers and select Change Domain
Enter za.tryhackme.com as the Domain and Click OK
Right-click on Active Directory Users and Computers in the left-hand pane
Click on View -> Advanced Features 
```
Now we can confirm that MMC is pointed to `za.tryhackme.com`

<img width="946" height="205" alt="image" src="https://github.com/user-attachments/assets/c3ee71a5-f2f7-41cc-ae4b-fdd1cc396e3c" />

Now we can start enumerating information about AD structure.

### Users and Computers -

Expanding the snapin, we see the OU structure.

<img width="1012" height="490" alt="image" src="https://github.com/user-attachments/assets/b6abcb54-957f-4179-8a2c-d490af12ea4b" />

Under people direcotory, we see that users are divided according to department OU's.

<img width="912" height="687" alt="image" src="https://github.com/user-attachments/assets/8a4d680a-2f26-4770-bb1b-5a0cde4ecf7d" />

Upon clicking on each user, we can see full details of that user as in what group he is part of etc..,

<img width="416" height="556" alt="image" src="https://github.com/user-attachments/assets/4be16eea-1de1-4b90-b1bf-25733d32b600" />

 If we click on either Servers or Workstations, the list of domain-joined machines will be displayed.

<img width="1065" height="631" alt="image" src="https://github.com/user-attachments/assets/ae535a1d-a760-4193-b19f-f25328869dc8" />

> If we had the relevant permissions, we could also use MMC to directly make changes to AD, such as changing the user's password or adding an account to a specific group. 


> 1. How many Computer objects are part of the Servers OU? - `2`
>
> 2. How many Computer objects are part of the Workstations OU? - `1`
>
> 3. How many departments (Organisational Units) does this organisation consist of? - `7`
>
> 4. How many Admin tiers does this organisation have? - `3`
>
> 5. What is the value of the flag stored in the description attribute of the t0_tinus.green account?
> <img width="749" height="515" alt="image" src="https://github.com/user-attachments/assets/e28dfcd7-1140-4272-850e-a9b228f1f7fa" />


## Enumeration thorough CMD

### Users -
- `net user /domain` - to list all users in AD
  <img width="664" height="542" alt="image" src="https://github.com/user-attachments/assets/2adf6dda-88d4-4373-b4c8-3b05082e618e" />

<img width="742" height="465" alt="image" src="https://github.com/user-attachments/assets/7bf8aee6-3908-4d25-9149-82132bac4104" />

### Groups -
- `net group /domain` - lists all groups in AD
  <img width="665" height="483" alt="image" src="https://github.com/user-attachments/assets/cf30ddf6-ba01-4807-9468-fdf6d551cfe8" />
  <img width="675" height="226" alt="image" src="https://github.com/user-attachments/assets/c8b77eb8-fc73-4b36-8554-c6b64f39d2a2" />

### Password Policy -
- `net accounts /domain` - to enumerate the password policy of the domain.
  <img width="663" height="219" alt="image" src="https://github.com/user-attachments/assets/a5383762-a8aa-4ea9-9c66-be02062e4225" />

> This information can benefit us if we want to stage additional password spraying attacks against the other user accounts that we have now enumerated.
> It can help us better guess what single passwords we should use in the attack and how many attacks can we run before we risk locking accounts.

> 1. Apart from the Domain Users group, what other group is the aaron.harris account a member of? - `Internet Access`
> <img width="705" height="466" alt="image" src="https://github.com/user-attachments/assets/6f20d1c5-55cf-4388-b3a3-abd7f9096ad6" />

> 2. Is the Guest account active? (Yay,Nay) - `Nay`
> <img width="743" height="463" alt="image" src="https://github.com/user-attachments/assets/67c301c3-274b-4222-9e6a-78d3f6c21268" />

> 3. How many accounts are a member of the Tier 1 Admins group? - `7`
> <img width="664" height="226" alt="image" src="https://github.com/user-attachments/assets/62f1851b-7711-44c0-8696-4f57be6bc3d8" />

> 4. What is the account lockout duration of the current password policy in minutes? - `30`
> <img width="683" height="224" alt="image" src="https://github.com/user-attachments/assets/d2ea887c-12fc-4ac1-823d-a4992aacb5ef" />

## Enumeration through Powershell

Complete list of cmdlets - [ActiveDirectory PowerShell Module](https://docs.microsoft.com/en-us/powershell/module/activedirectory/?view=windowsserver2022-ps)  

 

### Users -

- `Get-ADUsers` - to list & enumerate any AD user.
<img width="869" height="1008" alt="image" src="https://github.com/user-attachments/assets/586aeefb-7a67-4390-8b4b-ebcc10fbc4e9" />

> For most of these cmdlets, we can also use the `-Filter` parameter that allows more control over enumeration and use the `Format-Table` cmdlet to display the results such as the following neatly:

<img width="929" height="205" alt="image" src="https://github.com/user-attachments/assets/32d501b2-1c3f-4e81-b49b-cc557ed3507c" />

### Groups - 

- `Get-ADGroup` - to enumerate AD groups

<img width="639" height="170" alt="image" src="https://github.com/user-attachments/assets/550a2468-48ef-44fb-8178-a1f573391187" />

- `Group-ADGroupMember` - to enumerate group memberships
<img width="737" height="439" alt="image" src="https://github.com/user-attachments/assets/f101032a-c9b0-41fb-9752-701e85ae74a9" />

### AD objects -

- `Get-ADObject` - used to perform more generic search for any AD objects.

| Part | Meaning |
|---|---|
| `$ChangeDate` | Variable that holds the value |
| `=` | Assigns the value on the right to it |
| `New-Object DateTime(...)` | Creates a date-time object |
| `2022, 02, 28` | Year, month, day: 28 February 2022 |
| `12, 00, 00` | Hour, minute, second: 12:00:00 noon |

This command means: **"Show me every AD object changed after `$ChangeDate`, including deleted ones."**

```powershell
Get-ADObject -Filter 'whenChanged -gt $ChangeDate' -includeDeletedObjects -Server za.tryhackme.com
```

| Part | Meaning |
|---|---|
| `Get-ADObject` | Gets any AD object: user, group, computer, OU, etc. |
| `-Filter '...'` | Returns only objects matching the condition |
| `whenChanged` | Date the object was last modified |
| `-gt` | Greater than, so **after** |
| `$ChangeDate` | 28 February 2022, 12:00 noon |
| `-includeDeletedObjects` | Also includes deleted objects |
| `-Server za.tryhackme.com` | The domain to query |

<img width="1003" height="814" alt="image" src="https://github.com/user-attachments/assets/50d71f34-a314-42fd-afaa-c0fc20e958d8" />

If we wanted to, for example, perform a password spraying attack without locking out accounts, we can use this to enumerate accounts that have a badPwdCount that is greater than 0, to avoid these accounts in our attack:
<img width="1009" height="317" alt="image" src="https://github.com/user-attachments/assets/176b1377-e98a-4b1f-aaf1-46ade8fb43c1" />

### Domains -

- `Get-ADDomian` - to retreive additional info about a specific domain

<img width="1219" height="483" alt="image" src="https://github.com/user-attachments/assets/0ed2ff4e-ded7-4eb3-8f28-dae15cee0234" />

### Altering AD objects -

- `Set-ADAccountPassword` - helps us to chagne the password of AD user.

```powershell
PS C:\> Set-ADAccountPassword -Identity gordon.stevens -Server za.tryhackme.com -OldPassword (ConvertTo-SecureString -AsPlaintext "old" -force) -NewPassword (ConvertTo-SecureString -AsPlainText "new" -Force)
```

### Why use `ConvertTo-SecureString`?

`-OldPassword` and `-NewPassword` only accept a **SecureString**, not normal text. A SecureString keeps the password protected in memory instead of as readable text.

| Part | Meaning |
|---|---|
| `ConvertTo-SecureString` | Turns text into a SecureString |
| `-AsPlainText` | Says the input is ordinary readable text |
| `-Force` | Confirms you accept that risk (Windows PowerShell requires it) |
| `( ... )` | Runs this first, then passes the result to the parameter |

<img width="1737" height="29" alt="image" src="https://github.com/user-attachments/assets/6c957600-a145-4ae1-a12c-af51f613241a" />

In below command we can see that we have just chaned the password of user `tony.holland`.
<img width="753" height="100" alt="image" src="https://github.com/user-attachments/assets/c8ce9e13-2835-4ec0-855b-1d78f2725e70" />

> 1. What is the value of the Title attribute of Beth Nolan (beth.nolan)? - `Senior`
<img width="902" height="84" alt="image" src="https://github.com/user-attachments/assets/c2add259-4083-4f67-aa03-efc7fb9f9bc1" />

> 2. What is the value of the DistinguishedName attribute of Annette Manning (annette.manning)? - `CN=annette.manning,OU=Marketing,OU=People,DC=za,DC=tryhackme,DC=com`
<img width="960" height="96" alt="image" src="https://github.com/user-attachments/assets/3a1bded8-5c6a-4312-b62e-5a57e29db260" />

> 3. When was the Tier 2 Admins group created? - `2/24/2022 10:04:41 PM`
<img width="594" height="68" alt="image" src="https://github.com/user-attachments/assets/845e4643-c8b7-48dd-81a4-a48b398b49e3" />

> 4. What is the value of the SID attribute of the Enterprise Admins group? - `S-1-5-21-3330634377-1326264276-632209373-519`
<img width="732" height="92" alt="image" src="https://github.com/user-attachments/assets/5c01e7e4-347f-44f5-9849-cd62474d59c8" />

> 5. Which container is used to store deleted AD objects? - `CN=Deleted Objects,DC=za,DC=tryhackme,DC=com`
<img width="1212" height="479" alt="image" src="https://github.com/user-attachments/assets/7f45c3c6-e882-458a-a618-48a7575d923f" />

## Enumerating through Bloodhound + Sharphound

- **SharpHound:** the **collector**. Enumerates AD data.
- **BloodHound:** the **GUI**. Displays that data as attack path graphs.

There are three different Sharphound collectors:

1. **Sharphound.ps1** - PowerShell script for running Sharphound. However, the latest release of Sharphound has stopped releasing the Powershell script version. This version is good to use with RATs since the script can be loaded directly into memory, evading on-disk AV scans.
2. **Sharphound.exe** - A Windows executable version for running Sharphound.
3. **AzureHound.ps1** - PowerShell script for running Sharphound for Azure (Microsoft Cloud Computing Services) instances. Bloodhound can ingest data enumerated from Azure to find attack paths related to the configuration of Azure Identity and Access Management.


### Avoiding AV Detection with SharpHound -

- Collector scripts (SharpHound) are often **flagged as malware** by AV, which alerts the blue team.
- A **non-domain-joined** attacker machine helps here.
- Use **`runas`** to run SharpHound with AD credentials, pointed at a Domain Controller, without joining the domain

### Using Sharphound -

```powershell
Sharphound.exe --CollectionMethods <Methods> --Domain za.tryhackme.com --ExcludeDCs
```
Parameters explained:

- **CollectionMethods** - Determines what kind of data Sharphound would collect. The most common options are Default or All. Also, since Sharphound caches information, once the first run has been completed, you can  use the `Session` collection method to retrieve new user sessions to speed up the process.
- **Domain** - Here, we specify the domain we want to enumerate. In some instances, you may want to enumerate a parent or other domain that has trust with your existing domain. You can tell Sharphound which domain should be enumerated by altering this parameter.
- **ExcludeDCs** -This will instruct Sharphound not to touch domain controllers, which reduces the likelihood that the Sharphound run will raise an alert.

<img width="1405" height="239" alt="image" src="https://github.com/user-attachments/assets/319f8867-7aba-45c4-b31d-b9839568c6a6" />

<img width="612" height="103" alt="image" src="https://github.com/user-attachments/assets/c046b91c-6954-4576-b31b-c0d223b1f41c" />


### Using Bloodhound -

1. Starting bloodhound
<img width="812" height="551" alt="image" src="https://github.com/user-attachments/assets/51dfef27-ded6-42c5-9e05-fd7ccc2d9a3a" />
<img width="717" height="320" alt="image" src="https://github.com/user-attachments/assets/bb9544a3-1a36-480b-8728-3ff4471cd5ff" />

2.  Copy the bloodhound.zip file generated by sharphound to the attacker machine. 
<img width="1028" height="210" alt="image" src="https://github.com/user-attachments/assets/c3e4a806-96f9-4fc9-ac8c-c350e75ad5b3" />

3. Upload the zip file to bloodhound.
<img width="1614" height="1079" alt="image" src="https://github.com/user-attachments/assets/346d0a84-2c58-42af-987c-39a2df4b98c0" />

### Attack paths -

<img width="2276" height="1155" alt="image" src="https://github.com/user-attachments/assets/4b683313-b62a-41ad-8261-7f2d64b21c07" />

By pressing the number next to "First Degree Group Membership", we can see that our account is a member of two groups.
<img width="1559" height="724" alt="image" src="https://github.com/user-attachments/assets/92f3502e-a878-4ce1-b74d-e16cd41adc3c" />

Now our Attack path is from current user to Tier1 Admin since it is part of Domain Admins group.

We could do something like the following to exploit this path:

- Use our AD credentials to RDP into THMJMP1.
- Look for a privilege escalation vector on the host that would provide us with Administrative access.
- Using Administrative access, we can use credential harvesting techniques and tools such as Mimikatz.
- Since the T1 Admin has an active session on THMJMP1, our credential harvesting would provide us with the NTLM hash of the associated account.

> 1. What command can be used to execute Sharphound.exe and request that it recovers Session information only from the za.tryhackme.com domain without touching domain controllers? - `Sharphound.exe --CollectionMethods Session --Domain za.tryhackme.com --Exclude DCs`
>
> 2. Apart from the krbtgt account, how many other accounts are potentially kerberoastable? - `4`
>
> <img width="1398" height="994" alt="image" src="https://github.com/user-attachments/assets/17ce8cba-944c-409f-a444-6d41e3339a4d" />
>
> 3. How many machines do members of the Tier 1 Admins group have administrative access to? - `2`
> 
> <img width="2272" height="1134" alt="image" src="https://github.com/user-attachments/assets/f3424cc2-822d-4fc9-82cd-5addd2bf4447" />
> 4. How many users are members of the Tier 2 Admins group? - `15`
> 
> <img width="2293" height="1137" alt="image" src="https://github.com/user-attachments/assets/da15840a-d0b1-4983-bbd2-7dd4ff42bbe3" />

### Additional Enumeration Techniques -

In this network, we covered several techniques that can be used to enumerate AD. This is by no means an exhaustive list. Here is a list of enumeration techniques that also deserve mention:

- **LDAP enumeratio**n - Any valid AD credential pair should be able to bind to a Domain Controller's LDAP interface. This will allow you to write LDAP search queries to enumerate information regarding the AD objects in the domain.
- **PowerView** - PowerView is a recon script part of the PowerSploit project. Although this project is no longer receiving support, scripts such as PowerView can be incredibly useful to perform semi-manual enumeration of AD objects in a pinch.
- **Windows Management Instrumentation (WMI)** - WMI can be used to enumerate information from Windows hosts. It has a provider called "root\directory\ldap" that can be used to interact with AD. We can use this provider and WMI in PowerShell to perform AD enumeration.
