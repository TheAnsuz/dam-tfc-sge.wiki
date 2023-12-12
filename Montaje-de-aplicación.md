# Requisitos
Actualmente necesitas un total de 300MB de espacio en disco para la instalación del software.

Para su ejecución es recomendable un procesador dual core de 2.5GHz o superior y es indispensable tener 6GB de memoria RAM disponibles en el sistema (Puedes usar menos modificando un entorno de JVM preinstalado en el sistema aunque puede relentizar mucho la aplicación).

Como se ha mencionado, es opcional tener una instalación de Java en el equipo, la descarga viene con un entorno preparado para ser usado pero la aplicación buscará una instalación existente alojada en **JAVA_HOME** y/o **PATH**.

# Descarga
No descargues el sistema de otra distribución que no provenga de [las releases del propio repositorio](https://github.com/TheAnsuz/dam-tfc-sge/releases).

Debes descargarte el archivo **ZIP**, el cual contiene el ejecutable, las librerias y el entorno de java preinstalado para funcionar.

La carpeta `java` contiene todos los binarios del entorno virtual de java para ejecutar la aplicación, si ya tienes java en el equipo no es necesario extraerlo.

# Instalación
Debes descomprimir el archivo previamente descargado en la carpeta sobre la que quieres que se situe el sistema (*Todos los datos se añadirán en subdirectorios de la carpeta escogida*), es recomendable que lo instales en una ubicación que no olvides ya que las instancias de aplicación **no comparten datos entre sí**

Tras extraer el archivo **ZIP** tendrás dos carpetas, `java` y `libs`. La carpeta de java puede ser eliminada si se tiene instalado java en el equipo, si no estas seguro de esto no la elimines.

Por ultimo verás un archivo llamado `SGE` o `SGE.exe`, con doble click sobre este se auto instalará toda la información en la carpeta. Esto incluye la infortmación de usuarios por defecto, base de datos y datos de aplicación.

# Montaje
Por defecto se crearán dos usuarios. Anonimo y Administrador. Iniciando sesión como *anonimo* te otorgará acceso a la aplicación **sin permisos** mientras que si inicias sesión como *administrador* tendrás a tu disposición **todos** los permisos.

## Usuarios y permisos

Debes crear un usuario por cada usuario que vaya a usar la aplicación y otorgarle los permisos correspondientes, cuanto más restictivos sean más seguro será el entorno.

La administración de permisos esta manejada por un sistema jerarquico de nodos. Esto significa que si tienes un permiso otorgado, los sub-permisos sujetos a dicho nodo se otorgarán automaticamente, del mismo modo si se deniega un permiso de forma explicita, se deniegarán todos su sub permisos.

Los permisos vienen denominados según la siguiente nomenclatura: 
```modulo.seccion.permiso```. Para otorgar toda una subrama de permisos debes utilizar el caracter especial `*` de la siguiente forma `nodo.*`. Esto otorgará todos los permisos posteriores a `nodo`.

Para denegar un permiso de forma explicita debes colocar una exclamación `!` previa al nombre del permiso.

Solo el usuario *administrador* tiene la capacidad de modificar los permisos de otros usuarios.

## Claves por defecto

**Anonimo**  
Usuario: *anonymous*  
Clave: *anonymous*

**Administrador**  
Usuario: *administrador*  
Clave: *administrador*