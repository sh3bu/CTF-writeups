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
- Bloodhound.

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
