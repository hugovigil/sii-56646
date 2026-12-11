# Sistemas Informáticos Industriales

Mi repo de **Sistemas Informáticos Industriales** 

- **Autor:** Hugo Vigil Velasco
- **Matrícula:** 56646

## Descripción

Es la practica 1 de la asignatura

Juego de tenis en C++ para dos jugadores en el mismo teclado, hecho con OpenGL y GLUT.
En esta práctica se prepara el entorno de desarrollo en Linux (Git, CMake y Make) y se
da movimiento a las raquetas y a la esfera.

## Controles

- Raqueta izquierda: `w` (arriba) y `s` (abajo)
- Raqueta derecha: `o` (arriba) y `l` (abajo)

## Dependencias

Las siguientes dependencias    

sudo apt install g++ git freeglut3-dev cmake mesa-common-dev libglu1-mesa-dev

## Compilación y ejecución

    cd workspace
    mkdir build
    cd build
    cmake ..
    make
    ./tenis


## Práctica 2: comunicación mediante FIFO

Se añade el programa logger, que crea una tubería con nombre (FIFO) y recibe del juego
un mensaje cada vez que un jugador marca un punto. 

El juego y el logger terminan cuando algún jugador alcanza 3 puntos.

Para ejecutarlo, abrir dos terminales en la carpeta workspace/build. 

En la primera se lanza ./logger y en la segunda ./tenis (el logger siempre primero).

## Práctica 3: comunicación mediante archivo proyectado en memoria

Se añade el programa bot, que controla de forma automática la raqueta izquierda (jugador 1).
El tenis crea el fichero datos.txt y lo proyecta en memoria (mmap). El bot proyecta el mismo
fichero y, leyendo la posición de la esfera y de la raqueta, decide si ésta sube, baja o se queda quieta.

Para ejecutarlo, abrir tres terminales en workspace/build y lanzar por este orden:
./logger, ./tenis y ./bot
La raqueta derecha se sigue controlando con las teclas o y l.


## Práctica 4: arquitectura cliente-servidor con FIFO e hilos

El juego se separa en servidor (lógica, física y marcador) y cliente (dibujo, teclado y bot).
Se comunican con dos FIFO: FIFO_COORDENADAS (servidor a cliente) y FIFO_TECLAS (cliente a servidor).
El servidor recibe las teclas en un hilo (pthread). El logger sigue con el servidor y el bot con el cliente.

## Práctica 5: comunicación mediante sockets

Los FIFO entre cliente y servidor se sustituyen por sockets (clase Socket).
El servidor escucha en el puerto 4000, acepta al cliente, recibe su nombre y le envía las coordenadas.
El cliente pide un nombre, se conecta (127.0.0.1) y envía las teclas al servidor.

Orden de ejecución en workspace/build: ./logger, ./servidor, ./cliente y ./bot
