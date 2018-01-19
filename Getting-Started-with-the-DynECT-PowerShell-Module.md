## QuickStart

Import the module and connect to the customer account using user credentials for accessing the REST API Service.

    Import-Module Kittyfox.DynECT
    $Password = ConvertTo-SecureString -AsPlainText -Force 'Password'
    Connect-DynECTSession -CustomerName CustomerName -UserName APIUser -Password $Password

Collect records from a node

    Get-DynECTResourceRecord -Zone example.com -FQDN www.example.com -RRType A
    
    FQDN                                     RecordType Address         TTL
    ----                                     ---------- -------         ---
    www.example.com                          A          192.168.0.20    600

Add an IPv4 Address Record to a zone

    Add-DynECTResourceRecord -Zone example.com -FQDN www.example.com -A -Address 192.168.0.20
    
    FQDN                                     RecordType Address         TTL
    ----                                     ---------- -------         ---
    www.example.com                          A          192.168.0.20    3600

Publish the changes to the zone

    Publish-DynECTZone -Zone example.com

Disconnect from the DynECT Session

    Disconnect-DynECTSession