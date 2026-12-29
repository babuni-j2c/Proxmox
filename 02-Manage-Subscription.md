**How to Manage Subscription for proxmox**

```
Web UI > Go to Updates > Repositories
      > Click the enterprise repository entry (and any Ceph enterprise entry if you use Ceph) and click Disable.
      > Click Add, choose No-Subscription (if you're running a homelab/non-production setup), then refresh/update.
   
```

```
-> Proxmox
-> Host
-> System
-> Updates
-> Repositories
-> From here you can Enable and Disable the repos

```

```
$ apt update
$ apt upgrade
$ apt full-upgrade -y 
```

**How to Disable Supscription Warning**


```
sed -Ezi.bak "s/(function ?\\(orig_cmd\\) \\{)/\\1\\n\\torig_cmd\\(\\);\\n\\treturn;/g" /usr/share/javascript/proxmox-widget-toolkit/proxmoxlib.js && systemctl restart pveproxy.service

```

```

**Multiple Nodes Proxmox Update**
```
-> Update the Ceph storge
-> Update all the nodes one by one 
```



### PROXMOX 9 No-Subscription repo
```
https://soporte.telecu.cloud/kb/en-us/17-proxmox/43-how-to-enable-the-no-subscription-repository-in-proxmox-ve-using-the-cli
```


