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
![LIST](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-list.gif "LIST")

- Start VM
```
:~# vm start <vmID's>
```
![START](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-start-one.gif "START")
![START](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-start-multi.gif "START")
![START](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-start-all.gif "START")


- Stop VM
```
:~# vm stop <vmID's>
```
![STOP](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-stop-one.gif "STOP")
![STOP](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-stop-multi.gif "STOP")
![STOP](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-stop-all.gif "STOP")

- Reboot VM
```
:~# vm reboot <vmID's>
```
![REBOOT](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-reboot-one.gif "REBOOT")
![REBOOT](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-reboot-multi.gif "REBOOT")
![REBOOT](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-reboot-all.gif "REBOOT")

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