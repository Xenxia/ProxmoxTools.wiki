# Use

### 

- Help
```
:~# vm -h
:~# vm start -h
```
---

- list all VM
```
:~# vm list
```
<img src="https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-list.gif" width="45%" height="45%">

---

- Start VM
```
:~# vm start <vmID's>
```
<img src="https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-start-One.gif" width="45%" height="45%">
<img src="https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-start-Multi.gif" width="45%" height="45%">
<img src="https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-start-all.gif" width="45%" height="45%">

---

- Stop VM
```
:~# vm stop <vmID's>
```
<img src="https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-stop-one.gif" width="45%" height="45%">
<img src="https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-stop-multi.gif" width="45%" height="45%">
<img src="https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-stop-all.gif" width="45%" height="45%">

---

- Reboot VM
```
:~# vm reboot <vmID's>
```
<img src="https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-reboot-one.gif" width="45%" height="45%">
<img src="https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-reboot-multi.gif" width="45%" height="45%">
<img src="https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-reboot-all.gif" width="45%" height="45%">

---

- Get config VM (Not rewrite)
```
:~# vm config <vmID>
```
![CONFIG](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-config.PNG "CONFIG")

---

- Delete VM (Not rewrite)
```
:~# vm destroy <vmID>
```
![DESTROY](https://github.com/Xenxia/ProxmoxTool/blob/main/img/vm-destroy.PNG "DESTROY")

---

- Clone VM (Not rewrite)
```
:~# vm clone <vmID> <newID>
```
---
```
<vmID>  : between 100 and 999
<newID> : between 100 and 999 and must not be used by another VM
```
### I leave you the pleasure to discover the rest