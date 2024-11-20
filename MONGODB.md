Welcome to the i004-wander-back-java wiki!

Hola, os pego varios manuales creados para poder trabajar con mongodb en remoto y en local :
------

**Manual para la Conexión a la Base de Datos MongoDB remota en el Proyecto Wander**

Este manual tiene como objetivo ayudar al equipo de BACK JAVA del proyecto Wander a configurar correctamente la conexión a la base de datos MongoDB. Sigue los pasos detallados para asegurar que tu entorno de desarrollo esté correctamente configurado.

### 1. Requisitos Previos
- **Java 17**: Asegúrate de tener instalada la versión 17 de Java.
- **Maven**: Debes tener Maven instalado para manejar las dependencias del proyecto.
- **MongoDB Atlas Account**: Asegúrate de tener acceso a la instancia de MongoDB Atlas proporcionada.

### 2. Configuración del Archivo `.env`
El archivo `.env` contiene las credenciales y configuraciones sensibles necesarias para conectarse a la base de datos. Este archivo no debe ser compartido en repositorios públicos.

1. Crea un archivo llamado `.env` en la raíz del proyecto.
2. Copia y pega la siguiente configuración cambiando el usuario y la contraseña por la facilitada por el equipo DevOps:

   ```env
   MONGO_DB_URI=mongodb+srv://<usuario>:<contraseña>@wanderDB.j7bl8.mongodb.net/wanderDB?retryWrites=true&w=majority&appName=wanderDB
   
   //resto del archivo .env
   ```
3. **Nota**: La URI de conexión contiene el nombre de usuario y la contraseña de la base de datos. Por favor, manipula este archivo con precaución para evitar posibles filtraciones.

### 3. Configuración del Archivo `application.properties`
El archivo `application.properties` se utiliza para configurar la aplicación Spring Boot.

1. Abre el archivo `src/main/resources/application.properties`.
2. Asegúrate de tener la siguiente configuración:

   ```properties
   # Application name
   spring.application.name=Wander

   # MongoDB configuration
   spring.data.mongodb.uri=mongodb+srv://BackElias:baz9RIBSCbK9tHvi@wanderDB.j7bl8.mongodb.net/wanderDB?retryWrites=true&w=majority&appName=wanderDB

   # Set log level to DEBUG to facilitate debugging
   logging.level.org.springframework.data.mongodb=DEBUG

   # Spring Security
   jwt.secret=${JWT_SECRET_KEY}
   jwt.expiration=3600000

   spring.config.import=optional:file:.env[.properties]
   ```

### 4. Comprobación de Conexión a la Base de Datos
1. Asegúrate de que la URI en el archivo `.env` es correcta y contiene el nombre de usuario y la contraseña proporcionados.
2. Una vez configurados los archivos `.env` y `application.properties`, ejecuta la aplicación en tu IDE:
3. Verifica en la consola que la aplicación se conecta correctamente a MongoDB. Deberías ver un mensaje similar a:
   
   ```
   INFO  org.mongodb.driver.cluster  - Monitor thread successfully connected to server with description...
   ```

### 5. Problemas Comunes
- **Error de Autenticación**: Revisa la URI de conexión en el archivo `.env` y asegúrate de que el nombre de usuario y contraseña son correctos.
- **No se Encuentra la Base de Datos**: Asegúrate de que la URI contenga el nombre correcto de la base de datos.
- **Variables de Entorno No Cargadas**: Revisa que el archivo `.env` esté ubicado en la raíz del proyecto y que las variables estén correctamente nombradas.

### 6. Seguridad
- **No compartir las credenciales**: No subas el archivo `.env` al repositorio, ya que contiene información sensible. Asegúrate de añadirlo a tu `.gitignore`.

Si tienes alguna duda o problema, no dudes en ponerte en contacto conmigo para resolverlo juntos.
Elías Barrera, equipo Back Java.



------
**Guía Rápida para Instalar MongoDB en Mac, Windows y Linux**

## Instalación de MongoDB en Mac

1. **Instalar Homebrew (si no lo tienes)**:
   - Abre la terminal y ejecuta:

     /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"


2. **Instalar MongoDB**:
   - Ejecuta los siguientes comandos en la terminal:
 
     brew tap mongodb/brew
     brew install mongodb-community@6.0
     
3. **Iniciar MongoDB**:
   - Inicia el servicio con el comando:
 
     brew services start mongodb/brew/mongodb-community
   
   - Para detener MongoDB, puedes usar:
    
     brew services stop mongodb/brew/mongodb-community


4. **Acceder a MongoDB**:
   - Ejecuta `mongosh` en la terminal para conectarte al shell de MongoDB y empezar a trabajar con la base de datos.

## Instalación de MongoDB en Windows

1. **Descargar el Instalador**:
   - Ve a la página oficial de MongoDB: [MongoDB Download Center](https://www.mongodb.com/try/download/community) y selecciona la versión adecuada para Windows.

2. **Ejecutar el Instalador**:
   - Ejecuta el archivo `.msi` descargado.
   - Acepta los términos de licencia y selecciona la opción "Complete" para una instalación completa.
   - Asegúrate de marcar la opción para "Install MongoDB as a Service" para que MongoDB se inicie automáticamente.

3. **Configurar la Ruta** (opcional):
   - Agrega la carpeta `bin` de MongoDB a la variable de entorno `PATH` para acceder a los comandos de MongoDB desde cualquier lugar en la terminal.
   - La ruta suele ser algo así: `C:\Program Files\MongoDB\Server\6.0\bin`.

4. **Iniciar MongoDB**:
   - MongoDB debería iniciarse automáticamente como un servicio.
   - Puedes verificar que el servicio esté corriendo abriendo el **Administrador de Servicios** de Windows (busca "services.msc") y buscando "MongoDB".

5. **Acceder a MongoDB**:
   - Abre una terminal (CMD o PowerShell) y ejecuta `mongosh` para acceder al shell de MongoDB y empezar a trabajar con la base de datos.

### Creación de usuario admin en mongosh (en caso de no tenerlo):
1. Accede a la base de datos admin en MongoDB:
```use admin```
2. Crear el usuario admin con permisos en la base de datos wander:
```
db.createUser({
  user: 'admin',
  pwd: 'password',
  roles: [
    { role: 'dbOwner', db: 'wander' },
    { role: 'readWrite', db: 'wander' }
  ]
})
```
3. Verificar que el usuario se creó correctamente:
```
db.getUser("admin")
```


## Instalación de MongoDB en Linux

1. Ejecuta el siguiente comando en la terminal para importar la clave de firma: `wget -qO - https://www.mongodb.org/static/pgp/server-6.0.asc | sudo apt-key add -`

2. Para distribuciones basadas en Debian/Ubuntu, agrega el repositorio con este comando: `echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/6.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-6.0.list`

3. Actualiza la lista de paquetes e instala MongoDB con los siguientes comandos: `sudo apt-get update && sudo apt-get install -y mongodb-org`

4. Inicia el servicio de MongoDB con el siguiente comando: `sudo systemctl start mongod`

5. Para habilitar MongoDB al iniciar el sistema, usa: `sudo systemctl enable mongod`

6. Comprueba si el servicio está corriendo con: `sudo systemctl status mongod`

7. Ejecuta `mongosh` para entrar al shell de MongoDB.


### Notas Finales
- **Archivos de Configuración**: En ambas plataformas, MongoDB utiliza un archivo de configuración (`mongod.conf`) que se puede modificar para cambiar configuraciones como el puerto, ruta de almacenamiento de datos, etc.
- **Directorio de Datos**: Asegúrate de que el directorio de datos (`/data/db` en Mac o especificado en la instalación de Windows) exista, ya que es donde MongoDB almacenará toda la información de la base de datos.

Con estos pasos, deberías tener MongoDB instalado y funcionando en tu sistema, listo para usar.



------
**Manual Paso a Paso para Crear una Base de Datos en MongoDB con el Archivo JavaScript (.js)(en repositorio)**

### Introducción
Este manual te guiará paso a paso para crear una base de datos en MongoDB utilizando un archivo `.js`. Este archivo `.js` ya contiene la estructura y configuración para crear la base de datos y colecciones necesarias. La guía se basa en una instalación local de MongoDB.

### Paso 1: Asegúrate de Tener MongoDB en Local
- **Verifica que MongoDB esté instalado**: Si no lo has hecho, sigue los pasos de instalación de MongoDB. Puedes comprobar la instalación abriendo una terminal y ejecutando:

  mongosh

  Si se conecta correctamente, ya tienes MongoDB instalado.

### Paso 2: Prepara el Archivo `.js`
- **Ubica el archivo `.js`** que contiene las configuraciones para la base de datos. Asegúrate de que el archivo tenga un nombre apropiado, por ejemplo `create_database.js`.
- El contenido del archivo debe incluir todas las instrucciones para crear las colecciones y los documentos necesarios. 

### Paso 3: Ejecuta el Archivo `.js` en MongoDB (Mac)
- **Abre una terminal** y navega a la ubicación del archivo `.js`. Ejecuta el script** usando el siguiente comando:
 
  mongosh < create_database.js

  Esto ejecutará todas las instrucciones del archivo `.js` y creará la base de datos y las colecciones especificadas.

### Paso 3: Ejecuta el Archivo `.js` en MongoDB (Windows)
- **Abre una ventana de terminal** (CMD o PowerShell) y navega a la ubicación del archivo `.js`. Ejecuta el script** usando el siguiente comando:

  mongosh < create_database.js
 
  Esto ejecutará todas las instrucciones del archivo `.js` y creará la base de datos y las colecciones especificadas.

### Paso 4: Verifica la Creación de la Base de Datos
- Una vez ejecutado el script, abre `mongosh` para conectar a la base de datos y verificar que todo se haya creado correctamente.

  mongosh
  use wander;
  show collections;

- Para verificar los documentos de una colección, puedes usar:

  db.users.find().pretty();
  db.experiences.find().pretty();

  Deberías ver los documentos que se insertaron según el script `.js`.
