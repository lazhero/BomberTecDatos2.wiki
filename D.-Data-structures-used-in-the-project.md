### A continuación se explicarán las estructuras de datos utilizadas en este proyecto

***
### Lista Doblemente Enlazada

![](https://prepinsta.com/wp-content/uploads/elementor/thumbs/Introduction-to-Circular-Linked-Lists-onkiack0i5jb0qkns9ufgdrxhqpop7vkj5d6l630n4.png)

***
## ¿Que es una lista doblemente enlazada?
Es una estructura de datos donde estos (sus nodos) poseen una referencia del nodo que los sigue y el que les antecede, por lo cual el movimiento de corrimiento es más dinámico en ambas direcciones.
## ¿Porque la implementamos?
Era necesario en multitud de partes contar con una estructura de datos que permitiera el uso dinámico de multiples datos
ejemplos como: formulación de directorios de archivos, lectura de la metadata, visualización de items, entre muchos más
## ¿Como la implementamos?
Empieza con la clase nodo que contiene una referencia de un nodo adelante y otro atrás de él, tal y como se demuestra a continuación y un campo de información que en este caso es genérica.

```
class DoubleNode {
private:
    T *Data;
    DoubleNode<T> *Front;
    DoubleNode<T> *Back;
}
```


Las listas enlazadas están conformadas por nodos que cumplen estas características, la estructura básica de esta clase es la siguiente
```
class DoubleList {
private:
    DoubleNode<T> *Head;
    DoubleNode<T> *Tail;
    int len;
```

Se puede recorrer la lista entera preguntando por los nodos siguientes o anteriores del nodo actual



```
DoubleNode<T> *pointer = Head;
for(int i=0;i < len; i++){
   pointer= pointer.getNext();

}

```


***

## Grafo

![](https://revistadigital.inesem.es/informatica-y-tics/files/2017/03/Sin-t%C3%ADtulo-1.png)

Un grafo puede definirse como un con un conjunto de datos interrelacionados con un fin lógico, el grafo implementado se utilizó para la creación del mapa sobre el que caminan los jugadores,  a su vez fue utilizado para los distintos algoritmos como a estrella y el backtracking
A matrix can be thought of as a two-dimensional array or an array of arrays.



***