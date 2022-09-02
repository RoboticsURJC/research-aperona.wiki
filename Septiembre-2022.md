## **- 1 Septiembre**

#### **-> FPGAs**

En cuanto a mi formación respecto a FPGAs, hoy he completado los **temas 3, 4 y 5** del [Tutorial de Electrónica Digital para makers con FPGAs Libres](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki)

En estos temas, he aprendido tanto a familiarizarme con la interfaz de la herramienta [Icestudio](https://icestudio.io/) como a crear mi primer circuito "Hola Mundo", el cual consistía en encender un led cualquiera de la FPGA. 

![Circuito Hola Mundo en Icestudio](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Septiembre%202022/HolaMundoFPGA.png)

![Alhambra II con Hola Mundo](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Septiembre%202022/FPGALEDSrecortada.jpeg)

Por último, he aprendido a **cargar colecciones** en la herramienta de Icestudio.


#### **-> ROS2**

Respecto a mi formación sobre **sistemas operativos robóticos** con **ROS2**, tras consultarlo con mi mentor, he resuelto mi duda sobre cargar automáticamente el Script de carga del workspace de ros2 cada vez que se inicie el sistema.
Esto consiste en meter el comando de configuración del entorno de trabajo de ROS2 en el fichero oculto ".bashrc" de la siguiente manera:

```bash
echo "source /opt/ros/foxy/setup.bash" >> ~/.bashrc  #-- Cargamos el comando de setup en el fichero .bashrc
source ~/.bashrc #-- refrescamos el terminal, tambien nos serviria con cerrar el terminal y abrir uno nuevo
```

## **- 2 Septiembre**

#### **-> FPGAs**

Hoy he completado los **temas 6, 7 y 8** del [Tutorial de Electrónica Digital para makers con FPGAs Libres](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki)

En estos temas he rememorado los conceptos de **puertas lógicas** así como el **bombeo de bits** en **Icestudio**. Además de poner en práctica estos conceptos en una protoboard.