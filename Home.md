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
![](https://github.com/Jorgcp99/MOSIX/blob/master/img/Captura%20de%20pantalla%202022-12-16%20a%20las%2018.56.07.png)
![](https://github.com/Jorgcp99/MOSIX/blob/master/img/Captura%20de%20pantalla%202022-12-16%20a%20las%2018.56.24.png)

`/etc/init.d/networking restart` 
`reboot` _Actualizar la ip_ 