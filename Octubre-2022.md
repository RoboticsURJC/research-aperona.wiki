

## **- 1 Octubre**

#### **-> Aprendiendo a programar en C**

Debido a la imperiosa necesidad en el campo de la robótica de programar en C y aprovechando el temario de la asignatura de **Sistemas Operativos** de mi grado, he comenzado a aprender el **lenguaje de programación C** realizando algunos [ejercicios y programas de prueba](https://github.com/RoboticsURJC/research-aperona/tree/main/aprendiendo%20C):

**- holamundo:** Programa de iniciación en C holamundo.

**- infopal:** Programa que da información sobre un string introducido

**- cambiarVocales:** Programa que sustituye una letra de un string por otra

**- ejercicioListas:** Programa que, dada una lista de palabras, filtra realmente cuales son palabras y las ordena con un algoritmo de Insertion Sort:

```C
char** insertionSort(char *palabras[], int index){

    int i = 1;
    while (i < index){
        int j = i;
        while ((j > 0) && (palabras[j-1] > palabras[j])){
            palabras[j] = palabras[j - 1];
            j--;
        } 
        i++;
    }

    return palabras;
}
```
Algoritmo de Insertion Sort en C

**- linkedlist:** Programa que implementa una lista enlazada en cabeceras con todas las funciones pertinentes



## **- 6 Octubre**

#### **-> Proyecto: Identificador de caras usando PiCamera y PiCamera Noir**

Comienzo mi primer proyecto personal, el cual consistirá en crear un algoritmo de Inteligencia Artificial en Python capaz de identificar caras de una imagen, ya sea adjuntada o captada en directo. Asimismo, para esta segunda opción, usaré la PiCamera y PiCamera Noir, realizando un trabajo de investigación sobre sus prestaciones con estos algoritmos. 

El proyecto se dividirá en las **siguientes etapas**:

**- Etapa 1:** Documentación e investigación sobre la PiCamera y PiCamera Noir (__Tiempo estimado__: 2 días)

**- Etapa 2:** Desarrollo del algoritmo usando **Machine Learning** (__Tiempo estimado__: 1 - 2 semanas)

**- Etapa 3:** Implementación del algoritmo de ML en las PiCamera y PiCamera Noir y pruebas (__Tiempo estimado__: 2 días)

**- Etapa 4:** Desarrollo del algoritmo usando **Deep Learning** (__Tiempo estimado__: 1 - 2 semanas)

**- Etapa 5:** Implementación del algoritmo de DL en las PiCamera y PiCamera Noir y pruebas (__Tiempo estimado__: 2 días)

**- Etapa 6:** Recopilación de resultados y elaboración de conclusiones (__Tiempo estimado__: 2 días)


## **- 7 Octubre**

#### **-> Proyecto: Identificador de caras usando PiCamera y PiCamera Noir**

##### **- Etapa 1:** Documentación e investigación sobre la PiCamera y PiCamera Noir

Comienzo la primera etapa obteniendo documentación sobre la PiCamera. Después de consultar numerosas páginas web, voy a utilizar la documentación de [picamera.readthedocs.io](https://picamera.readthedocs.io/en/release-1.13/) 

##### **- Etapa 1 - Parte 1:** Instalación de PiCamera

Comienzo la preparación del proyecto con la instalación del software necesario para trabajar con PiCamera. 

Al trabajar desde la Raspberry Pi, como estamos usando la distro de Raspbian, es muy probable que ya tengamos instalado el software necesario para utilizar la PiCamera, podremos comprobarlo con el siguiente comando:

```bash
python3 -c "import picamera"
```

En el caso de que todo salga bien y no nos muestre error alguno, podremos empezar a trabajar con nuestra PiCamera.

Por el contrario, si no lo tenemos instalado, deberemos introducir lo siguiente en nuestro terminal:

```bash
sudo apt-get update
sudo apt-get install python3-picamera
```

De esta forma, instalaremos el software necesario para trabajar con PiCamera en python3


## **- 10 Octubre**

##### **- Etapa 1 - Parte 2:** Conexión de PiCamera a Raspberry Pi

En cuanto a la conexión de la PiCamera a la Raspberry Pi, necesitaremos conectarla a su puerto de la forma siguiente:

![conexion PiCamera](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Octubre%202022/conexion_piCamera.jpg)

**TODO: Poner foto de conexion mia**


##### **- Etapa 1 - Parte 3:** Funciones de PiCamera en código

Si queremos utilizar la PiCamera, deberemos importarla en nuestro código de la siguiente forma:

```python3
from picamera import PiCamera
```

Asimismo, una vez importado, podremos crearnos una instancia de tipo PiCamera y realizar diversas funciones con esta:

```python3
camera = PiCamera()
camera.resolution = (1024, 768)  #-- Podemos modificar la resolución de la PiCamera

camera.start_preview() #-- Para preparar la PiCamera

camera.capture('test.jpg') #-- Captura una imagen

camera.capture('test.jpg', resize=(320, 240)) #-- Captura imagenes y las cambia la resolución
```


## **- 11 Octubre**

#### **-> Aprendiendo a programar en C**

He continuado con mi aprendizaje en el lenguaje de programación de C, practicando y familiarizándome con los procesos.
De esta forma he realizado algunos programas de prueba y ejercicios de mi asignatura de Sistemas Operativos para practicar.

Estos programas los adjunto [aqui](https://github.com/RoboticsURJC/research-aperona/tree/main/aprendiendo%20C/procesos) 

**- execl y execv:** Familiarización con las llamadas al sistema exec

**- fork0 y fork1:** Familiarización con fork

**- wait:** Familiarización con esperas entre procesos padres e hijos

**- ej1:** Ejercicio para practicar con el fork y los PID

**- ej2_shell:** Programa minishell que ejecuta los comandos que se le pasen como argumentos __(Aún por terminar)__


## **- 12 Octubre**

#### **-> Aprendiendo a programar en C**

Termino el ej2_shell, quedando el código completo de la siguiente forma:

```C
#include <stdlib.h>
#include <stdio.h>
#include <err.h>
#include <sys/types.h>
#include <unistd.h>
#include <string.h>


int
main(int argc, char *argv[]){

    char bin_dir[1024] = "/bin/";
    
    if (argc == 1)
        err(EXIT_FAILURE, "ERROR: Usage is ./ej2 [command] [arg1] ... [argN]");
        
    argc--;
    argv++;
    strcat(bin_dir, argv[0]);
      
    switch(fork()){
        case -1:
            err(EXIT_FAILURE, "fork failed!");
        case 0:
            printf("I am child \n");
            execl(bin_dir, argv[0], argv[1], NULL);
        default:
            printf("Child created \n");
    }
    
    
    exit(EXIT_SUCCESS);
}

```


## **- 13 Octubre**

#### **-> Aprendiendo Scripts**

He comenzado a aprender los conceptos básicos sobre Shell Scripting, comenzando por el uso de un script y la creación de un alias.

En cuanto a uso de un Script, nos bastará con ejecutarlo con los parámetros pertinentes para que funcione. Es decir, si el script que vamos a utilizar necesita dos parámetros, deberemos ejecutarlo de la siguiente forma:

```bash
./myscript param1 param2
```

Asimismo, si queremos que este script tenga un alias para mayor comodidad a la hora de utilizarlo, deberemos guardar su alias y tanto su dirección como el formato de empleo en el fichero .bashrc.

Un ejemplo de ello utilizando el Script de mi asignatura de Sistemas Operativos indent.sh:

```
# Mis alias

alias my_indent='./home/aperona/scripts/indent.sh ' $1
```

De esta manera, cada vez que queramos emplear el Script anterior, sólamente necesitaremos llamar a su alias con el formato pertinente.



## **- 14 Octubre**

#### **-> Aprendiendo a programar en C**

Continuo con mi aprendizaje del lenguaje C aprendiendo el uso de **ficheros**, y para practicar me creo un pequeño programa que copia el contenido de un fichero en otro fichero, idénticamente como hace el comando **cp**.

- [mycp.c](https://github.com/RoboticsURJC/research-aperona/blob/main/aprendiendo%20C/ficheros/mycp.c)


```C
#include <stdlib.h>
#include <stdio.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <err.h>
#include <unistd.h>



enum{Bufsize = 8 * 1024};


int
main(int argc, char *argv[]){

    
    int fdin;
    int fdout;
    
    int nr;
    
    char buf[Bufsize];


    if (argc != 3)
        errx(1, "Usage: %s [file1] [file2]", argv[0]);
        
    fdin = open(argv[1], O_RDONLY);
    
    if (fdin < 0)
        err(EXIT_FAILURE, "cant open %s", argv[1]);
        
    fdout = open(argv[2], O_WRONLY | O_CREAT | O_TRUNC, 0640); //Si queremos añadir cosas, 0_APPEND
    
    if (fdout < 0)
        err(EXIT_FAILURE, "cant open %s", argv[2]);
    
    
    while ((nr = read(fdin, buf, Bufsize)) != 0){
        
        if (nr < 0)
            err(EXIT_FAILURE, "cant read");
    
        if (write(fdout, buf, nr) != nr)
            err(EXIT_FAILURE, "cant write");
    }
    
    close(fdin);
    close(fdout);

    exit(EXIT_SUCCESS);
}
```

## **- 19 Octubre**

#### **-> Nueva instalación de ubuntu 20.04.5 LTS y configuración**

Debido a fallos con mi anterior versión de Ubuntu, realizo de nuevo una instalación de Linux en mi PC con doble arranque (Mitad Windows, mitad Linux)

##### **Paso 1:** Instalar la imagen de Ubuntu 20.04.5 LTS en un Pen-Drive

 Necesitaremos descargar la imagen de la versión de Ubuntu de escritorio que queramos tener en nuestro PC, en mi caso, he escogido Ubuntu 20.04.5 LTS

 Lo descargamos de [https://releases.ubuntu.com/focal/](https://releases.ubuntu.com/focal/)

 ![Descarga de ubuntu](https://github.com/RoboticsURJC/research-aperona/blob/main/wiki/imagenes/Octubre%202022/descargar_ubuntu.png)

 Una vez descargado, meteremos la imagen en un Pen-Drive con capacidad. El que he utilizado tiene 16 GB


##### **Paso 2:** Reiniciamos el equipo con el Pen-Drive conectado

Una vez tengamos nuestra imagen en el Pen-Drive que hayamos escogido, reiniciamos con el Pen-Drive introducido 


#### **-> Proyecto: Identificador de caras usando PiCamera y PiCamera Noir**

**- Etapa 2:** Desarrollo del algoritmo usando **Machine Learning**

**Paso 1:** Instalación de herramientas requeridas

Para esta parte del proyecto, necesitaremos de las herramientas **jupyter notebook** para la creación de los diversos bloques de código y asimismo, para el algoritmo en Python, necesitaremos la librería **opencv**

Ambas herramientas las podremos instalar desde el terminal con los correspondientes comandos:

```bash
sudo apt install jupyter-notebook
```

```bash
sudo apt install libopencv-dev python3-opencv
```

Además, más tarde necesitaremos la librería **Tensorflow**, por lo que la vamos a ir instalando, esta vez utilizaremos pip

```bash
pip install --upgrade tensorflow
```


## **- 26 Octubre**

#### **-> Proyecto: Identificador de caras usando PiCamera y PiCamera Noir**

**- Etapa 4:** Desarrollo del algoritmo usando **Deep Learning** 

Realizo el algoritmo de Deep Learning para reconocimiento de caras. 

Este algoritmo va a estar basado en **MTCNN** (Multi-Task Cascaded Convolutional Networks), por lo que crearemos un modelo detector MTCNN tal que:

```python
mtcnn = MTCNN(
            select_largest = True,
            min_face_size  = 20,
            thresholds     = [0.6, 0.7, 0.7],
            post_process   = False,
            image_size     = 160,
            device         = device
        )
```

siendo device = 'cpu'

De esta forma calcularemos las propiedades: boxes, probs, landmarks usando la función 'detect' del objeto mtcnn creado. Esto lo emplearemos para recuadrar las caras detectadas.

Asimismo, usando las boxes y las landmarks, logramos encontrar las caras detectadas y las recuadramos en un rectángulo.


**- Etapa bonus:** Desarrollo del algoritmo usando **Deep Learning** para imágenes tomadas en Web Cams

Para testear este algoritmo, emplearemos una web cam para tomar las imágenes a tratar.

Esto se traducirá en nuestro algoritmo de la siguiente manera:

```python
cap = cv2.VideoCapture(0)

leido, frame = cap.read()

if leido == True:
    #--cv2.imwrite("foto.png", frame)
    print("Foto tomada correctamente")
else:
    print("Error al acceder a la cámara")
```

En el código anterior, podemos ver como creamos un objeto para la captura de la cámara y comprobamos que se ha leído bien el frame tomado por esta.






 

