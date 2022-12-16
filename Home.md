# MOSIX
### Sistema cluster para Linux

## Instalación
`apt-get update` 

`apt-get install build-essential`

`apt-get install gcc`

`apt-get install cmake`

`mkdir /etc/mosix`

`cd /etc/mosix`

`mkdir var`

`wget www.mosix.cs.huji.ac.il/mos4/MOSIX-4.3.4.tbz` _Descargar MOSIX desde la web oficial_

`tar -xjvf MOSIX-4.3.4.tbz`

`nano /etc/network/interfaces` _Añadir ip estática a la configuración_


`/etc/init.d/networking restart` _Actualizar la ip_ 