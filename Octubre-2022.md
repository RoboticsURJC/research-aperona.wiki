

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