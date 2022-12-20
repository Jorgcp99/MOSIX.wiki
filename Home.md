# MOSIX
Sistema distribuido desarrollado por la Universidad de Hebrew en 1997. 

En 1999 fue rediseñado y adaptado para funcionar en clusters de Linux con plataformas x86. 

Su última versión es la 4.4.4 lanzada en 2017.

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

`cd /etc/mosix/mosix-4.4.4`

`./mosix.install` _Instalación de MOSIX_ 

`/etc/init.d/mosix status` _Comprobación del estado de MOSIX_ 

`./mosconf` _Configuración de MOSIX_ 

`./mosmon` _Arrancar MOSIX_ 