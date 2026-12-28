# IT Support Lab

Practical Windows desktop support training in an isolated Hyper-V environment.

## Completed work
- Installed Windows 11 Enterprise in a virtual machine with 4 GB RAM and an 80 GB virtual disk.
- Renamed the workstation WIN11-01 and verified the change.
- Created Hyper-V checkpoints and enabled guest services for file transfer.
- Examined System logs in Event Viewer and monitored CPU and memory in Task Manager during application use.
- Applied Windows updates using DISM and update packages.
- Reviewed local user accounts and group membership.
- [Restored a missing test invoice and verified its SHA-256 hash](#backup-and-restore-lab).

## Troubleshooting workflow
Record the symptom and time, reproduce the fault, inspect relevant logs, check resource usage, apply a controlled fix, retest and document the outcome.

## Evidence status
These are summaries of completed training exercises, not production support incidents. Screenshots and detailed incident records are not yet attached.


## Week 9 – Microsoft Defender offline update

On 23 December 2026, Windows Security flagged outdated definitions on an isolated Windows 11 VM. PowerShell showed a signature age of 16 days, last updated 7 December. Antivirus, real-time protection, the antimalware service and tamper protection were enabled. A quick scan on 22 December reported zero detections across 32,977 files.

On 24 December, I used Microsoft's standalone security intelligence package in the VM. I reported a valid digital signature and ran the installer with guidance. I verified the result in PowerShell with `Get-MpComputerStatus | Select-Object AntivirusSignatureVersion, AntivirusSignatureLastUpdated, AntivirusSignatureAge, RealTimeProtectionEnabled`.

| Check | Result after installation |
|---|---|
| Signature version | 1.467.149.0 |
| Last updated | 24 December 2026 01:58:52 |
| Signature age | 0 days |
| Real-time protection | True |

The output verified the signature update. On 24 December at 08:37, I ran a guided quick scan. Defender scanned 16,002 files in 24 seconds and reported zero threats. Windows Security confirmed that security intelligence was up to date. The OneDrive file recovery recommendation and other baseline checks remain open. Total exercise time was not measured. I would schedule regular offline updates and check their age to catch missed updates.

### Account protection review

On 24 December 2026, I reviewed the Microsoft account sign-in recommendation on the isolated domain-joined VM with guidance. The lab uses local and domain accounts, so a personal Microsoft account was unnecessary. Windows Security also reported that Dynamic lock was unavailable during the remote session. This observation applies to that session. No settings were changed as part of the review. Time not measured.

### App and browser control review

24 December 2026. The initial dashboard flagged App & browser control. During guided inspection, the detailed page showed a green tick for reputation-based protection and no visible warning. The cause of the earlier warning remains unknown. The follow-up screenshot showed SmartScreen for Microsoft Edge and phishing protection on. Warnings for malicious apps and sites, password reuse and unsafe password storage were ticked. Automatic collection of website or app content for additional analysis was unticked. Potentially unwanted app blocking was on with both Block apps and Block downloads ticked. The top switch showed On but its heading was cropped. Smart App Control status and cloud connectivity remain unverified.

### Device security baseline

24 December 2026. During a guided review, Windows Security showed green indicators for Core isolation and the security processor, confirmed Secure Boot was on and reported that the VM met enhanced hardware security requirements. Data encryption displayed a Microsoft account sign-in recommendation. I checked the system drive with `manage-bde -status C:`. BitLocker reported Used Space Only Encrypted at 100% with XTS-AES 128, Protection Off and no key protectors found. The drive was unlocked during the Windows session. I ran `Get-Tpm | Select-Object TpmPresent, TpmReady` with guidance. Both values were True. Windows recognised the virtual TPM and reported it ready. BitLocker protection remained off at the last check. I checked `HKLM:\SOFTWARE\Policies\Microsoft\FVE` in PowerShell. The query returned `PathNotFound`, so I could not verify either Active Directory backup setting from the registry. I left the configuration unchanged. The read-only `gpresult /scope computer /r` report showed that Windows last applied computer policy on 24 December 2026 at 10:20:43 from a domain controller. Only Default Domain Policy applied. Local Group Policy was empty. No separate BitLocker policy appeared in either list. I still need to verify the computer object's location and check recovery arrangements before changing protection.

### Workstation policy scope

On 24 December 2026, I used PowerShell with guidance to check where the lab PC was registered. The first directory query failed on the workstation. I checked the hostname, switched to the domain controller and confirmed that Active Directory Web Services, DNS and Active Directory Domain Services were running. A local query found the PC in the default Computers container. I corrected the Group Policy query by using the domain's distinguished name and found one enabled domain link, Default Domain Policy. I created a Workstations organisational unit at the domain root with accidental deletion protection and verified its path. 

The move failed on the workstation because I used `-Server localhost`, which pointed to the workstation itself. With guidance, I opened Active Directory Users and Computers and verified that the PC appeared under Workstations and the Computers container was empty. I still need to verify policy application, recovery backup and the original client query.

I checked the Group Policy Inheritance tab for Workstations in Group Policy Management. It showed only Default Domain Policy, linked at the domain root and enabled. The next check is to compare this with the workstation's own policy report after the move.

On 24 December 2026, I refreshed computer policy with `gpupdate /target:computer`. The update succeeded. I used `gpresult /scope computer /r` to confirm that the workstation applied Default Domain Policy from the domain controller at 12:16:32. This matched the inheritance view. The report omitted the computer's directory path, so I used the earlier Active Directory console check as evidence of its location. No separate BitLocker recovery policy appeared in the applied list.

I created a separate BitLocker recovery GPO with guidance and checked its Scope tab. The domain's Links list was empty. This let me prepare the recovery settings before applying them to workstations. Recovery backup remains unverified.

I selected the operating system drive recovery settings in the policy editor. I chose to store recovery passwords and key packages in Active Directory and to require a successful backup before enabling BitLocker. I verified both selections in the editor. The next checks are to confirm the policy link, its application on the workstation and the recovery record in Active Directory.

I linked the BitLocker recovery GPO to Workstations and checked Group Policy Inheritance. The new policy appeared at precedence 1 and Default Domain Policy at precedence 2. Both were enabled. I still need to check which policies the workstation applied after the link and verify recovery backup separately.

On 24 December 2026, I refreshed computer policy on the Windows 11 workstation. Before the link, only Default Domain Policy appeared in the applied list. After the refresh, `gpresult /scope computer /r` listed both the BitLocker recovery GPO and Default Domain Policy. Windows skipped the empty local policy. This confirmed the workstation applied the new GPO. Drive protection and recovery backup still need separate checks.

After the policy refresh, I ran `Get-BitLockerVolume -MountPoint C:` with guidance. The operating system drive was still 100% encrypted with protection off and an empty key protector list. I paused before enabling protection to check for recovery records in Active Directory.

When the directory query failed on the workstation, I replaced `localhost` with the domain controller's full name. The query still failed. With guidance, I used `Test-NetConnection` to check Active Directory Web Services on TCP port 9389. The workstation resolved the server name and opened a TCP connection. I still need to check the account used by PowerShell and verify the recovery records.

I ran `whoami` in the same PowerShell window and confirmed the session used a local workstation account. My next test is to repeat the directory query with a standard domain account and compare the results.

I repeated the same computer lookup with an explicit credential from `Get-Credential`. The query still returned `ADServerDownException`. The successful TCP test and the failed directory query gave me separate evidence about network access and the application error. The cause remains open.

I checked the supplied username format locally. It matched a lab domain format. That check did not validate the credentials. I paused the workstation query investigation to check recovery records directly on the domain controller.

On the domain controller, I pasted three commands on one line without separators. PowerShell rejected the empty search base. With guidance, I ran the computer lookup separately and confirmed the workstation's distinguished name placed it in the Workstations OU. I can now use that path to count recovery records without displaying passwords.

On 24 December 2026, I ran a guided, read-only search for BitLocker recovery records beneath the workstation account. The search returned a count of zero. My account could see no recovery records even though the workstation had applied the recovery policy. I kept protection off while preparing to create and verify a recovery password backup.

With guidance, I added a recovery password protector to the Windows operating system drive. I checked the volume again and confirmed the protector list changed from empty to RecoveryPassword. The drive remained 100% encrypted with protection off. I still need to verify a current recovery backup before enabling protection.

I added a second recovery password protector and used a type-only PowerShell check to confirm both entries. I learnt that piping the command to `Out-Null` still allowed a warning to display sensitive information. The next steps are to replace the exposed protectors and verify the new backup before enabling protection.

On 24 December 2026, I identified one new recovery protector by comparing the drive's protector IDs before and after creation. I ran the Active Directory backup command and matched the new ID to a recovery record under the workstation account on the domain controller. I still need to confirm that an authorised administrator can read the recovery password before removing the exposed protectors.

I checked the matching record using an administrator account. A guided PowerShell query returned `Readable = True` for the recovery password attribute without displaying the password. This verified that the administrator could read a stored value. A drive recovery test and verification of the final protection status remain outstanding.

The first removal attempt returned an error. I paused and checked the protector types and the saved ID counts in the same PowerShell session. All three recovery protectors were still present. The two original IDs and one replacement ID were available for a guarded retry. The cause of the error remains open.

### Backup and restore lab

**24 December 2026 · Guided Windows 11 exercise · File restore verified**

**Issue and impact.** I simulated a missing invoice by renaming a 16-byte test file to `Invoice.original`. A user opening the usual file path would be unable to access the invoice.

**Backup preparation.** I checked File Explorer and found 18.7 GB free out of 78.9 GB on C: and a DVD drive on D:. I attached a 5 GB dynamically expanding VHDX to the VM's SCSI controller. I identified the blank disk by size before initialising it. Disk 0 held the Windows partitions and measured 79.98 GB. Disk 1 showed 5 GB of unallocated space.

**Investigation.** After initialisation, Disk Management showed a healthy 4.98 GB NTFS partition in the lower pane and both RAW and NTFS entries in the upper pane. I ran `Get-Partition -DiskNumber 1 | Get-Volume` to confirm the destination. It returned one healthy fixed NTFS volume on D: with 4.96 GB free and an operational status of OK.

**Recovery steps**

1. I created `C:\LabSource\Invoice.txt` with test data and copied it to `D:\LabBackup\Invoice.txt`. I compared both files with `Get-FileHash` before simulating the loss.
2. I renamed the original and confirmed that `Test-Path C:\LabSource\Invoice.txt` returned `False`.
3. I ran `Copy-Item D:\LabBackup\Invoice.txt C:\LabSource\` to restore the file from the backup disk.
4. I used `Get-Content` to read the restored invoice and compared its SHA-256 hash with the original.

| Check | Observed result |
|---|---|
| Original path before restore | `False` |
| Restored text | `Test invoice 001` |
| Original, backup and restored SHA-256 | All three matched |

```text
A663058DEEBF12CBD45960A27EE45FB61C4549A030C306F7FE585DF1947FE0BA
```

**Scope.** This exercise tested recovery of one missing file. Both virtual disks share a physical host. To cover host failure, I would keep a separate backup off the host and test restores regularly.

#### Automatic backup with File History

On 24 December 2026, I initially checked Control Panel on the wrong computer. After switching to the workstation, I saw a last copy time of 15:06. The recovery window still showed the first copy in progress. Both File History logs were enabled and empty.

**Issue.** The Previous Versions tab showed no entries for the invoice. A user relying on that tab could not select a copy to restore.

**Investigation.** With guidance, I searched the File History folder on the backup volume. I found nine timestamped copies each of `Invoice.txt` and `Invoice.original`. The cause of the empty list remains open.

**Recovery and verification**

1. I selected the File History copy of `Invoice.txt` dated 24 December 2026 at 18:29:09 UTC.
2. I used PowerShell to copy it to `C:\LabRestoreTest\Invoice.txt`, keeping the working invoice intact.
3. I read the recovered file with `Get-Content` and confirmed it contained `Test invoice 001`.
4. I compared the full SHA-256 from `Get-FileHash` with the original value recorded above. All 64 characters matched.

**Result.** I recovered the selected file directly from the File History backup. In a support role, I would also ask the requester to confirm the invoice contains their latest changes. I would test restores regularly and keep a separate backup off the host.

**Schedule and retention.** I checked File History's advanced settings on 24 December 2026. Windows was configured to save changes every hour and keep saved versions forever. I created a test file in the source folder and a second one on the Desktop. The initial searches returned no matches. I checked the workstation name, matched the account to the backup folder and verified the first source file still existed. A fresh search found three timestamped copies from the source folder. All three timestamps preceded creation of the Desktop test file, which the search did not find. I still need to check whether the scheduled backup captured a new file without manual intervention.

**Follow-up test.** I copied the same 19-byte test file from the Desktop into the folder where File History had previously saved the invoice. A recursive search of the backup destination returned no match for the new filename. I left the backup data intact while investigating the drive and File History service. The cause remains open.

I ran `Get-Volume` and confirmed the NTFS backup volume was healthy with 4.94 GB free out of 4.98 GB. `Get-Service fhsvc` showed the File History service running with automatic startup. I compared the last maintenance task run on 22 December with the latest File History entries on 24 December. The backup drive showed new files two days after the recorded maintenance run. I still need to verify that the backup captured the test file and identify what triggered the copy.

### Remote support lab

I checked the target workstation before attempting a remote connection. I confirmed that Remote Desktop was on, used `hostname` to identify the workstation and checked the active network profile with `Get-NetConnectionProfile`. Windows reported `DomainAuthenticated`. I reported a successful TCP connectivity test on port 3389 from the lab server. During the guided exercise, I initially signed in as Administrator. I then reported a successful sign-in with a different lab account after reviewing how to choose a user in Remote Desktop Connection. I used `net view` in the remote session to check the file server's shared resources. The output showed drive letters for both the Finance and HR shares. I then ran `dir F:\` and listed two text files in the Finance share's root folder. This confirmed that the current session could list the folder. The affected user's access and the application shortcut target still need separate checks.

#### Guided role-play · Copied shortcut on a replacement PC

In a simulated support call, a finance user reported that an application shortcut failed on a replacement PC. I identified that the shortcut still used the old drive letter. I suggested opening the application directly through its network path in File Explorer. With guidance, I learnt how to check the old mapping in the affected user's session and reconnect the shared folder under the expected letter. To verify the fix, I would ask the user to open the original shortcut and confirm they could reach the payment screen.

**Ticket writing.** I drafted a GLPI solution for the simulated call. With feedback, I separated the check for the executable from the drive mapping change and recorded how the user confirmed access to the payment screen.

#### Mapping a network drive in File Explorer

On 27 December 2026, I used the Map network drive wizard in a guided Windows 11 exercise. I verified in This PC that the company policies share appeared as P: alongside the existing Finance and HR drives. I opened P: in the same session and saw a policy text file in the folder listing. This confirmed that the session could list the folder. I then opened the text file and confirmed I could read it. This separate check verified read access to that file. I left write access untested.

**Cleanup.** I checked Network locations in This PC after the exercise. The temporary P: mapping was gone. Finance (F:) and HR (G:) were still listed, so the original drive letters were intact.

#### Identifying a Remote Desktop session

I needed to distinguish the computer running my commands from the computer I connected from. With guidance, I checked `%COMPUTERNAME%`, `%SESSIONNAME%` and `%CLIENTNAME%` in the same Command Prompt. The workstation reported an RDP session and identified the lab server as its client. This helped me check which computer would receive a change before carrying out support work.

**Checking VM state.** When a remote window closed, I wanted to know whether the workstation had shut down. I checked Hyper-V Manager and saw that the VM was running. To check whether the user is still signed in, I would check the Windows session separately.

**Disconnecting a support session.** In a guided exercise, I chose to disconnect so a user could return to an open spreadsheet after lunch. I used `tsdiscon` in the workstation session and confirmed the remote connection closed. I ran a remote session query from the lab server to check whether the user remained signed in. Windows returned RPC error 1722 before it listed any sessions. I checked the workstation name and TCP port 135 with `Test-NetConnection`. The name resolved and the RPC endpoint mapper port accepted the connection. This narrowed the investigation. The first PowerShell Direct command failed because I ran it on the server VM. I checked the machine name, switched to the physical Hyper-V host and used `Get-VM` to confirm the workstation VM was running. I then ran `quser` inside the workstation using PowerShell Direct. The user's session showed `Disc`, which verified that the user remained signed in after disconnecting. The cause of the remote RPC error remains open.

**Lesson from a follow-up check.** A later `quser` lookup found no matching user. I ran `hostname` and `whoami` with guidance and found that I had queried the physical host. I recorded the workstation reconnection as unverified. I now check the target computer and account before interpreting a session result.

### Week 9 knowledge check

I answered five guided support scenarios covering remote sessions, shared drives, invoice recovery, BitLocker and Defender. I identified the risk of leaving drive protection off and chose to update stale security definitions. My review points are to identify the machine I queried, test the original shortcut after remapping, check which edits a backup contains and verify the signature date after an update.

**Invoice recovery practice.** In a guided scenario, I explained why a backup taken before an invoice edit would miss the change. I suggested checking File History or version history. My next practice point is to use timestamps to select a candidate copy and ask the user to confirm the amount in the recovered invoice before replacing the working file.

#### Checking invoice versions in File History

On 27 December 2026, I created a fictional £100 invoice and checked the amount with `Get-Content`. The File History window still showed 24 December. I searched the backup drive with `Get-ChildItem` and found two copies dated 27 December at 17:25:42 and 17:25:51 UTC. I edited the working invoice to £125 and used `Get-Content` to confirm the edit. Both earlier copies still showed £100. A fresh search with `Get-ChildItem` and `Select-String` showed the £125 edit in the copy timestamped 17:32:21 UTC. This gave me two distinct invoice amounts across three saved copies. I chose the £125 version for a separate restore test.

**Content check.** I opened the test invoice in Notepad and saw `Invoice 002 - GBP 125.00`. Two tabs had the same filename. Because the two tabs had the same name, I checked the full paths and SHA-256 hashes in PowerShell.

**Recovery result.** I restored the 17:32:21 UTC version from the File History drive to `C:\LabRestoreTest\Invoice-002.txt` so I could test recovery without replacing the working file. `Get-FileHash` returned the same SHA-256 value for the selected backup and the restored file. The amount check helped me choose the right version. The hash comparison verified the copy. 

**Schedule check.** On 27 December I checked Advanced Settings. File History was set to save copies every 15 minutes and keep versions forever. I created `Auto15.txt` at 17:41 on 27 December. The first backup filename showed 17:47:25 UTC. The next morning I tried to create the same file again. PowerShell reported that it already existed, so I kept the original and searched the backup drive.

I found seven timestamped copies across two days. The five intervals within the two groups of copies ranged from 15 minutes 4 seconds to 15 minutes 5 seconds. This matches the configured interval during the observed periods. The file listing leaves the overnight gap and the trigger for each run unexplained.

**Comparing backup contents.** I used PowerShell to group seven timestamped copies of `Auto15.txt` by their SHA-256 hashes. All seven shared one hash, so the saved copies contained one distinct set of bytes. I used timestamps to check the spacing between copies and hashes to check whether their contents differed. The comparison leaves the reason for repeated copies open.
