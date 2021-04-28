* # Implementación del IDE
Se utilizará el siguiente código como ejemplo: 

```int num1 = 34; int num2 = num1 + 68; float num3 = 345.44; {float num4 = num3 * 2; int num5 = num1 + num2;} print("num 5 ="); print(num5); double num6 = 35654.546 - 64654.6;```

## Creación de la interfaz gráfica

Para crear la interfaz gráfica en el ambiente de Linux, se utilizó la herramienta **_[QT Creator](https://www.qt.io/)_**. 


## Lectura del código de C!
Cabe resaltar que para que el usuario pueda escribir el código de C!, se utlizó la herramienta de _[Text Edit](https://doc.qt.io/qt-5/qtextedit.html)_. Una vez se presiona el botón _RUN_, se procede a revisar el código en diferentes fases.

1. ### Visualizador de errores:
Se comienza por revisar los puntos y comas. Todo el código es almacenado en un _[QString](https://doc.qt.io/qt-5/qstring.html)_. Este tipo de dato es muy similar a un _string_ común; sin embargo, este posee muchos más métodos. El algoritmo revisa que, al leer un punto y coma, se encuentre una variable definida. En caso de encontrar los símbolos que definen una estructura, se procederá a revisar que la estructura se encuentre correctamente cerrada. Si no se encontró ningún error, el algoritmo retornará _true_. Después se procederá a validar si cada tipo de dato esta correctamente estructurado. Se procederá a separar el código en una _[QStringList](https://doc.qt.io/qt-5/qstringlist.html)_, que es una lista similar al _array_, pero que crece dinámicamente. Se empezará por validar las estructuras y por cada correcta se sumará un dígito a un contador. Después se procederá con los demás tipos de datos y se hará de la misma manera. De igual forma, por cada variable correcta se sumará un dígito a un contador. Una vez se haya concluido el análisis de todas las variables, se verificará se el contador posee el mismo valor que el largo de la lista con el código, ya que en la buena teoría, cada línea debe estar bien escrita. En caso de error, se retornará false y se mostrará un mensaje en el _[logger](https://github.com/sebasqr22/C-IDE/blob/main/untitled/logger.cpp)_.

2. ### Estructuración del código:
Para una mejor lectura del código, se creó la clase _[creadorListas.cpp](https://github.com/sebasqr22/C-IDE/blob/main/untitled/creadorListas.cpp)_. Esta clase recibe una _[QStringList](https://doc.qt.io/qt-5/qstringlist.html)_ con todo el código y se encarga de divirlo en sub-listas. La clase crea una lista por cada tipo de dato utilizable en C!, incluyendo los prints. El algoritmo es sencillo; se evalúa mediante el método **_[contains](https://doc.qt.io/qt-5/qstring.html#contains)_** de la clase _[QString](https://doc.qt.io/qt-5/qstring.html)_. Esto evalúa que tipo de dato tiene cada variable y se procede a agregarla a su lista correspondiente.

3. ### Resolución de operaciones matemáticas:
Una vez se cuenta con las sub-listas, se procede a utilizar la clase _[operaciones.cpp](https://github.com/sebasqr22/C-IDE/blob/main/untitled/operaciones.cpp)_. Aquí el algoritmo se vuelve un poco más complejo, ya que se cuenta con un manejador de operaciones para cada tipo de variable. En el caso de los _ints, doubles, longs y floats_, se comienza por validar si se debe realizar alguna operación matemática o no.

* **Caso sí hay operación matemática:**
Mediante el método **_[contains](https://doc.qt.io/qt-5/qstring.html#contains)_** de la clase _[QString](https://doc.qt.io/qt-5/qstring.html)_, se procede a validar cual operación contiene. Luego se valida si uno de los dos miembros de la operación es un objeto. En caso de sí ser un objeto, ya que existe una _[QStringList](https://doc.qt.io/qt-5/qstringlist.html)_ con los resultados de variables anteriomente analizadas, se procederá a buscar el equivalente del o los objetos y se procederá con la operación. Una vez se haya hecho la operación básica, se procedera a almacenar la variable en la lista de resultados.

* **Caso no hay operación matemática:**
Aquí pueden ocurrir dos casos. Cuando se referencia el valor de otro objeto, se procederá a buscar su valor en la lista de resultados y se almacenará en la lista de resultados. En caso de ser un simple número, se procederá directamente a guardar la variable en la lista de resultados.

Después se procederá a almacenar los chars. Ya que estos son un caracter único, se procedera a validar si se debe buscar un equivalente en la lista de resultados o si se almacena directamente a la lista.

Finalizada esta parte, se procederá a anlizar el contenido de las estructuras. Se añadirá una segunda lista de resultados que contiene los resultados de las varibales anteriormente analizadas, esto porque el _scope_ solo permite ver variables fuera de él pero nadie más puede accesarlas. En caso de realizarse una operación con otra variable, se verificará que esta no pertenezca a otro _scope_. 

4. ### Revisión final
Se procederá a verificar si una variable es igual a _null_. De ser esto verdadero, se mostrará un mensaje de alerta en la sección de _**logger**_. La lista de resultados será visible de la siguiente manera como ejemplo: 

```("int num1 = 34", "int num2 =102", "float num3 = 345.44", "double num6 =-29000.1", "int num5 =136", "float num4 =690.88")```

5. ### Creación del JSON
Se procederá a utilizar un adapter para el formato JSON. Se validará cada variable y con un _for loop_ y utilizando la biblioteca de [nlohmann](https://github.com/nlohmann/json), para hacer el _parse_ del JSON. El objeto será enviando al server en el siguiente formato: 

```
{\" num1 \":{\"memory\":4,\"type\":\"int\",\"value\":\" 34\"},\" num2 \":{\"memory\":4,\"type\":\"int\",\"value\":\"102\"},\" num3 \":{\"memory\":4,\"type\":\"float\",\"value\":\" 345.44\"},\" num4 \":{\"memory\":4,\"type\":\"float\",\"value\":\"690.88\"},\" num5 \":{\"memory\":4,\"type\":\"int\",\"value\":\"136\"},\" num6 \":{\"memory\":8,\"type\":\"double\",\"value\":\"-29000.1\"}}
```

6. ### Lectura de las peticiones de C!, y su procesamiento
Cuando se corre mserver.cpp, este preguntará por cuánta memoria en bytes se desea apartar para ser utilizado por el server y luego preguntará por el socket en que se desea escuchar. El server se conectará al socket indicado y se queda esperando peticiones que son enviados por C!. Se define además un puntero al inicio del bloque de memoria apartado, llamado ptr.

C! manda peticiones con un formato json, y estas incluyen los nombres de las variables, el tipo de dato que son, sus valores y la cantidad de memoria que se necesita para almacenarlos.

Server toma este json, y lo serializa en un string. Este string es analizado por server para almacenar cada variable en el bloque de memoria que fue apartado para server al inicio.

El string es leído caracter por caracter hasta encontrar la apertura de una nueva variable, donde se extrae el valor de la variable, y es almacenado en un string llamado name. Como el nombre de las variables es lo único que cambia un 100% del tiempo, se puede utilizar el name que se acaba de sacar para obtener las otras 3 características de una manera más simple. Utilizando las propiedades de los json, con los siguientes 3 comandos, se puede extraer el resto de la información:
```
json j;
j[name]["type"]
j[name]["value"]
j[name]["memory"]
```
Corriendo estos 3 comandos para cada variable nos da toda la información del json. 
Cada vez que se obtienen estos valores, se crea un puntero temporal del tipo respectivo de dato con que se trabaja, y este apunta al primer lugar libre dentro de la memoria del server. Se almacena el valor de la variable en ese lugar de memoria, y a una variable llamado offset se le suma el valor de la cantidad de memoria que esa variable necesita. Para accesar el primer lugar libre de la memoria, se utilizan los offsets el puntero inicial,
```
(ptr + offset)
```

Luego, se agrega esa dirección de memoria dentro de la sección del json, esto para posteriormente ser mostrado en el RAM Live view.
```
j[name]["address"] = (*int)(ptr + offset)
```
Se utiza (*int) para simplificar aspectos de visualización de la dirección de memoria, puesto que el caso base de ptr es guardado como un char *.

Una vez que todas las variables hayan sido almacenadas en alguna dirección de memoria, este json se manda de vuelta a C!, para que C! lo procese y muestre las direcciones de memoria de cada variable en el RAM live view. 

7. ### Garbage collector
Cada cierto tiempo que una variable no se llama, o es borrada de la petición pasada de C!, el lado de server ejecutará un "garbage collector" que se coloca en la dirección de memoria de la variable que se va a borrar, y se manda esa dirección a una lista auxiliar, para almacenar cuántos bytes de memoria hay presentes ahí (el cual es igual a la cantidad de memoria que la variable utilizaba). Esta memoria "liberada" se puede reutilizar si se puede almacenar una variable que necesita la misma cantidad de memoria que él o menos. Si hay que almacenar una variable nueva, y existe un campo de memoria reutilizable en la lista auxiliar donde sí cabe, este siempre será favorecido sobre ser almacenado más adelante en el offset más reciente de ptr.

**[<-- MENU](https://github.com/sebasqr22/C-IDE/wiki/Men%C3%BA)**