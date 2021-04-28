Para el proyecto #1 del curso _**Algortimos y Estructuras de Datos II**_, se decidió implementar un IDE (_Integrated Development Environment_). Este IDE se utilizará para analizar el pseudo lenguanje de C!. Algunas de las características de C! son:

* Utiliza una sintaxis similiar al lenguaje C

* Se alamacena algunos tipos de datos

* Permite tener un _scope_ que determina la privacidad de algunas variables


Este IDE también presenta algunas características importantes, entre ellas se encuentran: [(Visualizar ide.cpp)](https://github.com/sebasqr22/C-IDE/blob/main/untitled/ide.cpp)

* Cuenta con sección para escribir código

* Cuenta con una sección llamada _STDOUT_, en la que se muestra algunos valores que el usuario desee imprimir

* Sección para imprimir logs en caso de error

* _RAM LIVE VIEW_, sección que permite visualizar información sobre las variables

Además, una vez se ejecuta el código, este envía un objeto de tipo JSON a un servidor, el cual se encargará de almacenar las variables creadas por el usuario. Las variables de almacenarán en memoria mendiante el uso de _**MALLOCS**_, los cuales se almacenarán depediendo de su tamaño predefino en _bytes_. [(Visualizar mserver.cpp)](https://github.com/sebasqr22/C-IDE/blob/main/untitled/mserver.cpp)

**[<-- MENU](https://github.com/sebasqr22/C-IDE/wiki/Men%C3%BA)**