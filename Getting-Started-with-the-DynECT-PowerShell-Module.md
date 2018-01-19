## QuickStart

Import the module and connect to the customer account using user credentials for accessing the REST API Service.

`Import-Module Kittyfox.DynECT`
`Connect-DynECTSession -CustomerName DynECTCustomer -UserName UpdaterUser -Password (ConvertTo-SecureString -AsPlainText -Force 'Password')`

Collect records from a node

`Get-DynECTResourceRecord -Zone example.com -FQDN www.example.com -RRType A`

`FQDN                                     RecordType Address         TTL`
`----                                     ---------- -------         ---`
`www.example.com                          A          192.168.0.20    600`

