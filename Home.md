# Welcome to the AsBuiltReport.VMware.NSX-T wiki!

Quick start for vHAX team.

Install Docker
Run "docker pull ctolan/hax-asbuiltreport"

## To run the version in the container
docker run -it ctolan/hax-asbuiltreport

## To run a local development version so that you can make changes on the fly
docker run -it --volume=C:\....PATH to your Repo\AsBuiltReport.VMware.NSX-T:/root/.local/share/powershell/Modules/AsBuiltReport.VMware.NSX-T/ ctolan/hax-asbuiltreport

## Both
cd /tmp
$target = NSX Manager IP
$Credential = Get-credential
Run "New-AsBuiltReport -Target $target -Report VMware.NSX-T -verbose -Credential $credential -OutputFolderPath .\"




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
VERBOSE: [ 22:15:35:711 ] [ Document ] - Connecting to NsxT Manager '164.138.242.232'.
VERBOSE: [ 22:18:48:075 ] [ Document ] - Processing section '164.138.242.232' started.
VERBOSE: [ 22:18:48:110 ] [ Document ] - NsxManager InfoLevel set at .
VERBOSE: [ 22:18:48:117 ] [ Document ] - Processing section '164.138.242.232' completed.
VERBOSE: [ 22:18:48:151 ] [ Document ] - Document 'VMware NSX-T As Built Report' processing completed.
VERBOSE: [ 22:18:48:163 ] [ Document ] - Total processing time '3.21' minutes.
VMware NSX-T As Built Report 'VMware NSX-T As Built Report' has been saved to '.\'.
```
