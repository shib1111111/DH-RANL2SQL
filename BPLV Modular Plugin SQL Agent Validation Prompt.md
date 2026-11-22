
Write-Host "`n========== CITRIX SESSION IDENTITY =========="
hostname
whoami

Write-Host "`n========== SESSION INFORMATION =========="
$env:SESSIONNAME
query session

Write-Host "`n========== IP CONFIGURATION =========="
Get-NetIPConfiguration

Write-Host "`n========== NETWORK ADAPTERS =========="
Get-NetAdapter |
    Format-Table Name, InterfaceDescription, Status

Write-Host "`n========== NETWORK ROUTES =========="
route print -4

Write-Host "`n========== PERSONAL LAPTOP CONNECTIVITY =========="
Test-NetConnection 192.168.31.96 -Port 445

Write-Host "`n========== PERSONAL LAPTOP HTTP PORT =========="
Test-NetConnection 192.168.31.96 -Port 8000

Write-Host "`n========== CITRIX DRIVE MAPPINGS =========="
Get-PSDrive -PSProvider FileSystem

Write-Host "`n========== MAPPED NETWORK DRIVES =========="
net use
