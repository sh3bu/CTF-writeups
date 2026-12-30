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
