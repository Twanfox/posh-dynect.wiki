## QuickStart

Import the module and connect to the customer account using user credentials for accessing the REST API Service.

    Import-Module Kittyfox.DynECT
    $Password = ConvertTo-SecureString -AsPlainText -Force 'Password'
    Connect-DynECTSession -CustomerName DynECTCustomer -UserName UpdaterUser -Password $Password

Collect records from a node

    Get-DynECTResourceRecord -Zone example.com -FQDN www.example.com -RRType A
    
    FQDN                                     RecordType Address         TTL
    ----                                     ---------- -------         ---
    www.example.com                          A          192.168.0.20    600

