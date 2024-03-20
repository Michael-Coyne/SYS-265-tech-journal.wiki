to create/delete OUs and move items (user and computer) to the new OU, I made a powershell script with the following lines:
New-ADOrganizationalUnit -Name "software deploy" -Path "DC=michael,DC=local"
Get-ADComputer "wks01-michael" | Move-ADObject -TargetPath "OU=software deploy,DC=michael,DC=local"
Get-ADUser "michael.coyne" | Move-ADObject -TargetPath "OU=software deploy,DC=michael,DC=local"
Remove-ADOrganizationalUnit -Identity "Test Ou,DC=michael,DC=local"
//
For the logs I went to the Group Policy section in event viewer and for powershell I ran Get-WinEvent -LogName "Microsoft-Windows-GroupPolicy/Operational"


