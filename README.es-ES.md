

# AWebDB

***

[![build passing](https://img.shields.io/badge/build-passing-green.svg?style=flat)](https://bintray.com/lusfold/maven/AWebDB/view)
[![AWebDB Maven](https://img.shields.io/badge/AWebDB-Maven-green.svg?style=flat)](https://bintray.com/lusfold/maven/AWebDB/view)  

Me di cuenta de que era bastante difícil verificar la base de datos al desarrollar aplicaciones, ya que tenías que exportar el archivo de la BD y luego...

Finalmente, encontré nanohttpd, un mini servidor web basado en Android.

Como pueden ver, creé AWebDB (Android web database), que te ayuda a consultar tu base de datos SQLite desde un navegador web.


# Inicio rápido

#### Paso 1

Añade la dependencia

```gradle
dependencies {
compile 'com.lusfold.awebdb:awebdb:0.1.0'
}
```

#### Paso 2

Conéctalo

```java
AWebDB.hook(mContext, dbName,port)  
String ip=AWebDB.getLocalIPAddress();  
int port = AWebDB.getLocalServerPort();  
```

#### Paso 3

en tu navegador  
http://ip:port/?sql  

por ejemplo:

http://192.168.1.141:8080/?SELECT * FROM sqlite_master WHERE type = 'table';

***

# LICENCIA

Derechos de autor 2014-2015 Lusfold(https://github.com/lusfold)

Licenciado bajo la Licencia Apache, Versión 2.0 (la "Licencia"); no podrá utilizar este archivo excepto de acuerdo con la Licencia.

Puede obtener una copia de la Licencia en

http://www.apache.org/licenses/LICENSE-2.0

Salvo que lo exija la ley aplicable o se acuerde por escrito, el software distribuido bajo la Licencia se distribuye en una base "TAL CUAL", SIN GARANTÍAS O CONDICIONES DE NINGÚN TIPO, ya sean expresas o implícitas. Consulte la Licencia para conocer el lenguaje específico que rige los permisos y las limitaciones de la Licencia.
