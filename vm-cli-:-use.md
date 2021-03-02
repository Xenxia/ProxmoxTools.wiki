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

- Start VM
```
:~# vm start <vmID>
```
![START](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-start.PNG "START")

- Stop VM
```
:~# vm stop <vmID>
```
![STOP](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-stop.PNG "STOP")

- Reboot VM
```
:~# vm reboot <vmID>
```
![REBOOT](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-reboot.png "REBOOT")

- Delete VM
```
:~# vm destroy <vmID>
```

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