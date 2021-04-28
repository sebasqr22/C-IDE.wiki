* # Implementación del IDE
## Creación de la interfaz gráfica

Para crear la interfaz gráfica en el ambiente de Linux, se utilizó la herramienta **_[QT Creator](https://www.qt.io/)_**. 


## Lectura del código de C!
Cabe resaltar que para que el usuario pueda escribir el código de C!, se utlizó la herramienta de _[Text Edit](https://doc.qt.io/qt-5/qtextedit.html)_. Una vez se presiona el botón _RUN_, se procede a revisar el código en diferentes fases.

1. ### Visualizador de errores
Se comienza por revisar los puntos y comas. Todo el código es almacenado en un _[QString](https://doc.qt.io/qt-5/qstring.html)_. Este tipo de dato es muy similar a un _string_ común; sin embargo, este posee muchos más métodos. El algoritmo revisa que, al leer un punto y coma, se encuentre una variable definida. En caso de encontrar los símbolos que definen una estructura, se procederá a revisar que la estructura se encuentre correctamente cerrada. Si no se encontró ningún error, el algoritmo retornará _true_. Después se procederá a validar si cada tipo de dato esta correctamente estructurado. Se procederá a separar el código en una _[QStringList](https://doc.qt.io/qt-5/qstringlist.html)_, que es una lista similar al _array_, pero que crece dinámicamente. Se empezará por validar las estructuras y por cada correcta se sumará un dígito a un contador. Después se procederá con los demás tipos de datos y se hará de la misma manera. De igual forma, por cada variable correcta se sumará un dígito a un contador. Una vez se haya concluido el análisis de todas las variables, se verificará se el contador posee el mismo valor que el largo de la lista con el código, ya que en la buena teoría, cada línea debe estar bien escrita. En caso de error, se retornará false y se mostrará un mensaje en el _[logger](https://github.com/sebasqr22/C-IDE/blob/main/untitled/logger.cpp)_.

2. 