Asenzor posee la siguiente estructura de directorios:

* **apps/**   En esta carpeta es donde se colocan los sitios web

   + **default/**   Sitio web de ejemplo
      - **user/** Carpeta para donde se define el frondend y controladores del proyecto en cuanto a usuario
        * **controles/** Carpeta donde se definen todos los controladores de la aplicacion

             + **http/** Hace referencia a los controladores que utilizan el protocolo http o https
             
             + **websockets** Hace referencia a los controladores que utilizan una conexion websocket para el intercambio de datos.

      - **admin/** Carpeta donde se definen las configuraciones, bases de datos, modelos y fronend del administrador
      - **app.py** script de inicializacion de la aplicacion, y hace la conexion con el framework, desde aquí se carga todo el sitio web.

* **modulos/**  En esta carpeta se encuentran todos los modulos a usar por el framework de manera global 
 
  + **Controlador.py** Este el script desde el cual heredan todos los controladores

  + **Plugin.py** De este archivo heredan todos los plugins instalados en Asenzor

* **Core/** en esta carpeta se encuentran los controladores globales del sistema de los cuales los controladores de las apps van a heredar
  
  + **error404.py** Este es el lanzador principal de Asenzor, es decir todas las conexiones comienzan aquí.

  + **Controladores/**

      - **http/** En esta carpeta se almacena todos los controladores los cuales se usen a través del protocolo http o https, es decir las urls.

         + **adminCore.py** desde aquí controlador admin para el dashboard hereda.

         + **Paginas.py** desde aquí el controlador admin hereda la creación,edición, eliminación de paginas.

         + **Entradas.py** desde aquí el controlador admin hereda la creación,edición, eliminación de entradas de blog.
         + **Archivos.py** desde aquí el controlador admin hereda la creación,edición, eliminación de subida de archivos (esto es util cuando se cifran los archivos y es necesario llevar un control).
         + **Menus.py** desde aquí el controlador admin hereda la creación,edición, eliminación de menús.

         + **globalUser.py** desde aquí el controlador admin hereda la creación,edición, eliminación de usuarios globales( es decir usuarios que tiene acceso a todos los proyectos).
         + **Usuarios.py** desde aquí el controlador admin hereda la creación,edición, eliminación de entradas de usuarios.
        + **Login.py** desde aquí el controlador admin hereda el inicio y cierre de sesión del administrador del sistema.
       + **default.py** desde aquí el controlador por defecto de la aplicacion carga la funcionalidad de navegacion de menus y servir el contendido del la pagina web (Es decir este seria el controlador principal para el manejo del usuario)
       + **Blog.py** Desde aquí hereda el controlador Blog de la aplicación desde el cual se pueden visualizar las entradas de blog.

* **modelos/** en esta carpeta se localizan los modelos globales usados en las apps.

* **DB/** en esta carpeta se almacenan los ficheros de bases de datos ZDB desde los cuales se gestiona el framework, es decir gestión de apps, plugins, sesiones de súper usuarios, etc.

* **static/** en esta carpeta se almacenan los archivos estáticos globales es decir css, js, imgs, etc

* **Components/** en esta carpeta se almacenan los web componenets(botones, menús, formularios, etc) globales los cuales están hechos con transcrypt el cual es un conversor python a javascript, esto permite crear funcionalidades dinámicas desde el frontend.

* **servers/** en esta carpeta se ubican todos los scripts de servidores a ser usados por Asenzor, ejemplo un servidor websocket el cual se conecta a los controladores websockets de la app

* **plugins/** en esta carpeta se ubican todos los plugins instalados en Asenzor con los cuales podrás extender y/o modularizar tu desarrollo

* **Config/** en esta carpeta se ubican las configuraciones generales del framework tales como el nombre de las carpetas anteriormente descritas, la aplicación por defecto a ser mostrada, la versión del framework, etc.

     + **config.py** Desde este script se toman todas las configuraciones del Asenzor