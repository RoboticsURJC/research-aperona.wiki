
## **- 11 Noviembre**

Tras una charla con mi mentor sobre el rumbo que estaban tomando mis investigaciones, decido virar el tema principal de estas hacia la ciberseguridad en robots. De esta forma necesitaré formarme mucho más detenida y profundamente en el campo de Sistemas Operativos Robóticos, en este caso, ROS2 y sus formatos.

Asimismo, leo mi primer **paper** [SROS2: Usable Cyber Security Tools for ROS2](https://aliasrobotics.com/files/SROS2.pdf) que trata sobre el paquete de ROS2 llamado **SROS2**, el cual contiene una recopilación de herramientas tanto para analizar la seguridad de los robots como para crear algoritmos seguros para estos y para garantizar la seguridad en las **conexiones DDS** (Data Distribution Service) características de ROS2. Todo esto acorde al **modelo DevSecOps**, en el cual la seguridad se toma en cuenta desde el principio del desarrollo del algoritmo.


## **- 12 Noviembre**

Echo un vistazo al código de la **API** (Application Progam Interface) del paquete SROS2 escrito en python. [Código aquí](https://github.com/ros2/sros2/tree/rolling/sros2/sros2)

Analizo los ficheros [_artifact_generation.py](https://github.com/ros2/sros2/blob/rolling/sros2/sros2/api/_artifact_generation.py) y [_policy.py](https://github.com/ros2/sros2/blob/rolling/sros2/sros2/api/_policy.py) generándome varias dudas como la creación de enclaves en este primero. 

## **- 13 Noviembre**

#### **-> ROS2: Instalación**

Instalo el Sistema Operativo para robots ROS2 con distribución **ROS2 humble** ([link instalación](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html))

Para ello tenemos que comprobar que soportamos **UTF-8**

```bash
locale  # comprobamos

# si no tenemos, exportamos el lenguaje ingles en_US
sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

locale  # verificamos
```

Tras esto, necesitaremos el **Ubuntu Universe Repository**

```bash
sudo apt install software-properties-common
sudo add-apt-repository universe
```

Añadimos la clase GPG de ROS2

```bash
sudo apt update && sudo apt install curl gnupg lsb-release
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
```

Ahora si nos vamos al almacén de claves de ubuntu y hacemos un ls, deberíamos tener la clave gpg de ros



