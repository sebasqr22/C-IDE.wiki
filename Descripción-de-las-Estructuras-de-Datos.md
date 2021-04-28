# Descripción de las estructuras de datos desarrolladas:

## Adapter: 

Cuando el usuario decide correr el código que tiene preparado con el botón **_RUN_**, se generaba un _[QStringList](https://doc.qt.io/qt-5/qstringlist.html)_ con un formato incompatible con el _input_ que espera el _server_, por lo que se implementó un adapter que tenía el objetivo de convertir el _output_ generado por el ide, en un formato json que fuera legible por el _server_ para poder posteriormente ser procesado y trabajado por el server. El _[QStringList](https://doc.qt.io/qt-5/qstringlist.html)_ generado presentaba los _inputs_ del usuario de una manera compacta y muy al grano;

```("tipo_de_dato_de_variable1 nombre_de_variable1 = valor_de_variable1", "tipo_de_dato_de_variable2 nombre_de_variable2 = valor_de_variable2", ... , "tipo_de_dato_de_variablen nombre_de_variablen = valor_de_variablen")```

Un ejemplo de un output real del IDE sería

```("int hola = 55", "float helados = 9.72", "long hielo = 9000")```

Luego, el formato esperado por el _server_ es un formato JSON, partiendo de un modelo predeterminado:
```json j;
j["nombre_de_variable1"] = {{"type", "tipo_de_dato_de_variable1"}, {"value", "valor_de_variable1"}, {"memory", cantidad_de_memoria_que_el_dato_utiliza}}
```
Donde cantidad_de_memoria_que_el_dato_utiliza es un int.

Para lograr esta conversión, se llama la función 

```void JSON_Adapter(QStringList lista)```

Donde este recorre cada QString que está presente en el QStringList, y utiliza un QStringList secundario llamado aux donde se van guardando los datos de tal manera que se puede utilizar cada parte del QString individualmente, con separaciones significativas, por ejemplo, partir "int hola = 55" en ("int","hola", "55"), para al final, utilizando una biblioteca especializada para JSON, _[nlohmann](https://github.com/nlohmann/json)_, se formatean los datos:

```j[name.toStdString()] = {{"type", type.toStdString()}, {"value", value.toStdString()}, {"memory", memoria}}```

Y este JSON una vez que tiene todas las variables creadas por el usuario en el IDE, está listo para ser enviado por el _socket_ y ser trabajado por el servidor.

## Facade
El IDE en sí es un facade, donde todos los procesos de lectura del código creado por el usuario, y su posterior análisis son trabajados internamente. Lo único con el usuario interactúa es el ide para escribir código, y el botón **_RUN_**. El análisis del código, las operaciones que ocurren y la comunicación con el _server_, todos ocurren, pero lo único mostrado al usuario es la información relevante en la terminal, en el _logger_ y el RAM LIVE VIEW, de tal manera que los demás procesos son invisibles si no se puede ver el código fuente. 

**[<-- MENU](https://github.com/sebasqr22/C-IDE/wiki/Men%C3%BA)**