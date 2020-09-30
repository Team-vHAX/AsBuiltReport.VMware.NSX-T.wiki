Welcome to the AsBuiltReport.VMware.NSX-T wiki!

Quick start for vHAX team.

Install Docker
Run "docker pull ctolan/hax-asbuiltreport"

#To run the version in the container
docker run -it ctolan/hax-asbuiltreport

#To run a local development version so that you can make changes on the fly
docker run -it --volume=C:\....PATH to your Repo\AsBuiltReport.VMware.NSX-T:/root/.local/share/powershell/Modules/AsBuiltReport.VMware.NSX-T/ ctolan/hax-asbuiltreport

#Both
cd /tmp
$target = NSX Manager IP
$Credential = Get-credential
Run "New-AsBuiltReport -Target $target -Report VMware.NSX-T -verbose -Credential $credential -OutputFolderPath .\"

