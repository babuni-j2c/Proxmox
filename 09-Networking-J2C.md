## J2C Lab Networking Configuration and Setup
```
1) WAN
2) LAN
3) Vlan-100
4) VLan-200
```
```
1) WAN 192.168.0.10/24 static IP
2) LAB 10.10.10.10/24 static IP
3) Vlan-100 172.16.100.0/24
4) Vlan-200 172.16.200.0/24
```
**WAN Configure**
```
- It will get auto configure while install the proxmox
- ni0 > Linux bridge > vmbr0 > IP [192.168.0.11/24, 192.168.0.1, Bridge Port = nic0]
- Save
      
```
**LAN Configure**
```
- Proxmox host > System > Network > Create > Linux Bridge > vmbr1 > IP [10.10.10.10/24, gataway = Empty, Vlan aware = Yes, Bridge Port = nic1]
- Save
```

**VLan-100 - Created from OpnSense**
```
- Proxmox host > System > Network > Create > Linux Vlan > [Name: vlan100 , vlan raw device:vmbr1 
                                  > Create > Linux Bridge > [Nane: internet, vlan aware: yes , bridge port: vlan100]
- Save
```



**VLan-200 - Created from OpnSense**
```
- Proxmox host > System > Network > Create > Linux Vlan > [Name: vlan200 , vlan raw device:vmbr1 
                                  > Create > Linux Bridge > [Nane: internet, vlan aware: yes , bridge port: vlan200]
- Save
```
