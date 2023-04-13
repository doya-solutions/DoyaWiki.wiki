Requisitos
1. Instalar VM Ware Workstation (puede ser la version gratuita). https://www.vmware.com/products/workstation-player.html
2. Descargar la ISO de la version MAC deseada. Para que funcione con MAUI tiene que ser SO version 13 en adelante. 
3. 

Si la computadora tiene un procesador viejo puede tirar error.

Correr el siguiente comando en CMD como administrador para desactivar hypervisor
* bcdedit /set hypervisorlaunchtype off

Si se desea volver a activar hypervisor  correr el siguiente comando en CMD como administrador:
* bcdedit /set hypervisorlaunchtype on