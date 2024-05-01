_1) ¿Qué es una wiki?¿Para que suele usarse? Investigue, cómo usar la wiki del github. Cargue_
 _en la wiki de su repositorio todas las respuestas_

_2) En la Wiki de su repositorio: explique con sus propias palabras cuál es la diferencia entre_
_memoria dinámica y estática. ¿Cuáles son las características de cada una? ¿En qué casos_
_se debe usar cada una?_

Desarrollo
1.
Una wiki es un sitio web colaborativo que permite a los usuarios crear y editar páginas de manera colectiva y colaborativa. En esencia, es una plataforma que facilita la creación, edición y organización de contenido de manera colaborativa.
La Wiki de GitHub es una característica de GitHub que permite a los usuarios crear páginas de documentación para proyectos alojados en GitHub. Permite a los desarrolladores colaborar en la documentación del proyecto, proporcionando un lugar centralizado para almacenar y mantener la información importante relacionada con el proyecto

¿Como usarlo en git Hub?

Paso 1 Habilita la wiki: Ve a la página principal de tu repositorio en GitHub y haz clic en la pestaña "Wiki". Si aún no tienes una wiki habilitada, se te pedirá que la crees. 

Paso 2 Edita la wiki: Una vez habilitada, podrás editar la wiki directamente en el navegador web utilizando el editor integrado de GitHub. Simplemente haz clic en "Editar" en la parte superior derecha de la página de la wiki para comenzar a editar el contenido.

Paso 3 Añade contenido: Utiliza el formato Markdown para escribir y formatear el contenido de tu wiki. Puedes agregar enlaces, imágenes, tablas, listas y otros elementos de Markdown para organizar y mejorar la legibilidad del contenido.

Paso 4 Guarda tus cambios: Una vez que hayas terminado de editar una página, asegúrate de guardar tus cambios haciendo clic en "Guardar página". Tus cambios se guardarán automáticamente en tu repositorio de GitHub.

Paso 5 Colabora: Invita a otros colaboradores a contribuir a la wiki de tu proyecto. Puedes otorgarles permisos de escritura para que puedan editar y agregar contenido a la wiki según sea necesario.

2.La diferencia entre la memoria dinámica y estática radica en cómo se asigna y gestiona la memoria durante la ejecución de un programa

# **### MEMORIA ESTATICA**
La memoria estática se asigna durante la compilación del programa y su tamaño y ubicación son fijos durante toda la vida útil del programa.

* _Asignacion en tiempo de compilacion_: se asigna y reserva durante la fase de compilacion
*_Tamaño_: el tamaño se determina en tiempo de compilacion y no cambia durante la ejecución del programa.
* Duracion de vida del programa: La memoria estática existe durante toda la ejecución del programa, desde que se inicia hasta que se termina.
*_Almacenamiento en la pila o en el segmento de datos_: Las variables estáticas se almacenan típicamente en el segmento de datos del programa o en la pila si son variables locales de una función.
*_Acceso rápido_: Debido a que la ubicación de la memoria estática se conoce en tiempo de compilación, el acceso a las variables estáticas es rápido.

# ### **MEMORIA DINAMICA**
La memoria dinámica se asigna y libera durante la ejecución del programa y su tamaño y ubicación pueden cambiar dinámicamente en tiempo de ejecución. 

*_Asignación en tiempo de ejecución_: La memoria dinámica se asigna y libera en tiempo de ejecución a través de funciones como malloc(), calloc(), realloc() en C/C++ o mediante constructores new y operadores delete en C++.
*_Tamaño variable_: El tamaño de la memoria dinámica puede cambiar durante la ejecución del programa utilizando funciones de gestión de memoria dinámica.
*_Duración de vida definida por el programador_: La memoria dinámica existe desde que se asigna hasta que se libera explícitamente por el programador.
*La memoria dinámica se asigna típicamente en el montón de memoria del programa, que es un área de memoria gestionada dinámicamente.
*_Acceso menos predecible_: Debido a que la ubicación y el tamaño de la memoria dinámica pueden cambiar durante la ejecución del programa, el acceso a los datos en memoria dinámica puede ser menos predecible que en memoria estática.