![Banner Septiembre 2022](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Septiembre%202022/bannerSept.jpg)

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

![Circuito con puerta NOT](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Septiembre%202022/FPGAsTema7.png)

#### **-> ROS2**

Hoy he completado el **video 3** del [tutorial](https://www.youtube.com/watch?v=lN4_-l7FCWk&list=PLRE44FoOoKf7NzWwxt3W2taZ7BiWyfhCp&index=3) en el cual he aprendido a **crear paquetes** de ros2 mediante **python** y **cmake**.

![Terminal creando paquetes](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Septiembre%202022/ros2_pkg_creation.png)

Para ello tendremos que crear una carpeta la cual será nuestro **workspace**, y en esta, crear otra carpeta **src**.

Una vez hecho, abrimos el terminal y nos dirigimos a la carpeta src, en la cual introduciremos los siguientes comandos, dependiendo de si queremos crear el paquete usando **cmake** o **python**

Usando cmake:

```bash
ros2 pkg create --build-type ament_cmake <package_name>
```

Usando python:

```bash
ros2 pkg create --build-type ament_python <package_name>
```

Posteriormente, deberemos dirigirnos a nuestra carpeta de **workspace** y construir nuestros paquetes usando **colcon**:

**AVISO:** Si no tenemos colcon instalado, deberemos instalarlo con el comando:

```bash
sudo apt install python3-colcon-common-extensions
```

```bash
colcon build
```

Una vez construidos los paquetes, deberemos introducir el siguiente comando para poder usar estos:

```bash
source install/setup.bash
```

Para comprobar que podemos usar estos paquetes, podemos usar:

```bash
ros2 run my_package my_node
```

Recibiendo diferentes respuestas dependiendo de si el paquete se creó usando cmake o python:

Respuesta con cmake:
```
hello world my_package package
```

Respuesta con python:
```
Hi from my_package.
```

## **- 5 Septiembre**

#### **-> FPGAs**

Hoy he completado los **temas 9, 10 y 11** del [Tutorial de Electrónica Digital para makers con FPGAs Libres](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki), donde he adquirido conocimientos tanto de **pulsadores y entradas** hardware en FPGAs como de **salidas o servos**. Logrando controlar estos últimos mediante sus controladores PWM **(Modulación por ancho de pulso)** y gracias a estos pulsadores.

![Circuito tema 9](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Septiembre%202022/FPGAsTema9circuito.png)

![Circuito tema 10](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Septiembre%202022/FPGAsTema10circuito.png)

Asimismo, también he recordado el concepto de **puerta lógica AND** y su uso para **habilitar circuitos**

![Circuito tema 11](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Septiembre%202022/FPGAsTema11circuito.png)


#### **-> ROS2**

Hoy he completado el **video 4** del [tutorial](https://www.youtube.com/playlist?list=PLRE44FoOoKf7NzWwxt3W2taZ7BiWyfhCp) donde he aprendido los conceptos básicos sobre los **paquetes ejecutables** y los **nodos** practicando con el paquete **turtlesim** en el cual, utilizando los ejecutables **turtlesim_node** y **turtle_teleop_key** podremos, como el nombre del ejecutable indica, teleoperar el movimiento de una tortuga. 

Asimismo, si lanzamos el ejecutable **draw_square** esta tortuga dibujará de manera autónoma un cuadrado en la pantalla.

![Comandos terminator](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Septiembre%202022/ROS2Tema4terminator.png)

![Tortuga cuadrado](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Septiembre%202022/ROS2Tema4cuadrado.png)

Para realizar esto, utilizamos los siguientes comandos:

**Para mostrar la tortuga en pantalla:**
```bash
ros2 run turtlesim turtlesim_node
```

**Ahora en otro terminal, para controlarla con el teclado:**
```bash
ros2 run turtlesim turtle_teleop_key
```

**Ahora en otro terminal, si queremos que dibuje un cuadrado:**
```bash
ros2 run turtlesim draw_square
```


## **- 15 Septiembre**


#### **-> FPGAs (Raspberry Pi 4)**

Gracias a mi mentor, obtengo un kit de desarrollo de **Raspberry Pi 4**, adentrándome un poco más en este "mundillo".

Asimismo, como primer paso para empezar a desarrollar en la Raspberry Pi, necesitaré instalar el sistema operativo **RaspberryOS**, el cual se puede obtener en [este link](https://www.raspberrypi.com/software/)

Una vez descargada la imagen del sistema operativo, necesitaremos instalarla en la **MicroSD** de la Raspberry Pi mediante el **Raspberry Pi Imager**

![Instalando la imagen en la MicroSD](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Septiembre%202022/instalando%20sistema%20operativo%20en%20rasp.png)

Una vez instalada correctamente, nos saldrá el siguiente mensaje:

![Instalación realizada](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Septiembre%202022/raspberrypiossuccess.png)


## **- 17 Septiembre**

#### **-> Montar mi propio equipo | Paso 1: Desmontar un equipo obsoleto**

En una de las primeras reuniones con mi mentor, establecimos como uno de mis primeros objetivos el de **montar mi propio equipo** en el cual trabajaré durante este año. 

Asimismo, si quiero montar un ordenador por mi propia cuenta, necesitaré familiarizarme con los componentes de este y su forma de montaje. Por lo tanto, he procedido a desmontar uno de mis antiguos equipos el cual estaba obsoleto.

![PC montado](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Septiembre%202022/Desmontar%20PC/pcMontado.jpeg)

Como se puede observar en la imagen anterior, una vez abierta la tapa del PC, procedo a desmontarlo pieza a pieza:

- Retiro la **unidad de lectura de discos y CDs**

![Unidad de CD](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Septiembre%202022/Desmontar%20PC/UnidadDisco.jpeg)

- Retiro la **tarjeta de memoria RAM**

![Memoria RAM](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Septiembre%202022/Desmontar%20PC/RAM.jpeg)

- Retiro el **disco duro**

![Disco duro](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Septiembre%202022/Desmontar%20PC/discoDuro.jpeg)

- Retiro la **tarjeta gráfica**

![Tarjeta gráfica](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Septiembre%202022/Desmontar%20PC/discoDuro.jpeg)

- Retiro la **tarjeta de red**

![Tarjeta de red](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Septiembre%202022/Desmontar%20PC/tarjeta%20red.jpeg)

- Retiro los **ventiladores**

![Ventilador 1](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Septiembre%202022/Desmontar%20PC/ventilador.jpeg)

![Ventilador 2](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Septiembre%202022/Desmontar%20PC/ventilador2.jpeg)

- Retiro la **placa base**

![Placa base](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Septiembre%202022/Desmontar%20PC/placabase.jpeg)

Finalmente, podemos observar el equipo totalmente desmontado:

![PC desmontado](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Septiembre%202022/Desmontar%20PC/pcdesmontado.jpeg)










