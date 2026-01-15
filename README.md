# Sistema de Análisis de Grafos

Este es un sistema profesional en Java para el análisis y recorrido de grafos. Permite cargar grafos desde archivos de texto, visualizar su estructura, ejecutar recorridos BFS y DFS, y analizar propiedades adicionales como conectividad y ciclos.

##  Características

- **Carga de Grafos**: Soporta grafos dirigidos y no dirigidos desde archivos `.txt`.
- **Detección Automática**: Identifica si el grafo es dirigido o no basado en la simetría de la matriz de adyacencia.
- **Representación Interna**: Utiliza tanto Matriz de Adyacencia como Lista de Adyacencia.
- **Recorridos**:
  - **BFS (Breadth First Search)**: Muestra niveles, padres y estado de la cola.
  - **DFS (Depth First Search)**: Muestra orden de visita y profundidad (recursivo).
- **Análisis Extra**:
  - Detección de ciclos.
  - Conteo de componentes conexas (Grafos No Dirigidos).
- **Comparativa**: Tabla informativa comparando BFS vs DFS.

##  Requisitos

- Java JDK 8 o superior.
- Una terminal/consola.

##  Compilación y Ejecución

Para compilar el proyecto, abre una terminal en la carpeta del proyecto y ejecuta:

```bash
javac *.java
```

Para ejecutar el sistema:

```bash
java Main
```

##  Pantallas
- Menu

<img width="348" height="245" alt="image" src="https://github.com/user-attachments/assets/4eb3bcf9-8054-448d-8746-fcbe07e29522" />

- Mostrar informacion del grafo

<img width="284" height="418" alt="image" src="https://github.com/user-attachments/assets/217f6eb9-d91c-4f01-961c-f1185a153ac7" />

<img width="302" height="355" alt="image" src="https://github.com/user-attachments/assets/2d01f87b-a846-4670-896f-35fc88cf32db" />

- Recorrido BFS

<img width="524" height="393" alt="image" src="https://github.com/user-attachments/assets/feebf30f-d4ff-406c-8dc6-a18db2b89fff" />

<img width="285" height="277" alt="image" src="https://github.com/user-attachments/assets/ca101199-d864-4d1f-92d6-298cb42b0f58" />

- Recorrido DFS

<img width="535" height="321" alt="image" src="https://github.com/user-attachments/assets/e9e43e81-eecb-4751-8ac2-25c8fa5eaa17" />

- Comparar BFS vs DFS

<img width="346" height="204" alt="image" src="https://github.com/user-attachments/assets/097145eb-ee28-49d1-804b-d962d4ff50bf" />





##  Archivos de Entrada

El sistema incluye dos archivos de práctica generados automáticamente:
- `g_nodirigido_matriz.txt`: Ejemplo de grafo no dirigido.
- `g_dirigido_matriz.txt`: Ejemplo de grafo dirigido.

Cada archivo contiene la matriz de adyacencia del grafo. Ejemplo:

```text
0 1 1 0 0 0 0 0 1 0
1 0 1 0 1 1 0 0 0 0
1 1 0 0 0 0 1 0 0 1
1 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 1 0 0 1
0 1 0 0 0 0 0 1 0 0
0 0 1 0 1 0 0 0 0 0
0 0 0 0 1 0 0 0 1 0
0 0 0 0 0 0 0 0 0 0
0 0 0 0 1 0 0 1 1 0
```

##  Ejemplo de Uso

Al ejecutar el programa verá un menú como este:

```text
=========================================
     SISTEMA DE ANALISIS DE GRAFOS
=========================================
1. Usar grafos de práctica
2. Subir mi propio grafo (.txt)
3. Mostrar información del grafo
4. Recorrido BFS
5. Recorrido DFS
6. Comparar BFS vs DFS
7. Salir
=========================================
Seleccione una opción:
```

### Ejemplo de Salida (BFS)

```text
--- Ejecutando BFS desde nodo 0 ---
Cola (paso a paso):
   Cola: [0]
   Cola: [1, 2]
   Cola: [2, 3]
   ...

 Resultados BFS:
Orden de visita: 0 -> 1 -> 2 -> 3
```

## Autor
### [Royel Jima](https://github.com/R0yalCode)
