# Windows Digital Forensics and Incident Response

[**Avilash Bhowmik**](https://github.com/7Avi7)

Personal Windows forensics lab · VMware Workstation · FTK Imager · WinDbg · Autopsy · Event Log Explorer

I built an evidence-focused Windows 10 Pro laboratory to practise disk acquisition, memory examination, file recovery and Windows Security log analysis. The screenshots below follow the original report sequence. Every capture is shown directly with an English explanation of the action and the evidence visible in that step.

**Use scope**. This is an educational lab record. Examine only systems and data that you own or have explicit permission to analyse.

## Project scope

| Investigation stage | Main question | Evidence produced |
| --- | --- | --- |
| Disk acquisition | Can the source disk be acquired and verified? | E01 image, SHA-1 comparison and bad-block review |
| Memory examination | Which applications and sessions are visible in saved memory? | WinDbg process and time checks |
| Disk image analysis | What browser and device artefacts are present? | Autopsy case, Web History export and USB records |
| Deleted file recovery | Can a permanently deleted image be located and extracted? | Deleted entry, recovered PNG and display check |
| Security log analysis | What do privilege, logon and failed-authentication records show? | Event IDs 4672, 4624 and 4625 with process context |

## Results at a glance

| Finding | Evidence-based result |
| --- | --- |
| Acquisition integrity | Matching SHA-1 values and no bad blocks reported by FTK Imager |
| Memory | Notepad, Paint and Calculator identified in the reviewed captures |
| Browser activity | 33 Web History records exported to CSV |
| USB artefacts | Six records in USB Device Attached, including hubs and VMware virtual mice |
| Deleted image | AviTest.png recovered from a separate VHD and opened at 1,064 × 979 pixels |
| Authentication review | One failed password request and a later successful logon separated by 92 seconds |

## Tools and evidence handling

- [FTK Imager](https://www.exterro.com/ftk-product-downloads) for physical-drive acquisition, E01 creation and verification
- [WinDbg](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/) for saved-memory inspection
- [Autopsy](https://www.autopsy.com/) for disk-image ingest, data artefacts and deleted-file recovery
- [Event Log Explorer](https://eventlogxp.com/) for Windows Security log filtering and event-property review

The report records the source and destination choices, the virtual-machine context, time-zone selections and the limits of each conclusion. A forensic conclusion should always be tied to the original evidence, its hash or acquisition record, and the time range examined.

## Contents

- [01 Disk acquisition and verification](#01-disk-acquisition-and-verification)
- [02 Memory examination in WinDbg](#02-memory-examination-in-windbg)
- [03 Disk image analysis in Autopsy](#03-disk-image-analysis-in-autopsy)
- [04 Deleted image recovery](#04-deleted-image-recovery)
- [05 Windows Security log analysis](#05-windows-security-log-analysis)

## 01 Disk acquisition and verification

I created a forensic image of the Windows system disk in E01 format, kept the destination separate from the source, and verified the finished image independently.

Result. FTK Imager recorded matching computed, stored and report SHA-1 values and reported no bad blocks for the completed E01 set.

**Figure 01 · Starting a disk acquisition**  
I opened the File menu in Exterro FTK Imager and selected Create Disk Image to begin the acquisition. The title bar records version 8.3.1.6. I used the acquisition wizard to choose the device to copy and to specify where FTK Imager would store the image.

![Figure 01 · Starting a disk acquisition](./dfir-screenshots/01-starting-a-disk-acquisition.png)

**Figure 02 · Whole-disk capture**  
I selected Physical Drive and clicked Next to include the full disk in the scope of the examination.

![Figure 02 · Whole-disk capture](./dfir-screenshots/02-whole-disk-capture.png)

**Figure 03 · The VMware source disk**  
I checked the model and capacity in the drive list before selecting the Windows virtual machine’s disk as the source.

![Figure 03 · The VMware source disk](./dfir-screenshots/03-the-vmware-source-disk.png)

**Figure 04 · Adding an image destination**  
I confirmed PHYSICALDRIVE0 in the Image Source field and chose Add to configure the output.

![Figure 04 · Adding an image destination](./dfir-screenshots/04-adding-an-image-destination.png)

**Figure 05 · The E01 image format**  
I selected E01 as the destination image type and continued to the evidence information screen.

![Figure 05 · The E01 image format](./dfir-screenshots/05-the-e01-image-format.png)

**Figure 06 · Case and evidence fields**  
I reviewed the Evidence Item Information form and continued without entering case details.

![Figure 06 · Case and evidence fields](./dfir-screenshots/06-case-and-evidence-fields.png)

**Figure 07 · Locating the evidence folder**  
I opened DFIR_Evidence in File Explorer to check where I would save the disk image.

![Figure 07 · Locating the evidence folder](./dfir-screenshots/07-locating-the-evidence-folder.png)

**Figure 08 · Selecting the output directory**  
I expanded DFIR_Evidence in the folder browser, selected Disk Images and confirmed the choice with OK.

![Figure 08 · Selecting the output directory](./dfir-screenshots/08-selecting-the-output-directory.png)

**Figure 09 · Image name and storage settings**  
I entered test as the base filename and reviewed the storage options before finishing the destination setup.

![Figure 09 · Image name and storage settings](./dfir-screenshots/09-image-name-and-storage-settings.png)

**Figure 10 · Final acquisition settings**  
I checked the source and destination together and clicked Start to acquire the disk in E01 format.

![Figure 10 · Final acquisition settings](./dfir-screenshots/10-final-acquisition-settings.png)

**Figure 11 · Acquisition in progress**  
I monitored the progress window to confirm that FTK Imager was writing to the intended destination.

![Figure 11 · Acquisition in progress](./dfir-screenshots/11-acquisition-in-progress.png)

**Figure 12 · Image creation completed**  
I checked the completion message and opened Image Summary to review the record of the acquisition.

![Figure 12 · Image creation completed](./dfir-screenshots/12-image-creation-completed.png)

**Figure 13 · Acquisition environment**  
I examined the top of the image summary to document the software and system used for the acquisition. The summary records FTK Imager 8.3.1.6, Windows 10 Pro and 8 GB of installed RAM. It also identifies the source as a physical drive within the virtual machine.

![Figure 13 · Acquisition environment](./dfir-screenshots/13-acquisition-environment.png)

**Figure 14 · Disk geometry and hash values**  
I scrolled to the physical drive information and computed hashes to establish a reference for verification. The VMware disk contains 209,715,200 sectors of 512 bytes each, equivalent to 100 GiB. FTK Imager records both MD5 and SHA-1 values for the acquisition.

![Figure 14 · Disk geometry and hash values](./dfir-screenshots/14-disk-geometry-and-hash-values.png)

**Figure 15 · Acquisition times and image segments**  
I checked the start and finish times and identified each file that belonged to the completed image. Acquisition ran from 00:38:16 to 00:45:18 UTC on 17 December 2026. The segment list names both test.E01 and test.E02, so the two files belong together.

![Figure 15 · Acquisition times and image segments](./dfir-screenshots/15-acquisition-times-and-image-segments.png)

**Figure 16 · Reopening the saved acquisition**  
I returned to the File menu and chose Add Evidence Item to examine the saved disk image.

![Figure 16 · Reopening the saved acquisition](./dfir-screenshots/16-reopening-the-saved-acquisition.png)

**Figure 17 · An image file as evidence**  
I chose Image File as the source and clicked Next to locate the saved acquisition.

![Figure 17 · An image file as evidence](./dfir-screenshots/17-an-image-file-as-evidence.png)

**Figure 18 · Opening the first segment**  
I selected test.E01 in the Disk Images folder and clicked Finish to load the evidence set.

![Figure 18 · Opening the first segment](./dfir-screenshots/18-opening-the-first-segment.png)

**Figure 19 · Inspecting the first disk sectors**  
I checked the Evidence Tree and examined the opening bytes of the loaded image in the hexadecimal viewer. The tree lists test.E01. At offset 0x200, the text column shows “EFI PART”, a signature consistent with a GUID Partition Table header.

![Figure 19 · Inspecting the first disk sectors](./dfir-screenshots/19-inspecting-the-first-disk-sectors.png)

**Figure 20 · The verification target**  
I selected test.E01 at the top of the Evidence Tree to target the complete image for verification.

![Figure 20 · The verification target](./dfir-screenshots/20-the-verification-target.png)

**Figure 21 · Launching manual verification**  
I opened File and chose Verify Drive/Image to check the integrity of the selected evidence set.

![Figure 21 · Launching manual verification](./dfir-screenshots/21-launching-manual-verification.png)

**Figure 22 · Verification in progress**  
I monitored the amount of data processed to confirm that verification was running against test.E01.

![Figure 22 · Verification in progress](./dfir-screenshots/22-verification-in-progress.png)

**Figure 23 · Matching hashes and block checks**  
I compared the SHA-1 results and reviewed the Bad Blocks List to assess the integrity of the saved image. The computed, stored and report SHA-1 values agree. FTK Imager also reported no bad blocks in the image.

![Figure 23 · Matching hashes and block checks](./dfir-screenshots/23-matching-hashes-and-block-checks.png)

[Back to contents](#contents)

## 02 Memory examination in WinDbg

I opened two saved Windows memory captures and used WinDbg commands to identify the operating-system context and review application processes present at capture time.

Result. The captures contained Notepad, Paint and Calculator records in the same Windows session. The timestamps describe the dumps I examined.

**Figure 24 · The 16 December memory dump**  
I opened the 16 December dump in WinDbg to check the operating system build and the extent of the memory capture. WinDbg identified Windows 10 x64 build 19045 and reported that the full address space was available. It also flagged a problem loading the DumpIt.sys driver image.

![Figure 24 · The 16 December memory dump](./dfir-screenshots/24-the-16-december-memory-dump.png)

**Figure 25 · Selecting the second memory dump · supplementary capture**  
I chose Open dump file in WinDbg and selected the desktop file ending in 20261217-013518.dmp. The title bar still shows the earlier dump ending in 20261216-234634.dmp. The new path identifies which capture I used for the following process queries. I kept the architecture setting on Autodetect.

![Figure 25 · Selecting the second memory dump · supplementary capture](./dfir-screenshots/25-selecting-the-second-memory-dump-supplementary.png)

**Figure 26 · Notepad in the second capture**  
I used .time and !process 0 0 notepad.exe to check when the second dump was captured and whether it contained Notepad. WinDbg reported 01:35:25 UTC on 17 December 2026. The record places Notepad in session 1 with process ID 0x06b0, parent ID 0x1358 and 248 handles.

![Figure 26 · Notepad in the second capture](./dfir-screenshots/26-notepad-in-the-second-capture.png)

**Figure 27 · Paint’s parent process**  
I ran !process 0 0 mspaint.exe to compare the Paint process with the Notepad record directly above it. Paint had process ID 0x24f0 and 305 handles. Both applications appeared in session 1 and listed 0x1358 as their parent process ID.

![Figure 27 · Paint’s parent process](./dfir-screenshots/27-paint-s-parent-process.png)

**Figure 28 · Calculator in the process list**  
I searched the output of !process 0 0 for ‘Calculator’ to find its executable name and process details. The search returned one match for CalculatorApp.exe, process 0x22e4 in session 1. Its parent ID, 0x0b1c, differed from the parent recorded for Paint and Notepad.

![Figure 28 · Calculator in the process list](./dfir-screenshots/28-calculator-in-the-process-list.png)

[Back to contents](#contents)

## 03 Disk image analysis in Autopsy

I created an Autopsy case for the acquired image, configured ingest modules, then reviewed browser activity and registry-backed USB artefacts.

Result. Autopsy returned 33 browser-history records and six USB-device records. The USB category included hubs and VMware virtual mice, so the count does not prove six USB drives or a file transfer.

**Figure 29 · A new Autopsy case**  
I launched Autopsy 4.23.1 and selected New Case to organise the examination of the disk image. The welcome screen offered New Case and Open Case. I started a dedicated case so that the disk image reference, extracted artefacts and analysis results would stay together.

![Figure 29 · A new Autopsy case](./dfir-screenshots/29-a-new-autopsy-case.png)

**Figure 30 · Case name and directory warning**  
I named the single-user case Test and chose the Desktop as the base directory for storing the case files. Autopsy previewed C:\Users\Avi\Desktop\Test and flagged the base directory as invalid. The later screens show the case open, although the intervening steps are undocumented.

![Figure 30 · Case name and directory warning](./dfir-screenshots/30-case-name-and-directory-warning.png)

**Figure 31 · Optional case and examiner details**  
I reviewed the optional information page and selected Finish to complete the setup of the lab case. The case number and examiner fields were blank, and the organisation remained ‘Not Specified’. The case name Test therefore served as the main identifier in Autopsy.

![Figure 31 · Optional case and examiner details](./dfir-screenshots/31-optional-case-and-examiner-details.png)

**Figure 32 · The case text index**  
I waited for Autopsy to open the text index before adding the disk image to the new case. The progress window names the Solr Keyword Search Service. Once built, the index allows an examiner to search text extracted from files across the case.

![Figure 32 · The case text index](./dfir-screenshots/32-the-case-text-index.png)

**Figure 33 · Automatic host naming**  
I kept the automatic naming option in Add Data Source so Autopsy would group the evidence under a new host. The selected option derives the host label from the data source name. This explains why the case tree later lists the image under test.E01_1 Host.

![Figure 33 · Automatic host naming](./dfir-screenshots/33-automatic-host-naming.png)

**Figure 34 · Disk image as the evidence source**  
I chose Disk Image or VM File to load the E01 acquisition from the evidence drive. This choice preserves the disk layout for examination. It allowed me to inspect both the allocated partitions and the unallocated regions shown in Figure 39.

![Figure 34 · Disk image as the evidence source](./dfir-screenshots/34-disk-image-as-the-evidence-source.png)

**Figure 35 · Image path and time zone**  
I selected E:\Disk Images\test.E01 and checked the time zone and sector size settings before configuring the analysis. The wizard showed Europe/London and automatic sector size detection. The optional hash fields were empty, so this screen provides no record of a hash comparison.

![Figure 35 · Image path and time zone](./dfir-screenshots/35-image-path-and-time-zone.png)

**Figure 36 · Ingest modules and keyword lists**  
I configured Autopsy to examine files, directories and unallocated space, then checked the keyword lists for the search. The selected lists covered phone numbers, IP addresses and email addresses. Solr indexing was enabled and optical character recognition was off, limiting searches for text embedded in images.

![Figure 36 · Ingest modules and keyword lists](./dfir-screenshots/36-ingest-modules-and-keyword-lists.png)

**Figure 37 · Registration of the disk image**  
I started the import and monitored the progress window to see when Autopsy would begin analysing files.

![Figure 37 · Registration of the disk image](./dfir-screenshots/37-registration-of-the-disk-image.png)

**Figure 38 · Revised ingest settings · supplementary capture**  
I reopened Run Ingest Modules for test.E01 and compared the selection with the first configuration. Keyword Search and Cyber Triage Malware Scanner are clear here. Picture Analyzer and PhotoRec Carver remain selected. The screen records which modules I requested, without confirming that every module finished.

![Figure 38 · Revised ingest settings · supplementary capture](./dfir-screenshots/38-revised-ingest-settings-supplementary.png)

**Figure 39 · Disk partitions and unallocated regions**  
I selected test.E01 in the case tree to identify the main data partition and check how Autopsy classified the remaining space. Autopsy listed three unallocated regions and four allocated partitions. The largest partition, vol6, began at sector 239,616 and contained 208,351,646 sectors.

![Figure 39 · Disk partitions and unallocated regions](./dfir-screenshots/39-disk-partitions-and-unallocated-regions.png)

**Figure 40 · Web history and access times**  
I opened Web History under Data Artifacts to trace browser activity using URLs, page titles and access times. The table contains 33 records. Visits to FTK Imager pages on Software Informer and Exterro on 16 December 2026 gave me a sequence of browser activity to compare with the download history.

![Figure 40 · Web history and access times](./dfir-screenshots/40-web-history-and-access-times.png)

**Figure 41 · Web history export to CSV**  
I chose Save Table as CSV to prepare a copy of the web history for review in Excel. The Save dialogue shows Web_History.csv on the Desktop. This export made the 33 browser records available for spreadsheet analysis while keeping the source image separate.

![Figure 41 · Web history export to CSV](./dfir-screenshots/41-web-history-export-to-csv.png)

**Figure 42 · Exported browser records in Excel**  
I opened Web_History.csv in Excel to check that the exported records retained their source and browser details. The Web_History worksheet showed URLs, domains and page titles alongside the Username and Data Source columns. The visible rows linked the Default profile to test.E01.

![Figure 42 · Exported browser records in Excel](./dfir-screenshots/42-exported-browser-records-in-excel.png)

**Figure 43 · USB device records in the SYSTEM hive**  
I opened USB Device Attached and traced the selected ROOT_HUB entry to the SYSTEM registry hive in the disk image. Autopsy listed three root hubs and three VMware Virtual Mouse entries, all dated 17 December 2026 at 00:29:09 GMT. None of the six records identified a USB storage device.

![Figure 43 · USB device records in the SYSTEM hive](./dfir-screenshots/43-usb-device-records-in-the-system-hive.png)

[Back to contents](#contents)

## 04 Deleted image recovery

I created a separate 1 GB virtual disk, recorded a reference hash for AviTest.png, deleted the file, detached the disk and used Autopsy to recover and inspect the deleted entry.

Result. Autopsy found AviTest.png under Deleted Files and extracted a copy that opened in Windows Photos at 1,064 × 979 pixels. A second hash of the extracted copy would strengthen exact-match verification.

**Figure 44 · A separate disk for the deletion test · supplementary capture**  
I checked Disk Management to distinguish the new 1 GB Disk 2 from the Windows and DFIR_Evidence disks. Disk 2 is marked Unknown and Not Initialized. The space is unallocated and New Simple Volume is greyed out. Figure 47 shows the same disk after I prepared it as the Recovery_Test volume.

![Figure 44 · A separate disk for the deletion test · supplementary capture](./dfir-screenshots/44-a-separate-disk-for-the-deletion-test-supplementary.png)

**Figure 45 · The original PNG’s SHA-256 hash**  
I ran Get-FileHash in PowerShell to record a reference value for T:\AviTest.png before deleting it. PowerShell displayed the full path alongside the 64-character SHA-256 digest. This gave me a reference for checking the contents of the extracted copy.

![Figure 45 · The original PNG’s SHA-256 hash](./dfir-screenshots/45-the-original-png-s-sha-256-hash.png)

**Figure 46 · Permanent deletion of AviTest.png**  
I selected AviTest.png on Recovery_Test (T:) and requested permanent deletion to test whether Autopsy could recover the image. The confirmation prompt identifies a 607 KB PNG measuring 1,064 × 979 pixels. Its thumbnail shows a planet against a yellow background, providing a visual reference for recovery.

![Figure 46 · Permanent deletion of AviTest.png](./dfir-screenshots/46-permanent-deletion-of-avitest-png.png)

**Figure 47 · The Recovery_Test volume**  
I opened the Disk 2 context menu in Disk Management to locate the Detach VHD command.

![Figure 47 · The Recovery_Test volume](./dfir-screenshots/47-the-recovery-test-volume.png)

**Figure 48 · The path of the detached disk**  
I checked the path in the Detach Virtual Hard Disk dialogue before confirming which disk to disconnect.

![Figure 48 · The path of the detached disk](./dfir-screenshots/48-the-path-of-the-detached-disk.png)

**Figure 49 · Autopsy on the lab desktop**  
I opened Autopsy from the Windows desktop to examine the detached virtual disk.

![Figure 49 · Autopsy on the lab desktop](./dfir-screenshots/49-autopsy-on-the-lab-desktop.png)

**Figure 50 · A dedicated recovery case**  
I chose New Case on the Autopsy welcome screen to keep the PNG recovery exercise separate. The earlier Test case contains the full Windows acquisition. With a separate case for PNG_Test.vhd, I could trace each recovery result directly to the test disk.

![Figure 50 · A dedicated recovery case](./dfir-screenshots/50-a-dedicated-recovery-case.png)

**Figure 51 · Case name and output directory**  
I named the single-user case Deleted_PNG_Recovery and set C:\AutopsyCases as the base directory for its results. Autopsy asked to create the missing directory. Storing the case on drive C keeps case data separate from the contents of the test disk.

![Figure 51 · Case name and output directory](./dfir-screenshots/51-case-name-and-output-directory.png)

**Figure 52 · A host name for the test disk**  
I kept the option to generate a host name automatically from the data source name. The existing host list was empty. The generated label later appeared as PNG_Test.vhd_1 Host, linking the case tree to the file I selected.

![Figure 52 · A host name for the test disk](./dfir-screenshots/52-a-host-name-for-the-test-disk.png)

**Figure 53 · The virtual disk source type**  
I selected Disk Image or VM File so that Autopsy could examine the contents of the detached VHD. This choice gives Autopsy access to the file system and unallocated space, both relevant when looking for traces of a deleted file.

![Figure 53 · The virtual disk source type](./dfir-screenshots/53-the-virtual-disk-source-type.png)

**Figure 54 · The VHD path and time zone**  
I selected C:\Users\Avi\Desktop\PNG_Test.vhd, retained the Europe/London time zone and left sector size on Auto Detect. I left the optional image hash fields blank. The earlier SHA-256 value belongs to AviTest.png, a single file within the virtual disk.

![Figure 54 · The VHD path and time zone](./dfir-screenshots/54-the-vhd-path-and-time-zone.png)

**Figure 55 · Image analysis and file carving**  
I enabled File Type Identification, Picture Analyzer and PhotoRec Carver to examine files, directories and unallocated space. I left Keep corrupted files and Focus on certain file types unchecked. This allowed PhotoRec to look for all supported types in unallocated space and discard files it considered corrupt.

![Figure 55 · Image analysis and file carving](./dfir-screenshots/55-image-analysis-and-file-carving.png)

**Figure 56 · Import status**  
I checked the final wizard message to confirm that Autopsy had added the data source to its local database. Autopsy reported that file analysis was still in progress. The Finish button closed the setup wizard while the selected modules continued processing the source.

![Figure 56 · Import status](./dfir-screenshots/56-import-status.png)

**Figure 57 · The recovery case and its host**  
I checked the Data Sources listing in Deleted_PNG_Recovery to verify that the expected virtual disk appeared. The listing contains one host named PNG_Test.vhd_1 Host. The Deleted Files branch under File Views provides the next place to inspect the results.

![Figure 57 · The recovery case and its host](./dfir-screenshots/57-the-recovery-case-and-its-host.png)

**Figure 58 · The deleted PNG in the file system**  
I selected AviTest.png under Deleted Files, then File System, and compared the Application preview with the original thumbnail. Autopsy reported 621,572 bytes and marked both the directory entry and metadata as unallocated. The planet and green lines were visible in the preview.

![Figure 58 · The deleted PNG in the file system](./dfir-screenshots/58-the-deleted-png-in-the-file-system.png)

**Figure 59 · Extraction of the image contents**  
I opened the context menu for the deleted PNG and chose Extract File(s) to recover its contents.

![Figure 59 · Extraction of the image contents](./dfir-screenshots/59-extraction-of-the-image-contents.png)

**Figure 60 · Destination for the recovered file**  
I selected the Windows desktop as the extraction destination and retained the original filename, AviTest.png. The Save dialogue shows PNG_Test.vhd as a separate item on the desktop. This destination keeps the extracted copy outside the disk under examination.

![Figure 60 · Destination for the recovered file](./dfir-screenshots/60-destination-for-the-recovered-file.png)

**Figure 61 · The extracted desktop copy**  
I located AviTest.png on the desktop and compared its thumbnail with the image visible before deletion.

![Figure 61 · The extracted desktop copy](./dfir-screenshots/61-the-extracted-desktop-copy.png)

**Figure 62 · The recovered PNG in Windows Photos**  
I opened the extracted AviTest.png in Windows Photos to check whether a separate application could display it. Photos displayed the planet and green lines at 1,064 × 979 pixels and reported 607 KB. This confirms that I recovered a readable image with the expected dimensions.

![Figure 62 · The recovered PNG in Windows Photos](./dfir-screenshots/62-the-recovered-png-in-windows-photos.png)

[Back to contents](#contents)

## 05 Windows Security log analysis

I used Event Log Explorer to examine privilege assignment, successful logons and failed authentication. I compared timestamps, account fields, logon types and the requesting processes.

Result. The log showed an incorrect password for Avi at 20:54:16 UTC and a successful interactive logon at 20:55:48 UTC. The failure involved Microsoft Edge and the later success involved svchost.exe. The 92-second interval alone does not prove that both events came from one user action.

**Figure 63 · Local computer in Event Log Explorer**  
I opened Event Log Explorer Standard Edition and located the Windows virtual machine in the Objects tree. The computer appears with the label ‘(local)’. I used this connection to examine the running VM’s Security log independently of the offline disk images.

![Figure 63 · Local computer in Event Log Explorer](./dfir-screenshots/63-local-computer-in-event-log-explorer.png)

**Figure 64 · Security log and special privileges**  
I expanded the local computer, opened Security and selected event 4672 to identify the account that received special privileges. The log contained 15,839 records and displayed times in UTC. The selected entry named SYSTEM and gave logon ID 0x3e7, a useful reference for the neighbouring logon event.

![Figure 64 · Security log and special privileges](./dfir-screenshots/64-security-log-and-special-privileges.png)

**Figure 65 · A successful logon at 15:35:55 UTC**  
I opened the adjacent event 4624 to compare its timestamp and subject with the special privileges record. Both events appear at 15:35:55 UTC on 17 December 2026. The Subject section shows security identifier S-1-5-18 and logon ID 0x3e7, matching the special privileges record.

![Figure 65 · A successful logon at 15:35:55 UTC](./dfir-screenshots/65-a-successful-logon-at-15-35-55-utc.png)

**Figure 66 · A service logon under SYSTEM**  
I enlarged Event Properties and read Logon Information and New Logon to determine which account received the session. Logon Type 5 identifies a service logon. Windows recorded NT AUTHORITY\SYSTEM, an elevated token and services.exe. These fields explain why this success appears among the VM’s background activity.

![Figure 66 · A service logon under SYSTEM](./dfir-screenshots/66-a-service-logon-under-system.png)

**Figure 67 · Authentication details for the service**  
I scrolled through the same event to check the process identifier, network fields and authentication package. Windows recorded services.exe with process ID 0x2f8, logon process Advapi and authentication package Negotiate. The workstation, source address and port fields contain dashes.

![Figure 67 · Authentication details for the service](./dfir-screenshots/67-authentication-details-for-the-service.png)

**Figure 68 · The Security log filter**  
I opened the Log menu and located Filter to narrow the Security view to the records relevant to my account. The menu lists Ctrl+L beside Filter. This control let me change the displayed selection while keeping the full Security log available for later comparisons.

![Figure 68 · The Security log filter](./dfir-screenshots/68-the-security-log-filter.png)

**Figure 69 · Successful logons mentioning Avi**  
I entered 4624 in Event ID(s) and Avi in Text in description to locate successful logons mentioning that name.

![Figure 69 · Successful logons mentioning Avi](./dfir-screenshots/69-successful-logons-mentioning-avi.png)

**Figure 70 · An interactive session for Avi**  
I selected the first of 28 matching records and checked the New Logon account at 15:19:59 UTC on 17 December. The account is Avi, the logon type is 2 (interactive) and Elevated Token reads No. The new logon ID 0x17d0f0 points to 0x17d0d2 in the Linked Logon ID field.

![Figure 70 · An interactive session for Avi](./dfir-screenshots/70-an-interactive-session-for-avi.png)

**Figure 71 · The linked elevated logon · supplementary capture**  
I opened the second 15:19:59 entry and compared its New Logon fields with the first record. Avi appears again, this time with Elevated Token set to Yes. The new ID 0x17d0d2 links back to 0x17d0f0. The reciprocal links explain why I treated the two rows as related sessions when counting sign-ins.

![Figure 71 · The linked elevated logon · supplementary capture](./dfir-screenshots/71-the-linked-elevated-logon-supplementary.png)

**Figure 72 · Failed logons across all accounts**  
I reopened the filter, changed the event ID to 4625 and cleared the description field to include failures across all accounts.

![Figure 72 · Failed logons across all accounts](./dfir-screenshots/72-failed-logons-across-all-accounts.png)

**Figure 73 · A single 4625 result**  
I selected the only Audit Failure row returned by the filter. Event 4625 occurred at 20:54:16 UTC on 15 December 2026. The User column shows N/A, so I opened its properties and checked the section called Account For Which Logon Failed.

![Figure 73 · A single 4625 result](./dfir-screenshots/73-a-single-4625-result.png)

**Figure 74 · An incorrect password for Avi**  
I compared the target account with the failure codes to determine why the type 2 logon failed. The target was Avi. Status 0xC000006D gives a general authentication failure. Substatus 0xC000006A identifies an incorrect password. The caller was Microsoft Edge, process ID 0x1990.

![Figure 74 · An incorrect password for Avi](./dfir-screenshots/74-an-incorrect-password-for-avi.png)

**Figure 75 · The process behind the failed request**  
I scrolled down to examine the Edge executable path and the network and authentication details of the same failure. The path ends in Microsoft\Edge\Application\msedge.exe. Windows recorded Advapi and Negotiate. The source IP address and port fields contain dashes, and the record identifies no particular website.

![Figure 75 · The process behind the failed request](./dfir-screenshots/75-the-process-behind-the-failed-request.png)

**Figure 76 · A combined view of both outcomes**  
I entered 4624,4625 in Event ID(s) and restored Avi in Text in description to build a single timeline.

![Figure 76 · A combined view of both outcomes](./dfir-screenshots/76-a-combined-view-of-both-outcomes.png)

**Figure 77 · A 92-second interval between events**  
I located the 20:54:16 failure in the combined list and compared it with the 20:55:48 success directly above it. The list runs from newest to oldest, placing the failure 92 seconds before the success. Two successes share that later timestamp. I opened one to inspect its session details.

![Figure 77 · A 92-second interval between events](./dfir-screenshots/77-a-92-second-interval-between-events.png)

**Figure 78 · The elevated session at 20:55:48 UTC**  
I opened the selected 4624 record and checked the account, logon type and token associated with the new session. Windows recorded an interactive logon for Avi with Elevated Token set to Yes. The new session ID was 0x18c17 and its linked session ID was 0x18c6a.

![Figure 78 · The elevated session at 20:55:48 UTC](./dfir-screenshots/78-the-elevated-session-at-20-55-48-utc.png)

**Figure 79 · Local source of the successful logon**  
I checked the network and process fields to establish how Windows recorded the successful logon request. The source address 127.0.0.1 is the local loopback address. The request involved svchost.exe with process ID 0x584, logon process User32 and authentication package Negotiate.

![Figure 79 · Local source of the successful logon](./dfir-screenshots/79-local-source-of-the-successful-logon.png)

**Figure 80 · The session that requested authentication**  
I returned to the 20:54:16 failure and examined the Subject section to identify the session that made the request. Subject logon ID 0x2ea4a5 identifies the requesting session for Avi. The failed request produced no new successful session ID. This is the same failure examined in Figures 73 and 74.

![Figure 80 · The session that requested authentication](./dfir-screenshots/80-the-session-that-requested-authentication.png)

**Figure 81 · Limits of the logon comparison**  
I compared the failed request’s caller and logon process with the successful event recorded 92 seconds later. The failure involved msedge.exe and Advapi. The success involved svchost.exe and User32. The matching account and short interval alone cannot establish that the user retried the same request.

![Figure 81 · Limits of the logon comparison](./dfir-screenshots/81-limits-of-the-logon-comparison.png)

[Back to contents](#contents)

## Conclusions and limits

The lab demonstrated a repeatable path from acquisition to interpretation. FTK Imager produced a verified E01 set. WinDbg supplied context from saved memory. Autopsy connected the acquired image to browser, registry and deleted-file artefacts. Event Log Explorer exposed the fields needed to distinguish privilege assignment, successful logon and failed authentication.

The findings remain scoped to this virtual laboratory. The six USB records do not establish use of six removable drives. The recovered PNG was displayed successfully, while an additional hash comparison is still needed for an exact-match claim. The 92-second interval between the failed and successful authentication events does not identify a single user action without more process and session evidence.

For a repeat examination, I would assign case and evidence identifiers before acquisition, retain the verification report with both E01 segments, calculate a hash for the extracted PNG, preserve the original Security log, and compare the requesting session, process identifiers and surrounding events.

[Back to contents](#contents)
