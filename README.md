# Active Directory Red Team & Detection Lab

A hands-on cybersecurity laboratory for building a small Windows enterprise environment and studying the relationship between offensive activity, endpoint telemetry, SIEM collection, and detection.

The lab uses virtual machines to combine Active Directory, Windows endpoints, Kali Linux, Sysmon, Splunk, and Atomic Red Team in an isolated and authorized environment.

> **Lab safety:** Perform all security testing only against systems you own or have explicit permission to test.

## Index

1. [Lab Overview](#lab-overview)
2. [Virtual Machine Setup](#virtual-machine-setup)
3. [Splunk and Endpoint Telemetry](#splunk-and-endpoint-telemetry)
4. [Active Directory](#active-directory)
5. [Controlled Authentication Testing](#controlled-authentication-testing)
6. [Atomic Red Team](#atomic-red-team)
7. [Detection and Investigation](#detection-and-investigation)
8. [Conclusion](#conclusion)

## Lab Overview

The objective is to create a miniature enterprise network in VirtualBox and use it to study both attack simulation and defensive monitoring.

The environment contains a Windows Server acting as the Domain Controller, a Windows client joined to the domain, a Kali Linux testing machine, and an Ubuntu server running Splunk.

The overall workflow is:

```text
Kali Linux
    |
    | Controlled security testing
    v
Windows Endpoint + Sysmon
    |
    | Windows / Sysmon telemetry
    v
Splunk SIEM
    |
    | Investigation and correlation
    v
Detection / Analysis
```

![Network Diagram](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612173657.png)

![Windows 10 Download](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612174656.png)

## Virtual Machine Setup

The lab can be implemented with four virtual machines. Resource requirements can be adjusted according to the host computer.

| System | Purpose |
|---|---|
| Windows Server | Active Directory Domain Controller |
| Windows 10/11 | Domain-joined endpoint |
| Kali Linux | Security testing |
| Ubuntu Server | Splunk server |

VirtualBox provides the virtualization layer. Windows Server and Windows client installation media should be obtained from their respective official sources.

![Windows 10 ISO](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612175117.png)

![Windows 10 ISO Selection](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612175132.png)

![New Virtual Machine](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612175921.png)

![Virtual Machine Hardware Settings](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612181942.png)

### Windows Client

Create the Windows client VM, attach the installation ISO, and complete the operating-system installation. A practical starting configuration is 4 GB RAM, 2 CPUs, and approximately 50 GB of disk space.

![Virtual Machine Hard Disk Settings](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612182128.png)

![Virtual Machine Summary](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612182225.png)

![Kali Linux Download](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612200830.png)

### Kali Linux

A pre-built Kali Linux VirtualBox image can be imported when convenient. After importing the VM, verify its network adapter and connectivity before continuing.

![Kali Linux Import](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612201456.png)

![Kali Linux Ready](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612210809.png)

### Windows Server

Install Windows Server with the Desktop Experience option. This machine will later be configured as the Active Directory Domain Controller.

![Windows Server Download](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612211123.png)

![Windows Server Installation](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612212901.png)

![Windows Server Login](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612214655.png)

### Ubuntu / Splunk Server

Create an Ubuntu Server VM for centralized log collection. A starting point of 8 GB RAM, 4 CPUs, and 100 GB storage provides room for Splunk and its indexed data.

After installation, update the operating system:

```bash
sudo apt-get update && sudo apt-get upgrade -y
```

![Ubuntu Server Download](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612220453.png)

![Ubuntu Installation](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612220749.png)

![Ubuntu Update](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612220921.png)

![Ubuntu Installation Progress](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612221150.png)

## Splunk and Endpoint Telemetry

Create an isolated virtual network so the lab systems can communicate with each other. Assign predictable lab addresses and document them in the repository.

The Splunk server should have a stable address so Windows systems can consistently forward their telemetry.

After installing Splunk Enterprise, configure it to receive data from the Windows Universal Forwarder.

![Ubuntu Login](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612221907.png)

![NAT Network Configuration](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612222916.png)

### Splunk Installation

Install Splunk Enterprise on the Ubuntu server and complete the initial administrator setup. Enable Splunk to start automatically with the operating system.

The Splunk web interface is normally exposed on port `8000`, while the receiving port used by the Universal Forwarder is commonly `9997`.

![VM Network Configuration](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612223110.png)

![Splunk IP Configuration](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/2024-06-12%2023_22_23-Splunk%20%5BRunning%5D%20-%20Oracle%20VM%20VirtualBox.png)

![Splunk IP Verification](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612232726.png)

![Splunk Download](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612233306.png)

![Shared Folder Settings](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612233608.png)

### Splunk Universal Forwarder

Install the Splunk Universal Forwarder on the Windows systems. Configure the forwarder to collect useful Windows Application, Security, System, and Sysmon Operational events.

Use the local configuration directory for custom settings rather than modifying the default configuration files.

![VBox Utils Installation](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612234311.png)

![Shared Folder Name](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612235128.png)

![Shared Folder Contents](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612235306.png)

![Splunk Installation](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612235508.png)

### Endpoint Inputs

A representative `inputs.conf` configuration is:

```ini
[WinEventLog://Application]
index = endpoint
disabled = false

[WinEventLog://Security]
index = endpoint
disabled = false

[WinEventLog://System]
index = endpoint
disabled = false

[WinEventLog://Microsoft-Windows-Sysmon/Operational]
index = endpoint
disabled = false
renderXml = true
source = XmlWinEventLog:Microsoft-Windows-Sysmon/Operational
```

Create the `endpoint` index in Splunk and configure the receiving port before validating ingestion.

### Sysmon

Install Microsoft Sysmon on the Windows endpoint to improve process, network, registry, and other endpoint visibility.

A Sysmon configuration should be selected deliberately for the laboratory and reviewed before deployment. After installation, verify that the Sysmon service is running and that events are appearing in the Operational log.

![Splunk Directory](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240612235839.png)

![Splunk Auto-Start](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240613000726.png)

![Target PC IP](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240613222221.png)

## Active Directory

Install the Active Directory Domain Services role on Windows Server and promote the server to a Domain Controller.

For a dedicated laboratory, a private domain such as `adlab.local` can be used. Create organizational units, test users, and groups that represent a small enterprise structure.

The Windows client can then be joined to the domain. Make sure the client uses the Domain Controller for DNS resolution.

![Splunk Login](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240613222814.png)

![Splunk Universal Forwarder Download](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240613223038.png)

![Universal Forwarder Setup](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240613223230.png)

![Universal Forwarder Configuration](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240613223350.png)

![Universal Forwarder Indexer Configuration](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240613223532.png)

![Sysmon Configuration Download](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240613225424.png)

![Sysmon Extraction](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240613225604.png)

### Domain Structure

A simple structure can look like:

```text
ADLAB.LOCAL
├── IT
│   ├── TestUser01
│   └── TestUser02
├── HR
│   └── TestUser03
└── Security
    └── Analyst
```

Use dedicated test accounts and credentials that exist only inside the lab.

![Sysmon Installation](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240613230040.png)

![Notepad Administrator](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240613230803.png)

## Controlled Authentication Testing

The next stage demonstrates how suspicious authentication activity can generate Windows security telemetry.

Enable Remote Desktop only on the laboratory endpoint if it is required for the exercise. A controlled authentication test can then be performed from the Kali VM against the lab endpoint.

The goal is to observe the resulting events in Splunk rather than to attack an external system.

![Universal Forwarder Inputs Configuration](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240613231550.png)

![Universal Forwarder Service Log On](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240613234026.png)

![Universal Forwarder Service Log On Tab](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240613234336.png)

![Universal Forwarder Service Local System Account](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240613234620.png)

![Splunk Index Creation](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614000612.png)

![Splunk Receiving Port Configuration](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614001007.png)

### Authentication Telemetry

Windows Security Event ID `4625` represents a failed logon, while Event ID `4624` represents a successful logon.

A burst of failed attempts from the same source, followed by a successful authentication, can be investigated as potentially suspicious behavior.

Useful fields include:

```text
Account_Name
EventCode
Logon_Type
Workstation_Name
Source_Network_Address
host
```

## Atomic Red Team

Atomic Red Team provides small, focused tests that emulate behaviors associated with MITRE ATT&CK techniques.

The useful part of the exercise is the complete detection loop:

```text
ATT&CK Technique
      ↓
Atomic Test
      ↓
Windows Activity
      ↓
Sysmon / Security Events
      ↓
Splunk
      ↓
Investigation
```

![Splunk Search Endpoint Index](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614001306.png)

![Splunk Search Results](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614001456.png)

![ADDC01 IP Configuration](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614010045.png)

![Splunk Search Two Hosts](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614013830.png)

![Server Manager Add Roles and Features](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614153028.png)

![Role-based Installation](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614153112.png)

![Server Selection](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614153211.png)

### T1136 — Create Account

Use an appropriate Atomic Red Team test for `T1136` in the isolated endpoint environment. The purpose is to create observable telemetry and determine whether the monitoring stack captures the behavior.

After execution, search the `endpoint` index for the generated account-creation activity and document the relevant events.

### T1059.001 — PowerShell

PowerShell activity can be tested using the `T1059.001` technique. Review process and command-line telemetry generated during the test and determine which events are most useful for detection.

Do not disable endpoint protection broadly just to force a test to run. If a security control blocks a simulation, document the control and use an approved test configuration.

## Detection and Investigation

For every simulation, record the technique, execution time, affected host, user context, event IDs, source information, and relevant Splunk searches.

A useful investigation process is:

1. Establish the time window.
2. Identify the affected host and account.
3. Filter by relevant Event IDs.
4. Correlate source IP / workstation information.
5. Review process and command-line telemetry.
6. Map the behavior to MITRE ATT&CK.
7. Record detection opportunities and recommended mitigations.

### Example Splunk Searches

Basic host visibility:

```spl
index="endpoint"
| stats count by host
```

Failed logon investigation:

```spl
index="endpoint" EventCode=4625
| stats count by Account_Name, host
```

Successful logon investigation:

```spl
index="endpoint" EventCode=4624
| stats count by Account_Name, host
```

PowerShell-focused review:

```spl
index="endpoint" powershell
```

Treat these as starting points and tune searches to the fields produced by the local configuration.

## Evidence and Documentation

The repository should contain evidence produced from the author's own lab, including:

- Network architecture
- VM configuration
- Active Directory structure
- Sysmon deployment
- Splunk ingestion
- Authentication-test results
- Atomic Red Team results
- Relevant event IDs
- Detection searches
- MITRE ATT&CK mappings
- Security recommendations

Never publish real credentials, personal information, production addresses, or sensitive organizational data.

## Security and Ethics

This repository describes an isolated educational environment. Offensive tooling must be restricted to authorized systems.

Do not use the procedures against public websites, university infrastructure, corporate networks, or other systems without explicit authorization.

## Technologies

- Windows Server
- Windows 10/11
- Active Directory Domain Services
- Kali Linux
- Ubuntu Server
- Splunk Enterprise
- Splunk Universal Forwarder
- Microsoft Sysmon
- Atomic Red Team
- MITRE ATT&CK
- Oracle VirtualBox

## Conclusion

This laboratory demonstrates the relationship between Active Directory administration, endpoint telemetry, attack simulation, SIEM collection, and security investigation.

The key learning outcome is to understand both sides of the security workflow: how controlled adversary behavior creates observable evidence and how a defender can use that evidence to identify, investigate, and improve detection coverage.

Future extensions can include additional ATT&CK techniques, more Windows endpoints, dashboards, detection rules, attack-path analysis, and a formal purple-team assessment.

## Additional Lab Evidence

The following original image references are retained for completeness:

![Active Directory Domain Services](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614153350.png)

![Add Features Popup](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614153420.png)

![Installation Progress](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614153523.png)

![Installation Succeeded](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614154000.png)

![Promote Server to Domain Controller](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614154108.png)

![Add New Forest](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614154258.png)

![Domain Controller Options](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614154805.png)

![Active Directory Users and Computers](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614161159.png)

![Built-in Groups](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614162030.png)

![New User](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614162849.png)

![New User](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614163023.png)

![New Organizational Unit](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614163408.png)

![Advanced System Settings](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614165100.png)

![Join Domain](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614165204.png)

![Domain Contact Error](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614165307.png)

![DNS Server Configuration](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614165730.png)

![IP Configuration](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614165811.png)

![Domain Join Credentials](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614165901.png)

![Domain Join Success](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614170041.png)

![Sign In to Domain](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614194551.png)

![Network Configuration](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614210607.png)

![IPv4 Settings](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614210850.png)

![IP Address Confirmation](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614211224.png)

![Ping Test](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614211401.png)

![Wordlist Location](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614214503.png)

![Wordlist Size](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614220542.png)

![Head Command](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614220728.png)

![Passwords File](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614223816.png)

![Advanced System Settings](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614230421.png)

![Remote Settings](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614230644.png)

![Remote Users](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614230747.png)

![Crowbar Help](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614231051.png)

![Crowbar Command](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614233450.png)

![Splunk Search](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614234148.png)

![EventCode 4625](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614234936.png)

![EventCode 4625 Filter](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614235146.png)

![EventCode 4624](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614235634.png)

![EventCode 4624 Search](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614235548.png)

![Expanded Log](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240614235746.png)

![Exclusions](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240615001836.png)

![Add Exclusion](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240615001956.png)

![Atomic Red Team Installation](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240615010509.png)

![Atomics Folder](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240615010745.png)

![T1136 Techniques](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240615010922.png)

![T1136 MITRE ATT&CK](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240615011706.png)

![Invoke-AtomicTest T1136.001](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240615012843.png)

![Splunk Search New Local User](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240615014047.png)

![T1059 Techniques](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240615014521.png)

![Splunk Event](https://raw.githubusercontent.com/uruc/Active-Directory-Lab/main/images/Pasted%20image%2020240615015838.png)
