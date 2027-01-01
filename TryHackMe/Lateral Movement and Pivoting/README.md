## Network Diagram 

<img width="1200" height="626" alt="image" src="https://github.com/user-attachments/assets/e2c68c47-b46d-4243-afac-1bcb31b1d602" />

## Task 1 - Introduction

In this room, we will look at lateral movement, a group of techniques used by attackers to move around the network while creating as few alerts as possible.

We can get the credentials simulating that we have breached the AD - http://distributer.za.tryhackme.com/creds . It provides access to SSH & RDP.

## Task 2 - Moving through the Network

Lateral movement = techniques to move across a network after initial access, to reach goals, bypass restrictions, add footholds, and evade detection

<img width="609" height="251" alt="image" src="https://github.com/user-attachments/assets/fb5b9137-2d0a-4820-8bc6-efef0f27c367" />

Lateral movement might need to be used to circumvent firewall restrictions, it is also helpful in evading detection. In our example, even if the Marketing workstation had direct access to the code repository, it is probably desirable to connect through the developer's PC. This behaviour would be less suspicious from the standpoint of a blue team analyst checking login audit logs.

### Attacker's perspective -

- There are several ways in which an attacker can move laterally. The simplest way would be to use standard administrative protocols like `WinRM, RDP, VNC or SSH` to connect to other machines around the network.
- While a user from IT connecting to the web server via RDP might be usual and go under the radar, care must be taken not to attempt suspicious connections (e.g. why is the local admin user connecting to the DEV-001-PC from the Marketing-PC?).

### Administrators and UAC -

While performing most of the lateral movement techniques introduced throughout the room, we will mainly use administrator credentials. While one might expect that every single administrator account would serve the same purpose, a distinction has to be made between two types of administrators:

1. **Local accounts part of the local Administrators group**
2. **Domain accounts part of the local Administrators group**

**UAC remote restriction filters the token of any local admin account connecting remotely (RPC/SMB/WinRM)**, blocking privileged actions — except the built-in default Administrator (RID 500), which always gets a full token remotely, and except RDP, which always gives a full token to any local admin since it's interactive.

| | Local Administrator(s) | Default Administrator |
|---|---|---|
| What it is | Any local account you (or someone) added to the local Administrators group | The built-in account created automatically when Windows is installed (SID ends in `-500`) |
| Remote admin actions (SMB/RPC/WinRM) | Blocked — gets filtered token | Allowed — gets full token, UAC remote restriction doesn't apply to it |
| Why | Subject to `LocalAccountTokenFilterPolicy` | Explicitly exempted from that policy by Windows |

## Task 3 - Spawning Process Remotely 

This task will look at the available methods an attacker has to spawn a process remotely, allowing them to run commands on machines where they have valid credentials.

### Psexec -

- **Ports: 445/TCP (SMB)**
- **Required Group Memberships: Administrators**

#### The way psexec works is as follows -

1. Connect to Admin$ share and upload a service binary. Psexec uses psexesvc.exe as the name.
2. Connect to the service control manager to create and run a service named PSEXESVC and associate the service binary with C:\Windows\psexesvc.exe.
3. Create some named pipes to handle stdin/stdout/stderr.


<img width="719" height="429" alt="image" src="https://github.com/user-attachments/assets/9990600e-9803-4e2d-a094-649441606d73" />

To run psexec, we only need to supply the required administrator credentials for the remote host and the command we want to run.

```powershell
psexec64.exe \\MACHINE_IP -u Administrator -p Mypass123 -i cmd.exe
```

### Remote Process Creation Using WinRM -

1. **Ports: 5985/TCP (WinRM HTTP) or 5986/TCP (WinRM HTTPS)**
2. **Required Group Memberships: Remote Management Users**

#### From CMD -
To connect to a remote Powershell session from the _command line_, we can use the following command:

```powershell
winrs.exe -u:Administrator -p:Mypass123 -r:target cmd
```

#### From Powershell -

We can achieve the same from Powershell, but to pass different credentials, we will need to create a PSCredential object:

```powershell
$username = 'Administrator';
$password = 'Mypass123';
$securePassword = ConvertTo-SecureString $password -AsPlainText -Force; 
$credential = New-Object System.Management.Automation.PSCredential $username, $securePassword;
```

Once we have our PSCredential object, we can create an interactive session using the Enter-PSSession cmdlet:

```powershell
Enter-PSSession -Computername TARGET -Credential $credential
```

Powershell also includes the Invoke-Command cmdlet, which runs ScriptBlocks remotely via WinRM. Credentials must be passed through a PSCredential object as well:

```powershell
Invoke-Command -Computername TARGET -Credential $credential -ScriptBlock {whoami}
```
