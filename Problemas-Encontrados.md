## Server
* Si al iniciar el server, cuando pide los bytes, si no se ingresa un número, el server se cae debido a que malloc necesita de parámetro una cantidad de bytes.
* Si al iniciar el server, cuando pide el puerto en que se desea escuchar, si no se indica un puerto válido, el server no escuchará nada y se quedará esperando un input infinitamente.
* Si el ide toca el botón "run", antes de que el server está corriendo, no logrará conectarse al socket bien.

**[<-- MENU](https://github.com/sebasqr22/C-IDE/wiki/Men%C3%BA)**