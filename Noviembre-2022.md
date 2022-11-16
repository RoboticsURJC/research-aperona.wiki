
## **- 11 Noviembre**

Tras una charla con mi mentor sobre el rumbo que estaban tomando mis investigaciones, decido virar el tema principal de estas hacia la ciberseguridad en robots. De esta forma necesitaré formarme mucho más detenida y profundamente en el campo de Sistemas Operativos Robóticos, en este caso, ROS2 y sus formatos.

Asimismo, leo mi primer **paper** [SROS2: Usable Cyber Security Tools for ROS2](https://aliasrobotics.com/files/SROS2.pdf) que trata sobre el paquete de ROS2 llamado **SROS2**, el cual contiene una recopilación de herramientas tanto para analizar la seguridad de los robots como para crear algoritmos seguros para estos y para garantizar la seguridad en las **conexiones DDS** (Data Distribution Service) características de ROS2. Todo esto acorde al **modelo DevSecOps**, en el cual la seguridad se toma en cuenta desde el principio del desarrollo del algoritmo.


## **- 12 Noviembre**

Echo un vistazo al código de la **API** (Application Progam Interface) del paquete SROS2 escrito en python. [Código aquí](https://github.com/ros2/sros2/tree/rolling/sros2/sros2)

Analizo los ficheros [_artifact_generation.py](https://github.com/ros2/sros2/blob/rolling/sros2/sros2/api/_artifact_generation.py) y [_policy.py](https://github.com/ros2/sros2/blob/rolling/sros2/sros2/api/_policy.py) generándome varias dudas como la creación de enclaves en este primero. 

## **- 13 Noviembre**

### **-> ROS2: Instalación**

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

![claves de ros](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/clavegpgros.png)

Asimismo, añadimos el repositorio a nuestra source list

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(source /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```

Antes de instalar finalmente ros2, deberemos actualizar apt

```bash
sudo apt update
sudo apt upgrade
```

Finalmente, instalaremos **ros2 humble**

```bash
sudo apt install ros-humble-desktop
``` 

Por último, deberemos configurar nuestro entorno cargando el siguiente script

```bash
source /opt/ros/humble/setup.bash
```

Si queremos que nos cargue el script automáticamente cada vez de iniciamos el equipo, deberemos introducir los siguientes comandos

```bash
echo "/opt/ros/humble/setup.bash" >> ~/.bashrc  #-- Cargamos el comando de setup en el fichero .bashrc
source ~/.bashrc #-- refrescamos el terminal, tambien nos serviria con cerrar el terminal y abrir uno nuevo
```

No obstante, yo generaré un alias en ./bashrc para que cada vez que lo introduzca en la linea de comandos, se active el entorno

Deberemos modificar el fichero ./bashrc y añadir el siguiente comando:

```
alias ros2_activate='source /opt/ros/humble/setup.bash'
```

De esta forma, cada vez que quiera activar el entorno ros2, deberé introducir en la shell el comando "ros2_activate"

![ros2_activate](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/ros2_activate.png)


Por último, probamos que ros2 funciona correctamente con un test de **talker & listener**

![talkerlistener](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/talkerlistener.png)

Vemos que ros2 se ha instalado correctamente


### **-> ROS2: Nodos - Primer contacto**

Comienzo a aprender sobre los nodos y sus sistemas en ROS2.

Empezando por la creación de dos demo_nodes talker y listener escritos en C++ (.cpp)

![demo_nodes_talker_listener](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/demo_nodes_talker_listener.png)

Asimismo, comprobamos su **rqt_graph** con el siguiente comando

```bash
rqt_graph
```

![rqt_graph demo_nodes](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/rqt_graph_demo_nodes.png)

Viendo en este grafo que el nodo Talker y el nodo Listener están conectados y "chateando"


Tras esta prueba, intento recrear el procedimiento usando esta vez el nodo **turtlesim**

```bash
ros2 run turtlesim turtlesim_node
```

Generándose la imagen de una tortuga

![turtlesim_Img](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/turtlesim_node_1.png)

Si miramos su rqt_graph tendremos que solo hay un nodo "/turtlesim"

![rqt_graph_turtlesim_1](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/rqt_graph_turtlesim_1.png)

Asimismo, podemos activar otro nodo para teleoperar la tortuga

```bash
ros2 run turtlesim turtle_teleop_key 
```
![turtlesim_teleopkey](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/turtlesim_node_teleopkey.png)

De esta forma, podremos teleoperar a la tortuga mediante el teclado

![turtlesim_moving](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/turtlesim_node_moving.png)

Posteriormente, observamos su rqt_graph

![rqt_graph_turtlesim_teleopkey](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/rqt_graph_turtlesim_node_teleopkey.png)

Si vemos su rqt_graph, vemos que hay dos nodos /turtlesim y /teleop_turtle conectados, enviándose información sobre la velocidad, el status y la rotación de la tortuga.


### **-> ROS2: Workspaces - Primer contacto**

Para comenzar con los Workspaces de ROS2, necesitaremos python3-colcon, por lo que lo instalamos con el comando

```bash
sudo apt install python3-colcon-common-extensions
```

Una vez instalado, iremos a la carpeta **/usr/share/colcon_argcomplete/hook**

```bash
cd /usr/share/colcon_argcomplete/hook
```

Vemos que tenemos un Script **colcon-argcomplete.bash**, este Script lo podemos arrancar automáticamente añadiéndolo en nuestro ./bashrc, no obstante, como ya hice con ros2, crearé un alias para activarlo.

```bash
alias colcon_activate='source /usr/share/colcon_argcomplete/hook/colcon-argcomplete.bash'
```

De esta forma cada vez que quiera usar colcon, deberé activarlo con el comando 

```bash
colcon_activate
```

Para probar que funciona creando un Workspace.

Para ello, creo una nueva carpeta a la cual llamaré **ros2_ws** (Se puede poner el nombre que se desee)

Posteriormente, introduzco los siguientes comandos

![comandos ws](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/colcon_create_ws.png)

Como se puede ver, hay otro Script llamado **setup.bash**, por lo que deberemos ejecutarlo con el siguiente comando:

```bash
source ~/ros2_ws/install/setup.bash
```

(**NOTA:** Más tarde intentaré crearme un alias para hacer el setup en cualquier workspace en cualquier path del equipo)

Finalmente, habremos creado nuestro **Workspace** de ROS2 :smile: 


### **-> ROS2: Creación de mi primer paquete**

Para crear nuestro paquete, deberemos dirigirnos al workspace que hemos creado antes **ros2_ws** y a su directorio **src**

Una vez allí, introduciremos el siguiente comando para crear nuestro paquete

```bash
ros2 pkg create my_robot_controller --build-type ament_python --dependencies rclpy
```

Asimismo, si abrimos nuestro directorio source (Yo lo hago con **Visual Studio Code**), podremos observar un fichero xml del paquete

![fichero xml](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/properties_pkg.png)

Asimismo, deberemos crear un paquete en nuestro workspace ros2_ws con

```bash
colcon build
```

**NOTA:** Si no funciona colcon build, deberemos comprobar la lista de pip3 y mirar la versión de setuptools, si esta es mayor que 58.2.0, deberemos downgradearla con el comando:

```bash
pip3 install setuptools==58.2.0
```

![ejemplo setuptools](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/setuptools.png)

Una vez hecho todo esto, ya seremos capaces de crear nuestros nodos de ROS2 en nuestro nuevo paquete creado


## **- 14 Noviembre**

### **-> ROS2: Creación de mi primer nodo usando Python**

Para empezar, deberemos dirigirnos al Path **/ros2_ws/src/my_robot_controller/my_robot_controller**

Una vez allí, crearemos nuestro primer nodo, yo lo creo de la manera:

```bash
touch my_first_node.py
chmod +x my_first_node.py
```

Posteriormente, nos dirigiremos a src y abrimos nuestro IDE de confianza, yo voy a utilizar Visual Studio Code (**NOTA**: Para VS necesitaremos instalar la extensión de ROS)

Una vez en el IDE, programamos nuestro nodo (my_first_node.py en mi caso), posteriormente analizaré el código creado

Cuando hayamos programado nuestro nodo, deberemos instalarlo, para ello nos dirigiremos a **setup.py** y modificamos su **entry_point**

```python3
entry_points={
        'console_scripts': [
            "test_node = my_robot_controller.my_first_node:main"
        ],
    },
```

Tras configurar el entry_point, nos dirigiremos en un terminal a nuestro workspace (ros2_ws en mi caso) y haremos


```
colcon build
```
Además, llamaremos al Script de setup con

```bash
source ~/ros2_ws/install/setup.bash
```

Finalmente, si queremos ejecutar el nodo, deberemos usar el comando:

```bash
ros2 run  my_robot_controller test_node
```

Si queremos editar el nodo, nos bastará a la hora de recontruir el paquete con el comando

```bash
colcon build --symlink-install
source ~/ros2_ws/install/setup.bash
```

De esta forma los cambios en los nodos se tomarán automáticamente.

De esta forma, editamos nuestro nodo para que cada segundo imprima un Hello y lo volvemos a lanzar, así habremos creado nuestro primer **Nodo Talker**

```python3
#!/usr/bin/env python3

import rclpy  #-- libreria de ROS2
from rclpy.node import Node #-- Importamos clase Node


class MyNode(Node):

    def __init__(self):
        super().__init__("first_node")
        self.counter_ = 0
        self.create_timer(1.0, self.timer_callback)

    def timer_callback(self):
        self.get_logger().info("Hello " + str(self.counter_))
        self.counter_ += 1
        

def main(args=None):
    rclpy.init(args=args)  #-- Empezamos comunicaciones de ros2

    # nodo
    node = MyNode()
    rclpy.spin(node) #-- spin hace que el nodo siga vivo hasta que decidamos matar el proceso

    rclpy.shutdown() #-- cerramos comunicaciones de ros2


if __name__ == '__main__':
    main()
```

![node talker](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/ros2_run_node_talker.png)

Como se puede ver, si lanzamos rqt_graph, vemos que solo hay un nodo, el que hemos creado.

![rqt_graph_node](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/rqt_graph_first_node_run.png)

Asimismo, si queremos ver más información sobre los nodos, tenemos los comandos

```bash
ros2 node list
```

```bash
ros2 node info
```

![ros2 node list y info](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/ros2_node_info.png)


## **- 15 Noviembre**

### **-> ROS2: Conceptos sobre Topics**

Continuando con mi formación sobre ROS2, comienzo a aprender los conceptos básicos sobre los **Topics** en este Sistema Operativo

Primero, probamos de nuevo los dos nodos talker y listener, cada uno en un terminal distinto.

```bash
ros2 run demo_nodes_cpp talker
```

```bash
ros2 run demo_nodes_cpp listener
```

Mostrándonos la siguiente imagen en los terminales donde los ejecutemos:

![topics_talker_listener](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/topics_talker_listener.png)

Asimismo, si vemos su rqt_graph, podremos ver que los dos nodos están conectados por un **Topic** llamado **/chatter**

![topics_chatter_rqt_graph](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/topics_talker_listener_rqt_graph.png)

Esto significa que el nodo Talker va a publicar en el **Topic** Chatter, y a su vez, el nodo Listener se va a suscribir al mismo Topic

Para obtener más información sobre los Topics en consola, tenemos los siguientes comandos:

```bash
ros2 topic list #-- Muestra los topics activos
```

```bash
ros2 topic info #-- Muestra la información de un topic
```


```bash
ros2 interface show #-- Muestra info más detallada sobre conceptos concretos del topic
```

![topics_comandos](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/topics_comandos.png)

También, si queremos saber qué datos se están enviando a un Topic desde el terminal, podemos utilizar el comando

```bash
ros2 topic echo 
```

![topics_echo](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/topic_echo_chatter.png)

En realidad lo que hace este comando es suscribirse a dicho Topic y mostrar por pantalla los datos que se envian a este.


Ahora vamos a probar lo aprendido con el nodo turtlesim

![topics_turtle](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/ros2_topics_turtle.png)

Si vemos su rqt_graph

![topics_turtle_rqt_graph](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/ros2_topics_turtle_rqt_graph.png)

Podemos observar los dos nodos /turtlesim y /teleop_turtle:

- /turtlesim publica en los topics /turtle1/rotate_absolute/_action/status y /turtle1/rotate_absolute/_action/feedback
- /teleop_turtle está suscrito a los topics /turtle1/rotate_absolute/_action/status y /turtle1/rotate_absolute/_action/feedback

- /teleop_turtle publica en /turtle1/cmd_vel
- /turtlesim está suscrito a /turtle1/cmd_vel

Los cuadros /turtle1 y /turtle1/rotate_absolute no logro descifrar a qué Topics pertenecen o qué topics son ya que si listo los topics en el terminal, no aparecen

![topics_list_turtle](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/ros_topics_list_turtle.png)

### **-> ROS2: Primer Publisher con Python**

En este apartado, voy a crear mi primer nodo **Publisher** utilizando el lenguaje de programación **Python**

Antes que nada, nos dirigiremos a nuestro Workspace de ROS2, y dentro de este, a nuestro path **/ros2_ws/src/my_robot_controller/my_robot_controller**

Una vez en el path indicado, creamos nuestro nodo .py, yo lo voy a llamar **draw_cicle.py**, puesto que voy a aprovechar los nodos de turtlesim para que turtlesim dibuje un circulo.

```bash
touch draw_cicle.py
chmod +x draw_cicle.py 
```

Una vez creado, nos vamos a nuestro IDE de confianza y programamos nuestro nodo.

```python3
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist  #-- tipo de mensaje para el pub


class DrawCircleNode(Node):

    def __init__(self):
        super().__init__("draw_circle")
        self.get_logger().info("DrawCircleNode has been started 1")
        self.cmd_vel_pub_ = self.create_publisher(Twist, "/turtle1/cmd_vel", 10)  #-- 10 es el tamaño de cola
        self.timer = self.create_timer(0.5, self.send_velocity_command)
        self.get_logger().info("DrawCircleNode has been started")

    def send_velocity_command(self):
        msg = Twist()
        msg.linear.x = 2.0 #-- velocidad linear
        msg.angular.z =  1.0 #-- velocidad angular
        self.cmd_vel_pub_.publish(msg) #-- publicamos el mensaje


def main (args=None):

    rclpy.init(args=args)

    node = DrawCircleNode()
    rclpy.spin(node)

    rclpy.shutdown()

```

Asimismo, deberemos añadir en nuestro paquete xml las dependencias de otras librerías o imports

```xml
<depend>rclpy</depend>
<depend>geometry_msgs</depend>
<depend>turtlesim</depend>
```

Finalmente, nos dirigiremos a **setup.py** e introduciremos un nuevo entry point

```python3
entry_points={
        'console_scripts': [
            "test_node = my_robot_controller.my_first_node:main",
            "draw_circle = my_robot_controller.draw_cicle:main"
        ],
    },
```

Para acabar, nos iremos al terminal y ejecutaremos los comandos

```bash
colcon build --symlink-install 
source ~/ros2_ws/install/setup.bash
```

Por lo que finalmente, si mostramos turtlesim

![turtlesim_circle](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/turtle_pub_circle.png)

Además, si vemos su rqt_graph

![turtlesim_cicle_rqt_graph](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/turtle_circle_rqt_graph.png)

Vemos que el nodo /draw_cicle está publicando en el topic /turtle1/cmd_vel, del cual está suscrito /turtlesim

## **- 16 Noviembre**

### **-> ROS2: Primer Subscriber con Python**

Tras crear nuestro primer Nodo Publisher en Python, ahora vamos a crear nuestro primer Nodo Subscriber

Por lo que nos dirigiremos a nuestro Workspace **~/ros2_ws/src/my_robot_controller/my_robot_controller** y hacemos

```python3
touch pose_subscriber.py
chmod +x pose_subscriber.py
```

Y nos dirigimos a nuestro IDE de confianza para programar nuestro nodo **pose_subscriber.py**

```python3
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node
from turtlesim.msg import Pose



class PoseSubscriberNode(Node):

    def __init__(self):
        super().__init__("pose_subscriber")
        self.pose_subscriber = self.create_subscription(Pose, "/turtle1/pose", self.pose_callback, 10)

    
    def pose_callback(self, msg: Pose):
        self.get_logger().info(str(msg))

def main(args=None):
    rclpy.init(args=args)

    node = PoseSubscriberNode()
    rclpy.spin(node)

    rclpy.shutdown()
```

Asimismo, añadimos el nuevo nodo en **setup.py**

```python3
entry_points={
        'console_scripts': [
            "test_node = my_robot_controller.my_first_node:main",
            "draw_circle = my_robot_controller.draw_cicle:main",
            "pose_subscriber = my_robot_controller.pose_subscriber:main"
        ],
    },
```

Ahora nos dirigimos al terminal y, en la carpeta de nuestro workspace, introducimos:

```bash
colcon build --symlink-install 
source ~/ros2_ws/install/setup.bash
```

Posteriormente, llamaremos a nuestro nodo con 

```bash
ros2 run my_robot_controller pose_subscriber
```

Ahora, si llamamos a turtlesim_node, obtendremos

![subscriber_turtlesim](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/subscriber_printing.png)

Notando que nuestro nodo va pintando la información que recibe del topic al cual está suscrito

Y si vemos su rqt_graph

![subscriber_turtlesim_rqt_graph](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Noviembre%202022/ros2_pose_subs_rqt_graph.png)

Podemos entender que el nodo /turtlesim está publicando su información de posición en el topic /turtle1/pose, del cual, está suscrito nuestro nodo /pose_subscriber