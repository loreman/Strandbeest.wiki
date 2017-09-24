# Electronic Strandbeest

## Repositorio

[Github repo](https://github.com/loreman/Strandbeest)

## Introducción

Hace algo más de un año vi algo similar en Youtube, y me propuse hacer mi propia interpretación cuando tuviera un poco de tiempo y el material necesario. Hay que tener en cuenta que es la primera iteración, tiene muchos puntos de mejora, y me he adaptado a lo que tenía por casa en ese momento. Soy consciente de muchas carencias, pero es un punto de partida para seguir evolucionándolo. Además de eso, también tengo algunas ideas que iré publicando sucesivamente en cuanto pueda ponerlas en práctica.

Esto es tan sólo una guía un poco por encima de cómo hacerlo, pero cada persona lo puede adaptar a lo que tenga más a mano.

## Material

### Para el robot:

* Un mini strandbeest. Se supone que puede valer cualquiera, pero yo usé [éste](https://es.aliexpress.com/item/DIY-Puzzle-Wind-Powered-Walker-Walking-Strandbeest-Assembly-Powerful-model-Toy-Children-Gift-Drop-Shipping/32686339949.html).
* Una placa PCB perforada para prototipos (de unos 9x8 cm).
* Un arduino nano o similar.
* Un módulo transceptor de radiofrecuencia NRF24L01.
* Un módulo driver de motores L9110S.
* Dos microservos tipo SG-90, que vamos a hackear para conseguir rotación contínua.
* Un buzzer de 5v (opcional).
* Un led rojo y su resistencia asociada de 180 ohmios (opcionales).
* Cuatro baterías Li-ion de 3,7V nominales. En realidad bastaría con 3 y se generaría menos calor. Es una mejora necesaria, pero habría que rehacer el portabaterías porque perderíamos base para instalar los motores. También nos obligaría a hacer algún ajuste en el circuito de alimentación.
* Un portabaterías impreso en 3D (ver más abajo en enlaces).
* Un regulador LM317.
* Un regulador 7805.
* Tres condensadores de 0,1 uF, yo los he usado electrolíticos (ojo con la polaridad).
* Una resistencia de 240 ohmios.
* Una resistencia de 1K5 ohmios.
* Un interruptor.
* Terminal de dos pines para entrada de alimentación.
* Conectores hembra para hacer los zócalos de los módulos y el arduino.
* Silicona caliente.

### Para el controlador:

* Una breadboard para montar el circuito (por el momento la tengo así, en realidad es otro proyecto por sí mismo).
* Un arduino nano o similar.
* Un módulo transceptor de radiofrecuencia NRF24L01.
* Un joystick tipo Playstation 2 [de Sparkfun](https://www.sparkfun.com/products/9032) con [su pcb](https://www.sparkfun.com/products/9110). En realidad vale cualquiera similar si se tiene en cuenta que puede variar la ordenación de los pines.
* Algunos cables para hacer las conexiones.
* Yo lo he alimentado con una powerbank de 5v conectada al puerto USB del arduino.


## Electrónica

## Montaje

Los pasos para tener el soporte son los siguientes:

### Paso 1: 

### Paso 2: 

### Paso 3: 


## Vídeo

Puede verse al robot en movimiento en este **vídeo de Instagram** que me grabaron cuando lo llevé de visita a la oficina.

[![Click to see the Instagram video](https://scontent-mad1-1.cdninstagram.com/t51.2885-15/e15/21568705_131963320763946_2362584419161604096_n.jpg)](https://www.instagram.com/p/BY9BHmCFaCG/)

## Créditos
* Heinz Spiess, autor de [Flexing battery holders with integrated spring](https://www.thingiverse.com/thing:456900).
* Juan González Gómez (obijuan), a quien he fusilado la estructura de esta wiki.

## Autor
[Rafael López Verdejo](https://github.com/loreman)

## Licencia
* **Código**: [licencia GPL](https://github.com/loreman/Strandbeest/blob/master/LICENSE)
* **El resto de material**: Imágenes, textos, diagramas, vídeos... [ Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)

| Código | Resto material
|------|------
| [[https://github.com/loreman/Strandbeest/raw/master/wiki/gnu-gpl.png|width=150px]]  | [[https://github.com/loreman/Strandbeest/raw/master/wiki/attribution-share-alike-creative-commons-license.png|width=150px]]

## Enlaces
* [Flexing battery holders with integrated spring](https://www.thingiverse.com/thing:456900)

## Noticias
* **24/09/2017**: Publicado el soporte en esta wiki

