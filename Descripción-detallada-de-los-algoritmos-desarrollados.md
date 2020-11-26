***
# Introducción
***

A continuación se procederá a explicar los algoritmos utilizados en este proyecto, primero considerar que los principales objetivos de este mismo, es hacer un juego al estilo Bomberman, con personajes jugables y bots con inteligencia artificial, un mapa generado por backtracking, pathfinding A*, objetos consumibles, un algoritmo genético y demás



***
### Backtracking
***
El mapa debe de generarse aleatoriamente basado en bloques destruibles y no destruibles, la generación aleatoria podría provocar que se generen zonas cerradas por bloques no destruibles. Primero hay que detallar que la generación del mapa tiene dos partes esenciales, la generación del suelo y la de los bloques interactuables, para la generación de la base, se instancian objetos con el comportamiento de GroundBlock, que les permite detectar si el tienen un bloque encima, y si este es destruible o no,  cuando se llega a la segunda parte se les crea un bloque interactuable encima de ellos e inmediatamente se les indica que ese es su bloque, y qué comportamiento esperan de él.

Terminado el proceso de generación se llama a verificar que no existan zonas cerradas en el mapa, para esto se tiene un conteo de cuales bloques son "caminables" es decir que estén vacíos, o que tengan un bloque destruible, el backtracking explora uno a uno todos los bloques y contando cuantos exploró, si al final exploró la misma cantidad de bloques caminables quiere decir que no  hay zonas cerradas, pero por el contrario,  si  al menos un bloque caminable no fue explorado quiere decir que hubo una zona a la cual fue imposible acceder por lo tanto hay una zona cerrada. Si se detecta este error se indica al mapa que borre todos los bloques interactuables con el método reset, de los bloques del suelo.

```
public class GroundBlock : MonoBehaviour
{

    public Block block;
    public GameObject blockObject;
  

    public void Reset()
    {    
        if(blockObject??false)
            Destroy(blockObject);
    }
}

```
Este es el código empleado para el bactraking

```
  private int BackTrackingAux(int BlockNumber, int cont) {

        if (IsSide(BlockNumber)) return cont; //pregunta si está en un borde
        var blockInfo= Graph.getNode(BlockNumber).GetComponent<GroundBlock>();// obtiene la información del bloque del suelo

        if (visitedNodes.Contains(BlockNumber)) return cont; //verifica que el bloque actual no haya sido explorado
        if (blockInfo.block != null)                                      //verifica si contiene un bloque
            if (!blockInfo.block.isDestructible ) return cont;          //verifica que si es destruible no cuente más
        
        visitedNodes[cont] = BlockNumber;                            //Agrega el nuevo bloque
        cont++;                                                      //suma al conteo de explorados
//Referencia quien está arriba abajo.....
        var blockUp    = DetectWalkable(BlockNumber, Values.UP);
        var blockDown  = DetectWalkable(BlockNumber, Values.DOWN);
        var blockLeft  = DetectWalkable(BlockNumber, Values.LEFT);
        var blockRight = DetectWalkable(BlockNumber, Values.RIGHT);
            
//Explora de manera recursiva el bloque arriba abajo, izquierda y derecha
        if (blockUp    > 0)    cont = BackTrackingAux(blockUp   , cont);
        if (blockDown  > 0)    cont = BackTrackingAux(blockDown , cont); 
        if (blockLeft  > 0)    cont = BackTrackingAux(blockLeft , cont);
        if (blockRight > 0)    cont = BackTrackingAux(blockRight, cont);




        return cont;

    }
```




***
### A*
***




***
### Power Ups
***

***
### IA
***


***
### Algoritmo Genético
***
