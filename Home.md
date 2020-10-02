# Welcome to the AsBuiltReport.VMware.NSX-T wiki!

Quick start for vHAX team.
Install Docker

## To run the version in the container (you really should map a local volume so you can get the report out of the container)
```
docker run -it ctolan/hax-asbuiltreport   
```

## To run a local development version so that you can make changes on the fly
```powershell
docker run -it --volume=C:\....PATH to your Repo\AsBuiltReport.VMware.NSX-T:/root/.local/share/powershell/Modules/AsBuiltReport.VMware.NSX-T/ ctolan/hax-asbuiltreport
```

## Both
```powershell
cd /tmp
$target = NSX Manager IP
$Credential = Get-credential
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore -Confirm:$false # for self-signed certs
New-AsBuiltReport -Target $target -Report VMware.NSX-T -verbose -Credential $credential -OutputFolderPath .
```
Now unless you mapped a local volume to /tmp you wont have a copy of the report after you exit.

```powershell
--volume=C:\....\HAX\vmwarecode-hax:/tmp/demo
```

## Output 
```powershell
----------------------------------------------
 <       As Built Report Configuration      > 
----------------------------------------------
Would you like to save the As Built Report configuration file? (y/n): n
VERBOSE: As Built Report configuration file not saved.
VERBOSE: Config.Report.Author = ctola
VERBOSE: Config.UserFolder.Path = ./
VERBOSE: Config.Company.Address = 
VERBOSE: Config.Company.Contact = 
VERBOSE: Config.Company.FullName = 
VERBOSE: Config.Company.ShortName = 
VERBOSE: Config.Company.Email = 
VERBOSE: Config.Company.Phone = 
VERBOSE: Config.Email.Server = 
VERBOSE: Config.Email.UseSSL = 
VERBOSE: Config.Email.From = 
VERBOSE: Config.Email.Credentials = 
VERBOSE: Config.Email.Body = 
VERBOSE: Config.Email.Port = 
VERBOSE: Config.Email.To = 
VERBOSE: Loading module from path 'C:\...\AsBuiltReport.VMware.NSX-T\AsBuiltReport.VMware.NSX-T.psm1'.
VERBOSE: flipping \ to / for Core, you're welcome.
VERBOSE: Loading report configuration file from path 'C:\...\AsBuiltReport.VMware.NSX-T/AsBuiltReport.VMware.NSX-T.json'.
VERBOSE: Setting report filename to 'VMware NSX-T As Built Report'.
VERBOSE: [ 22:15:35:341 ] [ Document ] - Document 'VMware NSX-T As Built Report' processing started.
VERBOSE: flipping \ to / for Core, you're welcome.
VERBOSE: [ 22:15:35:404 ] [ Document ] - Executing report style script from path 'C:\...\AsBuiltReport.VMware.NSX-T/AsBuiltReport.VMware.NSX-T.Style.ps1'.
VERBOSE: [ 22:15:35:446 ] [ Document ] - Setting global document options.
VERBOSE: [ 22:15:35:451 ] [ Document ] - Enabling section/heading numbering.
VERBOSE: [ 22:15:35:453 ] [ Document ] - Setting default font(s) to 'Arial'.
VERBOSE: [ 22:15:35:454 ] [ Document ] - Setting page top margin to '25.05'mm.
VERBOSE: [ 22:15:35:455 ] [ Document ] - Setting page right margin to '25.05'mm.
VERBOSE: [ 22:15:35:456 ] [ Document ] - Setting page bottom margin to '25.05'mm.
VERBOSE: [ 22:15:35:457 ] [ Document ] - Setting page left margin to '25.05'mm.
VERBOSE: [ 22:15:35:458 ] [ Document ] - Setting page size to 'A4'.
VERBOSE: [ 22:15:35:459 ] [ Document ] - Setting page orientation to 'Portrait'.
VERBOSE: [ 22:15:35:460 ] [ Document ] - Setting page height to '297'mm.
VERBOSE: [ 22:15:35:461 ] [ Document ] - Setting page width to '210'mm.
VERBOSE: [ 22:15:35:462 ] [ Document ] - Setting document style 'Title'.
VERBOSE: [ 22:15:35:464 ] [ Document ] - Setting document style 'Title2'.
VERBOSE: [ 22:15:35:468 ] [ Document ] - Setting document style 'Title3'.
VERBOSE: [ 22:15:35:470 ] [ Document ] - Setting document style 'Heading1'.
VERBOSE: [ 22:15:35:476 ] [ Document ] - Setting document style 'Heading2'.
VERBOSE: [ 22:15:35:478 ] [ Document ] - Setting document style 'Heading3'.
VERBOSE: [ 22:15:35:480 ] [ Document ] - Setting document style 'Heading4'.
VERBOSE: [ 22:15:35:484 ] [ Document ] - Setting document style 'Heading5'.
VERBOSE: [ 22:15:35:487 ] [ Document ] - Setting document style 'Normal'.
VERBOSE: [ 22:15:35:488 ] [ Document ] - Setting document style 'Caption'.
VERBOSE: [ 22:15:35:490 ] [ Document ] - Setting document style 'Header'.
VERBOSE: [ 22:15:35:493 ] [ Document ] - Setting document style 'Footer'.
VERBOSE: [ 22:15:35:496 ] [ Document ] - Setting document style 'TOC'.
VERBOSE: [ 22:15:35:498 ] [ Document ] - Setting document style 'TableDefaultHeading'.
VERBOSE: [ 22:15:35:501 ] [ Document ] - Setting document style 'TableDefaultRow'.
VERBOSE: [ 22:15:35:512 ] [ Document ] - Setting document style 'Critical'.
VERBOSE: [ 22:15:35:516 ] [ Document ] - Setting document style 'Warning'.
VERBOSE: [ 22:15:35:519 ] [ Document ] - Setting document style 'Info'.
VERBOSE: [ 22:15:35:523 ] [ Document ] - Setting document style 'OK'.
VERBOSE: [ 22:15:35:526 ] [ Document ] - Setting table style 'TableDefault'.
VERBOSE: [ 22:15:35:530 ] [ Document ] - Setting table style 'Borderless'.
VERBOSE: [ 22:15:35:539 ] [ Document ] - Processing document header started.
VERBOSE: [ 22:15:35:545 ] [ Document ] - Processing paragraph 'VMware NSX-T As Built Report - v1.0'.
VERBOSE: [ 22:15:35:552 ] [ Document ] - Processing document header completed.
VERBOSE: [ 22:15:35:555 ] [ Document ] - Processing document footer started.
VERBOSE: [ 22:15:35:557 ] [ Document ] - Processing paragraph 'Page <!# PageNumber #!>'.
VERBOSE: [ 22:15:35:560 ] [ Document ] - Processing document footer completed.
VERBOSE: [ 22:15:35:561 ] [ Document ] - Processing blank line.
VERBOSE: [ 22:15:35:570 ] [ Document ] - Processing image 'VMware Logo'.
VERBOSE: [ 22:15:35:607 ] [ Document ] - Processing blank line.
VERBOSE: [ 22:15:35:610 ] [ Document ] - Processing paragraph 'VMware NSX-T As Built Report'.
VERBOSE: [ 22:15:35:613 ] [ Document ] - Processing blank line.
VERBOSE: [ 22:15:35:617 ] [ Document ] - Processing table 'Cover Page'.
VERBOSE: [ 22:15:35:623 ] [ Document ] - Processing page break.
VERBOSE: [ 22:15:35:624 ] [ Document ] - Processing table of contents 'Table of Contents'.
VERBOSE: [ 22:15:35:626 ] [ Document ] - Processing page break.
VERBOSE: [ 22:15:35:711 ] [ Document ] - Connecting to NsxT Manager '164.138.X.X'.
VERBOSE: [ 22:18:48:075 ] [ Document ] - Processing section '164.138.X.X' started.
VERBOSE: [ 22:18:48:110 ] [ Document ] - NsxManager InfoLevel set at .
VERBOSE: [ 22:18:48:117 ] [ Document ] - Processing section '164.138.X.X' completed.
VERBOSE: [ 22:18:48:151 ] [ Document ] - Document 'VMware NSX-T As Built Report' processing completed.
VERBOSE: [ 22:18:48:163 ] [ Document ] - Total processing time '3.21' minutes.
VMware NSX-T As Built Report 'VMware NSX-T As Built Report' has been saved to '.\'.
```

## To run my demo I used.
```powershell
docker run -it --volume=C:\....\HAX\vmwarecode-hax:/tmp/demo ctolan/hax-asbuiltreport

PowerShell 7.0.3
Copyright (c) Microsoft Corporation. All rights reserved.

https://aka.ms/powershell
Type 'help' to get help.

Loaded fallback (/tmp) copy of AsBuiltReport.VMware.NSX-T likely older than latest.
Exception: /root/.config/powershell/profile.ps1:14
Line |
  14 |  Import-module VMware.PowerCLI -WarningAction SilentlyContinue -ErrorA …
     |  ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
     | VMware.VimAutomation.HorizonView module is not currently supported on the Core edition of PowerShell.

vHAX proile loaded.
Loading personal and system profiles took 3552ms.
PS /> cd /tmp/demo/
PS /tmp/demo> ls
demo-nsxt.json 
PS /tmp/demo> $Username = "USERNAME"
PS /tmp/demo> $Password = "********"
PS /tmp/demo> $secStringPassword = ConvertTo-SecureString $Password -AsPlainText -Force
PS /tmp/demo> [pscredential]$credential = New-Object System.Management.Automation.PSCredential ($userName, $secStringPassword)
PS /tmp/demo> $target = "NSX-T MANAGER"
PS /tmp/demo> New-AsBuiltReport -Target $target -Report VMware.NSX-T -verbose -Credential $credential -OutputFolderPath ./ -AsBuiltConfigFilePath ./demo-nsxt.json
VERBOSE: Loading As Built Report configuration from './demo-nsxt.json'.
VERBOSE: Loading module from path '/tmp/AsBuiltReport.VMware.NSX-T/AsBuiltReport.VMware.NSX-T.psm1'.
VERBOSE: flipping \ to / for Core, you're welcome.
VERBOSE: Loading report configuration file from path '/root/.local/share/powershell/Modules/AsBuiltReport.VMware.NSX-T/AsBuiltReport.VMware.NSX-T.json'.
VERBOSE: Setting report filename to 'VMware NSX-T As Built Report'.
VERBOSE: [ 11:07:59:179 ] [ Document ] - Document 'VMware NSX-T As Built Report' processing started.
VERBOSE: [ 11:07:59:422 ] [ Document ] - Executing report style script from path '/root/.local/share/powershell/Modules/AsBuiltReport.VMware.NSX-T\AsBuiltReport.VMware.NSX-T.Style.ps1'.
VERBOSE: [ 11:07:59:511 ] [ Document ] - Setting global document options.
VERBOSE: [ 11:07:59:515 ] [ Document ] - Enabling section/heading numbering.
VERBOSE: [ 11:07:59:521 ] [ Document ] - Setting default font(s) to 'Arial'.
VERBOSE: [ 11:07:59:525 ] [ Document ] - Setting page top margin to '25.05'mm.
VERBOSE: [ 11:07:59:527 ] [ Document ] - Setting page right margin to '25.05'mm.
VERBOSE: [ 11:07:59:529 ] [ Document ] - Setting page bottom margin to '25.05'mm.
VERBOSE: [ 11:07:59:532 ] [ Document ] - Setting page left margin to '25.05'mm.
VERBOSE: [ 11:07:59:535 ] [ Document ] - Setting page size to 'A4'.
VERBOSE: [ 11:07:59:538 ] [ Document ] - Setting page orientation to 'Portrait'.
VERBOSE: [ 11:07:59:542 ] [ Document ] - Setting page height to '297'mm.
VERBOSE: [ 11:07:59:545 ] [ Document ] - Setting page width to '210'mm.
VERBOSE: [ 11:07:59:548 ] [ Document ] - Setting document style 'Title'.
VERBOSE: [ 11:07:59:563 ] [ Document ] - Setting document style 'Title2'.
VERBOSE: [ 11:07:59:576 ] [ Document ] - Setting document style 'Title3'.
VERBOSE: [ 11:07:59:601 ] [ Document ] - Setting document style 'Heading1'.
VERBOSE: [ 11:07:59:608 ] [ Document ] - Setting document style 'Heading2'.
VERBOSE: [ 11:07:59:615 ] [ Document ] - Setting document style 'Heading3'.
VERBOSE: [ 11:07:59:618 ] [ Document ] - Setting document style 'Heading4'.
VERBOSE: [ 11:07:59:624 ] [ Document ] - Setting document style 'Heading5'.
VERBOSE: [ 11:07:59:629 ] [ Document ] - Setting document style 'Normal'.
VERBOSE: [ 11:07:59:633 ] [ Document ] - Setting document style 'Caption'.
VERBOSE: [ 11:07:59:638 ] [ Document ] - Setting document style 'Header'.
VERBOSE: [ 11:07:59:643 ] [ Document ] - Setting document style 'Footer'.
VERBOSE: [ 11:07:59:651 ] [ Document ] - Setting document style 'TOC'.
VERBOSE: [ 11:07:59:658 ] [ Document ] - Setting document style 'TableDefaultHeading'.
VERBOSE: [ 11:07:59:663 ] [ Document ] - Setting document style 'TableDefaultRow'.
VERBOSE: [ 11:07:59:666 ] [ Document ] - Setting document style 'Critical'.
VERBOSE: [ 11:07:59:675 ] [ Document ] - Setting document style 'Warning'.
VERBOSE: [ 11:07:59:679 ] [ Document ] - Setting document style 'Info'.
VERBOSE: [ 11:07:59:684 ] [ Document ] - Setting document style 'OK'.
VERBOSE: [ 11:07:59:693 ] [ Document ] - Setting table style 'TableDefault'.
VERBOSE: [ 11:07:59:704 ] [ Document ] - Setting table style 'Borderless'.
VERBOSE: [ 11:07:59:731 ] [ Document ] - Processing document header started.
VERBOSE: [ 11:07:59:775 ] [ Document ] - Processing paragraph 'VMware NSX-T As Built Report - v1.0'.
VERBOSE: [ 11:07:59:837 ] [ Document ] - Processing document header completed.
VERBOSE: [ 11:07:59:845 ] [ Document ] - Processing document footer started.
VERBOSE: [ 11:07:59:849 ] [ Document ] - Processing paragraph 'Page <!# PageNumber #!>'.
VERBOSE: [ 11:07:59:859 ] [ Document ] - Processing document footer completed.
VERBOSE: [ 11:07:59:865 ] [ Document ] - Processing blank line.
VERBOSE: [ 11:07:59:870 ] [ Document ] - Processing blank line.
VERBOSE: [ 11:07:59:873 ] [ Document ] - Processing paragraph 'VMware NSX-T As Built Report'.
VERBOSE: [ 11:07:59:879 ] [ Document ] - Processing blank line.
VERBOSE: [ 11:07:59:916 ] [ Document ] - Processing table 'Cover Page'.
VERBOSE: [ 11:07:59:965 ] [ Document ] - Processing page break.
VERBOSE: [ 11:07:59:977 ] [ Document ] - Processing table of contents 'Table of Contents'.
VERBOSE: [ 11:07:59:982 ] [ Document ] - Processing page break.
VERBOSE: [ 11:08:00:012 ] [ Document ] - Connecting to NSX-T Manager 'NSX-T MANAGER'.
VERBOSE: [ 11:12:14:722 ] [ Document ] - Processing section 'NsxManager Server' started.
VERBOSE: [ 11:12:14:793 ] [ Document ] - Processing paragraph 'The following sections detail the co[..]'.
VERBOSE: [ 11:12:14:798 ] [ Document ] - Processing blank line.
VERBOSE: [ 11:12:14:868 ] [ Document ] - Processing table 'vCenter Server Summary - '.
VERBOSE: [ 11:12:15:015 ] [ Document ] - Processing section 'NsxManager Server' completed.
VERBOSE: [ 11:12:15:018 ] [ Document ] - Processing section 'Compute Managers' started.
VERBOSE: [ 11:12:15:033 ] [ Document ] - Processing paragraph 'The following section provides a sum[..]'.
VERBOSE: [ 11:12:15:036 ] [ Document ] - Processing blank line.
VERBOSE: [ 11:12:15:047 ] [ Document ] - Processing table 'Compute Managers'.
VERBOSE: [ 11:12:15:583 ] [ Document ] - Processing section 'Compute Managers' completed.
VERBOSE: [ 11:12:15:590 ] [ Document ] - Processing section 'NSX-T Controllers' started.
VERBOSE: [ 11:12:15:666 ] [ Document ] - Processing paragraph 'The following section provides a sum[..]'.
VERBOSE: [ 11:12:15:669 ] [ Document ] - Processing blank line.
VERBOSE: [ 11:12:15:690 ] [ Document ] - Processing table 'NSX-T Controllers'.
VERBOSE: [ 11:12:16:296 ] [ Document ] - Processing section 'NSX-T Controllers' completed.
VERBOSE: [ 11:12:16:453 ] [ Document ] - Processing section 'Cluster Mode' started.
VERBOSE: [ 11:12:16:462 ] [ Document ] - Processing paragraph 'The following section provides a sum[..]'.
VERBOSE: [ 11:12:16:465 ] [ Document ] - Processing blank line.
VERBOSE: [ 11:12:16:479 ] [ Document ] - Processing table 'Cluster Mode'.
VERBOSE: [ 11:12:16:754 ] [ Document ] - Processing section 'Cluster Mode' completed.
VERBOSE: [ 11:12:16:756 ] [ Document ] - Processing section 'NSX-T Controllers' started.
VERBOSE: [ 11:12:16:765 ] [ Document ] - Processing paragraph 'The following section provides a sum[..]'.
VERBOSE: [ 11:12:16:768 ] [ Document ] - Processing blank line.
VERBOSE: [ 11:12:16:771 ] [ Document ] - Processing table 'NSX-T Controllers'.
VERBOSE: [ 11:12:17:205 ] [ Document ] - Processing section 'NSX-T Controllers' completed.
VERBOSE: [ 11:12:17:331 ] [ Document ] - Processing section 'NSX-T Fabric VMs' started.
VERBOSE: [ 11:12:17:351 ] [ Document ] - Processing paragraph 'The following section provides a sum[..]'.
VERBOSE: [ 11:12:17:367 ] [ Document ] - Processing blank line.
VERBOSE: [ 11:12:17:391 ] [ Document ] - Processing table 'NSX-T Fabric VMs'.
VERBOSE: [ 11:12:17:903 ] [ Document ] - Processing section 'NSX-T Fabric VMs' completed.
VERBOSE: [ 11:12:17:912 ] [ Document ] - Processing section 'NSX-T Distributed Firewall Rules' started.
VERBOSE: [ 11:12:17:928 ] [ Document ] - Processing paragraph 'The following section provides a sum[..]'.
VERBOSE: [ 11:12:17:931 ] [ Document ] - Processing blank line.
VERBOSE: [ 11:12:17:939 ] [ Document ] - Processing table 'NSX-T Distributed Firewall Rules'.
VERBOSE: [ 11:12:18:278 ] [ Document ] - Processing section 'NSX-T Distributed Firewall Rules' completed.
VERBOSE: [ 11:12:18:402 ] [ Document ] - Processing section 'NSX-T IP Pool' started.
VERBOSE: [ 11:12:18:407 ] [ Document ] - Processing paragraph 'The following section provides a sum[..]'.
VERBOSE: [ 11:12:18:411 ] [ Document ] - Processing blank line.
VERBOSE: [ 11:12:18:439 ] [ Document ] - Processing table 'NSX-T IP Pool'.
VERBOSE: [ 11:12:18:819 ] [ Document ] - Processing section 'NSX-T IP Pool' completed.
VERBOSE: [ 11:12:18:821 ] [ Document ] - Processing section 'NSX-T NSXTLogicalSwitch' started.
VERBOSE: [ 11:12:18:831 ] [ Document ] - Processing paragraph 'The following section provides a sum[..]'.
VERBOSE: [ 11:12:18:837 ] [ Document ] - Processing blank line.
VERBOSE: [ 11:12:18:865 ] [ Document ] - Processing table 'NSX-T '.
VERBOSE: [ 11:12:19:071 ] [ Document ] - Processing section 'NSX-T NSXTLogicalSwitch' completed.
VERBOSE: [ 11:12:19:074 ] [ Document ] - Processing section 'NSX-T NSXTManager' started.
VERBOSE: [ 11:12:19:087 ] [ Document ] - Processing paragraph 'The following section provides a sum[..]'.
VERBOSE: [ 11:12:19:091 ] [ Document ] - Processing blank line.
VERBOSE: [ 11:12:19:108 ] [ Document ] - Processing table 'NSX-T '.
VERBOSE: [ 11:12:19:369 ] [ Document ] - Processing section 'NSX-T NSXTManager' completed.
VERBOSE: [ 11:12:19:371 ] [ Document ] - Processing section 'NSX-T NSXTNetworkRoutes' started.
VERBOSE: [ 11:12:19:379 ] [ Document ] - Processing paragraph 'The following section provides a sum[..]'.
VERBOSE: [ 11:12:19:383 ] [ Document ] - Processing blank line.
VERBOSE: [ 11:12:19:399 ] [ Document ] - Processing table 'NSX-T '.
VERBOSE: [ 11:12:19:635 ] [ Document ] - Processing section 'NSX-T NSXTNetworkRoutes' completed.
VERBOSE: [ 11:12:19:638 ] [ Document ] - Processing section 'NSX-T NSXTTransportNode' started.
VERBOSE: [ 11:12:19:650 ] [ Document ] - Processing paragraph 'The following section provides a sum[..]'.
VERBOSE: [ 11:12:19:654 ] [ Document ] - Processing blank line.
VERBOSE: [ 11:12:19:786 ] [ Document ] - Processing table 'NSX-T '.
VERBOSE: [ 11:12:19:987 ] [ Document ] - Processing section 'NSX-T NSXTTransportNode' completed.
VERBOSE: [ 11:12:19:995 ] [ Document ] - Processing section 'NSX-T NSXTTransportZone' started.
VERBOSE: [ 11:12:20:002 ] [ Document ] - Processing paragraph 'The following section provides a sum[..]'.
VERBOSE: [ 11:12:20:005 ] [ Document ] - Processing blank line.
VERBOSE: [ 11:12:20:039 ] [ Document ] - Processing table 'NSX-T '.
VERBOSE: [ 11:12:20:233 ] [ Document ] - Processing section 'NSX-T NSXTTransportZone' completed.
VERBOSE: [ 11:12:20:340 ] [ Document ] - Document 'VMware NSX-T As Built Report' processing completed.
VERBOSE: [ 11:12:20:366 ] [ Document ] - Total processing time '4.35' minutes.
VMware NSX-T As Built Report 'VMware NSX-T As Built Report' has been saved to './'.
PS /tmp/demo> dir


    Directory: /tmp/demo

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-----           10/1/2020 10:32 AM            403 demo-nsxt.json
-----           10/1/2020 11:12 AM         199569 VMware NSX-T As Built Report.docx

PS /tmp/demo>
```
# The Report output
Found in the folder you mapped into the container.

![Cover Page](https://github.com/Team-vHAX/project-code/blob/master/demo_images/Cover.JPG)
![Table of Contents](https://github.com/Team-vHAX/project-code/blob/master/demo_images/TOC.JPG)
![Report Page 1](https://github.com/Team-vHAX/project-code/blob/master/demo_images/Report-1.JPG)
![Report Page 2](https://github.com/Team-vHAX/project-code/blob/master/demo_images/Report-2.JPG)