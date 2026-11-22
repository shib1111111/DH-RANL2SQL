
Write-Host "`n========== WORK LAPTOP IDENTITY =========="
hostname
whoami

Write-Host "`n========== IP CONFIGURATION =========="
Get-NetIPConfiguration

Write-Host "`n========== NETWORK PROFILES =========="
Get-NetConnectionProfile

Write-Host "`n========== NETWORK ADAPTERS =========="
Get-NetAdapter |
    Format-Table Name, InterfaceDescription, Status, LinkSpeed

Write-Host "`n========== IPV4 ROUTES =========="
Get-NetRoute -AddressFamily IPv4 |
    Sort-Object DestinationPrefix, RouteMetric |
    Format-Table DestinationPrefix, NextHop, InterfaceAlias, RouteMetric -AutoSize

Write-Host "`n========== LOCAL ROUTE TO PERSONAL LAPTOP =========="
Test-NetConnection 192.168.31.96 -DiagnoseRouting -InformationLevel Detailed

Write-Host "`n========== SMB CLIENT STATUS =========="
Get-Service LanmanWorkstation |
    Format-Table Name, Status, StartType

Write-Host "`n========== SMB PORT TEST =========="
Test-NetConnection 192.168.31.96 -Port 445 -InformationLevel Detailed
