<!---
La memoria incluirá una portada normalizada con la siguiente información: título en
castellano, título en inglés, autores, profesor director, codirector si es el caso, curso
académico e identificación de la asignatura (Trabajo de fin de grado del Grado en -nombre del grado correspondiente-, Facultad de Informática, Universidad
Complutense de Madrid). Los datos referentes al título y director (y codirector en su
caso) deben corresponder a los publicados en web de TFG, según lo indicado en el
punto 6 de la sección III de esta normativa

Título: CoreWarUCM: Simulador Oficial
Título en inglés: CoreWarUCM: Official Simulator
Autores: ...
Profesores: ...
Curso: 4º (Esperemos que el último xD)
Grado: ...

Mínimo de 35 páginas. Son 25 páginas si es un único estudiante y 5 páginas por cada estudiante adicional.
-->

<!---# Portada castellano


<img src = "https://user-images.githubusercontent.com/47497948/143680557-cbbba8fc-3dff-4e9d-b917-eec07272607f.png" width = "1000" height = "950">

<div style="page-break-after: always;"></div>
-->

<!--# Portada inglés


<img src = "https://user-images.githubusercontent.com/47497948/143680613-50a7a0cc-d405-40e0-b6f0-a36dfb45b513.png" width = "1000" height = "950">

<div style="page-break-after: always;"></div>

-->

# Dedicatoria y Agradecimientos

Work in progress

<!---
    La memoria debe incluir la descripción detallada de la propuesta hardware/software
-->

# Resumen
El objetivo principal es _gamificar_<sup>[(1)](#not1)</sup> y, en la medida de lo posible, mejorar el juego [CoreWar](https://es.wikipedia.org/wiki/Core_War) mediante **Unity**. 

Nuestra idea principal es actualizar y desarrollar contenido adicional para el juego, debido a que actualmente lo encontramos un poco anticuado y queremos que el juego brille por sí solo, es decir, que sea atractivo no solo por la publicidad y la organización que recibe por parte del equipo que promueve su uso para torneos o para enseñar conceptos básicos de programación en ensamblador (entro otros), sino que sea capaz de atraer más gente porque _a priori_ pueda atraer a más gente por sus mecánicas.

Repositorio de [**CoreWarUCM: Simulador oficial**](https://github.com/CoreWarUCM/Simulator)

<font size = 2> Palabras clave </font>
    
    Insertar aquí las palabras clave: ciberseguridad, corewar, unity, simulador...

# Índice
- [Capítulo 1 - Introducción](#1intro)
    - [1.1 Motivación](#1-1mot)
    - [1.2 Objetivos](#1-2obj)
    - [1.3 Plan de trabajo](#1-3plan)
- [Capítulo 2 - Desarrollo](#2dev)
- [Capítulo 3 - Otros capítulos](#3others)
- [Capítulo 4 - Resultados](#4res)
    - [4.1 Discusión crítica](#4-1disc)
    - [4.1 Conclusiones](#4-2concl)
    - [4.1 Posibles mejoras](#4-3mej)
- [Bibliografía](#fin-bib)
- [Apéndices](#fin-ape)

<!--- 
    Incluir un resumen y una lista de no más de 10 palabras clave para su búsqueda bibliográfica, ambos en castellano e inglés,
-->

# <a name = "1intro"></a>Capítulo 1 - Introducción

Durante el desarrollo de la carrera y, a lo largo de los años, nos hemos ido encontrado con multitud de tareas, materias y conocimientos nuevos que han ido enriqueciendo cada una de nuestras habilidades como desarrolladores. Esto ha sido posible también gracias a la motivación que hemos podido obtener por parte del profesorado de la universidad. Así pues, en nuestro tercer año de carrera, una de las optativas que podíamos escoger era **Ciberseguridad en videojuegos** impartida por **José Luis Vázquez-Poletti**.

Desde el primer momento de la materia ya se nos informó sobre los objetivos diversos de la asignatura, así como de las limitaciones que íbamos a sufrir en cuanto al contenido, debido al poco tiempo que tendríamos para la asignatura (un cuatrimestre, el equivalente a 6 créditos), es decir, el objetivo principal de la asignatura era obtener unos conocimientos básicos sobre la ciberseguridad, a partir de los cuales nosotros podríamos continuar formándonos en función de nuestras ganas de seguir en este campo.

Así pues, uno de los incentivos que recibimos a lo largo del cuatrimestre fue el torneo organizado por la univesidad, **CoreWarUCM**, donde los alumnos de la universidad como cualquier participante externo a la facultad pudiera participar. Dicho torneo consistiría en diseñar y crear una estrategia, basada en las reglas oficiales del torneo, para desarrollar y crear un pequeño _malware_ que pusiese en evidencia el virus del contrincante. Ambos programas lucharían uno contra el otro a través de un programa, **MARS**, el cual determina quién ha creado el virus más potente.

Cabe destacar que, los programas creados por los participantes están escritos en lenguaje ensamblador directamente en ficheros .txt, pudiendo utilizar diversas instrucciones para _noquear_ al rival ([Manual básico CoreWar](https://fdist.ucm.es/corewar/CoreWar.pdf))

Como decíamos, este torneo no solo sirve para que los estudiantes se interesen más por la asignatura y por la ciberseguridad en general, sino también para aprender sobre el uso del lenguaje ensamblador y para atraer a la gente a este tipo de estudios, además de que existen premios físicos para los ganadores del torneo, lo cual siempre es llamativo y atractivo para las personas

<!---
    Una introducción con los antecedentes, objetivos y plan de trabajo
 -->
## <a name = "1-1mot"></a>1.1 Motivación
Nosotros como estudiantes y amantes de los videojuegos, así como de la programación y de la ciberseguridad, vislumbramos una posibilidad atractiva a la hora de proponer este proyecto. 

Por un lado, como hemos mencionado anteriormente, el programa **MARS** se ha quedado anticuado, no es demasiado visual y puede resultar algo tedioso para algunas personas que no sepan lo que está pasando. Es por ello que queremos construir un _videojuego_ donde los participantes, no solo suban su _virus_ y se enfrente a otro contrincante, sino que también se pueda disfrutar, en cierto modo, de la batalla, algo que ocurre en muchos videojuegos del género **AFK Battles** donde el usuario se encarga únicamente de crear una estrategia para, posteriormente, mediante un simulador observar como transcurre la batalla, pudiendo ver el estado de su equipo, el tiempo restante, el estado del rival, los puntos débiles de su estrategia, etc.

## <a name = "1-2obj"></a>1.2 Objetivos
## <a name = "1-3plan"></a>1.3 Plan de trabajo

# <a name = "2dev"></a>Capítulo 2 - Desarrollo

# <a name = "3others"></a>Capítulo 3 - Otros capítulos
<!--- 
    Lo que no sepamos cómo clasificar o si queremos meter relleno lo podemos meter, como pueden ser anécdotas o datos curiosos al respecto del desarrollo del proyecto.
    Si conseguimos llegar a IFEMA podemos dedicar este capítulo solo para eso
-->
# <a name = "4res"></a>Capítulo 4 - Resultados
## <a name = "4-1disc"></a> 4.1 Discusión crítica
## <a name = "4-2concl"></a> 4.2 Conclusiones
## <a name = "4-3mej"></a> 4.3 Posibles mejoras
<!---
resultados y discusión crítica y razonada de los mismos, con sus conclusiones
-->

# <a name = "fin-bib"></a>Bibliografía

# <a name = "fin-ape"></a>Apéndices

 <font size="1"><a name = "not1"></a>(1). La gamificación es una técnica de aprendizaje que traslada la mecánica de los juegos al ámbito educativo-profesional con el fin de conseguir mejores resultados: sirve para absorber conocimientos, para mejorar alguna habilidad para recompensar acciones concretas… </font>