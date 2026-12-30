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
## Proxmox-Gold

<img width="2364" height="758" alt="image" src="https://github.com/user-attachments/assets/c14855c3-5b0c-4adb-915a-c76d6e557a12" />

## Proxmox-Silver
<img width="2364" height="596" alt="image" src="https://github.com/user-attachments/assets/8db075f1-7a85-4a1f-9c82-765d98949a84" />

## vmbr1
<img width="1226" height="656" alt="image" src="https://github.com/user-attachments/assets/59b8529b-a228-4b25-861f-b2bd8fca5bd2" />

## vmbr > vlan-100
<img width="1102" height="618" alt="image" src="https://github.com/user-attachments/assets/b49c0f29-f308-416d-ab36-e56e66c2d1ce" />

## vmbr > vlan-100 > airgap
<img width="1082" height="554" alt="image" src="https://github.com/user-attachments/assets/d403fcd6-e35a-4e7f-91a9-a9414e449754" />

## vmbr > vlan-200
<img width="1100" height="610" alt="image" src="https://github.com/user-attachments/assets/50dd71bb-c650-4f7e-a046-45a5c926d502" />

## vmbr > vlan-200 > internet
<img width="1074" height="544" alt="image" src="https://github.com/user-attachments/assets/2c786a05-1a59-4c81-9ef8-857269280878" />



