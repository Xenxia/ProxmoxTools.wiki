# Use

### 

- Help
```
:~# vm -h
:~# vm start -h
```

- list all VM
```
:~# vm list
```
![LIST](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-list.PNG "LIST")
![LIST](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-list-sort_status.PNG "LIST")
![LIST](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-list-sort_type-r.PNG "LIST")
![LIST](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-list-sort_name.PNG "LIST")

- Start VM
```
:~# vm start <vmID's>
```
![START](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-start-multi.PNG "START")
![START](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-start.PNG "START")

- Stop VM
```
:~# vm stop <vmID's>
```
![STOP](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-stop-multi.PNG "STOP")
![STOP](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-stop.PNG "STOP")

- Reboot VM
```
:~# vm reboot <vmID's>
```
![REBOOT](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-reboot-multi.png "REBOOT")
![REBOOT](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-reboot.png "REBOOT")

- Get config VM
```
:~# vm config <vmID>
```
![CONFIG](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-config.PNG "CONFIG")

- Delete VM
```
:~# vm destroy <vmID>
```
![DESTROY](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-destroy.PNG "DESTROY")


- Clone VM
```
:~# vm clone <vmID> <newID>
```
═════════════════════════════════════════════════════════════════════════════
```
<vmID>  : between 100 and 999
<newID> : between 100 and 999 and must not be used by another VM
```
### I leave you the pleasure to discover the rest