# ¡Bienvenid@ a MadokaMagica Wikia! 

## Tabla de contenidos.

* [Introducción.](#introducción)
 * [Introducción al juego.](#introducción-al-juego)
* [Características.](#características)
 * [Notas sobre el juego.](#notas-sobre-el-juego)
* [Documentación](#documentación)
 * [Clases](#clases)
* [Copyright.](#copyright)
 * [Autores y derechos de imagen.](#autores-y-derechos-de-imagen)


## Introducción.
### Introducción al juego.
El juego está basada en la serie de animación Puella Magi Madoka Magica (_魔法少女まどか☆マギカ?_ _Mahō Shōjo Madoka Magica_ en japonés), donde una serie de chicas son convertidas en chicas mágicas que pelean contra brujas. 

Básicamente, el juego MadokaMagica es de tipo _infinite runner_, en el que además de toparnos con la dificultad añadida de no caer de las plataformas, debemos alcanzar los diferentes kyubeys y durar el máximo tiempo posible para obtener una mayor puntuación. 

## Características.
### Notas sobre el juego.
> Implementaciones hechas hasta la fecha:
* Animaciones _stand, jumping, walking_.
* Salto implementado como evento táctil. 
* Prefabs de los diferentes componentes que se ven en las escenas. 
* Generador automático de baldosas de tres niveles.
* Reajuste de resolución automático según el tipo de pantalla de dispositivo.
* Seguimiento de la cámara al personaje.
* Destrucción automática de baldosas para liberar memoria.
* Generación automática de personaje secundario.
* Destrucción del personaje al caer al vacío.
* Sistema de puntuación del personaje.
* Sistema de detección de caída del personaje al vacío. 
* Fondo efecto scroll parallax de 4 niveles.
* 3 sonidos distintos para el salto del personaje, uno para botones y otro para personaje secundario al ser alcanzado, y música ambiente. 
* Cámara secundaria GameOver implementada.
* Creación de una primera escena a modo de portada del juego.
* Implementada animación final de GameOver.
* Implementado la puntuación reccord, que registra la puntuación máxima obtenida.
* Implementado serialización de las puntuaciones a ficheros.

## Documentación.
### Clases.
> ActivarGameOver.cs

Cuando el personaje muere, activa la cámara GameOver.

> AspectUtility.cs

Script no propio que redimensiona el juego a la pantalla del dispositivo. Lo hacemos con una relación 16:9.
[Aquí](http://wiki.unity3d.com/index.php?title=AspectRatioEnforcer) el enlace original.

> Destructor.cs

Destruye gameObjects. Usando colisionadores laterales/inferiores que instancian este script, destruímos todos los objetos con los que se choca. En el caso de ser el personaje principal, se destruye y se notifica de que ha muerto.
> GameState.cs

Script que se implementa en un gameObject, otorgándole la condición de estático, y sin perderse entre escenas, ni diplicarse. A través de este objeto implementamos métodos que son necesarios que se mantengan en segundo plano, como el registrar en un fichero una nueva puntuación reccord mayor a la existente, o cualquier dato de un posible menú que se pueda implementar.

> Generador.cs

En cuanto se le notifica al objeto que instancia este script que nuestro personaje está andando, comenzarán a generarse las plataformas/objetos animados. Mientras el personaje siga vivo y corriendo, se generarán elementos en los ejes de coordenadas marcados desde la paleta de Unity. Si el personaje muere, la generación se interrumpe.

> Kyubey.cs

Controla el comportamiento del objetos animados que aparecen en escena. Aparecen con cuerpo, el cual desaparece al entrar en contacto con algún conlisionador. Esto permite poder generarlos desde el aire, hasta que acaban posándose sobre las plataformas automáticamente. Los que caen al vacío se destruyen con colisionadores que instancian el script Destructot.cs.
Sin embargo, si entran en contacto con el personaje principal, éste conseguirá puntos extra (default = 4).

> Madoka.cs

Clase que rige el comportamiento del personaje principal. En ella se evalúan ciertos requisitos que tiene que tener el personaje para poder saltar, como puede ser el que esté necesariamente en contacto con el suelo para saltar, mediante una Layer Mask.
Si el personaje está parado, los generadores no se iniciarán. Al primer clic, el personaje comienza a moverse. Con los clics siguientes, simplemente saltará. Cuando se mueve, al personaje se le aplica una velocidad, que es lo que hace que la escena se mueva, mientras le sigue la cámara.
A su vez, desde esta clase, se notifica a las otras de estos cambios de comportamiento, y según estos cambios, se cargarán en pantalla los diferente animaciones.

> NotificationCenter.cs

Clase no propia y fundamental para notificar los cambios de comportamiento en objetos de la escena a otros objetos de la misma escena. Es empleado, por ejemplo, a la hora de avisar a los demás gameObjetcs que se activen, o se detengan, cuando el personaje se muere, que aumente la puntuación a medida de que una baldosa ha sido tocada, etc. 
La clase se puede ver [aquí](http://wiki.unity3d.com/index.php?title=NotificationCenter).

> Play.cs

Evalúa las escenas que se van a cargar según los botones que pulsamos, y mediante SceneManager. Los botones tienen asignados ciertos tags, que permiten evaluar el comportamiento según su tag.

> Punto.cs

Incrementa un punto en el marcador si el personaje principal ha tocado una baldosa. Es un script que va instanciado en cada baldosa del juego e incrementan el valor del marcador (default = 1) mediante NotificationCenter, avisando a la clase Puntuación.

> Puntuacion.cs

Script que va sumando los puntos obtenidos, y los muestra en el marcador. 

> Scroll.cs

Maneja el comportamiento de las texturas del fondo, creando efecto scroll parallax de 4 niveles distintos. Si el personaje está quieto o se muere, el efecto parallax se detiene. 
El efecto parallax se consigue moviendo, a diferentes velocidades, las texturas en bucle.

> SeguirPJ.cs

Instanciado por la cámara. Persigue al personaje una vez éste comienza a desplazarse, con un margen de diferencia, haciendo que el personaje se vea en el lado izquierdo de la pantalla. 

> ValoresCamaraGameOver.cs

Tiene los valores que van a ser usados en la cámara de GameOver, como los textos, o los sonidos. 

## Copyright.
### Autores y derechos de imagen. 

* Videojuego.
 * [Personaje de Madoka.](http://konbe.deviantart.com/gallery/?catpath=/)
 * [Plataformas.](http://www.spriters-resource.com/)
 * [sonifucsion wikia.] (http://vignette2.wikia.nocookie.net/sonicfusion/images/9/92/Puella_Magi_Madoka_Magica_-_Logo.png/revision/latest?cb=20130514080346&path-prefix=es)
 * [Decretum 【Soft 8-bit】](https://www.youtube.com/watch?v=hQ9dwLE-Dt0)
 * [【Music Box/オルゴール】Sis Puella Magica - 魔法少女まどか☆マギカ](https://www.youtube.com/watch?v=XBOTH0hKAy4)
 * [freesound.org](http://www.freesound.org/)
* Wikia.
 * [goshman (tumblr)](http://goshman.tumblr.com/post/66454495565/i-decided-to-make-a-masterpost-of-all-the).
 * [fanart.tv](https://fanart.tv/fanart/tv/219181/clearart/puella-magi-madoka-magica-50166f7a32a15.png).


