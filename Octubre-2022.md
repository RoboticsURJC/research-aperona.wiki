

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