# Procesador de eventos
El subsistema de procesamiento de eventos permite realizar acciones en paralelo a la aplicación activados tras un suceso concreto.

Por defecto el sistema de eventos hace uso de **5** hilos que están en reposo a la espera de que se solicite procesar un evento. 

Cuando se lanza un evento, todas las clases que lo escuchen se llamarán *de forma ordenada*. Esto se realiza de esta forma para evitar problemas de concurrencia.

## Crear un evento
Para crear un evento lo primero que se necesita es crear la clase, extendiendo de `dev.amrv.sge.event.Event`.

Esta clase no es más que un contenedor de información que se quiera trasladar a aquellas clases y objetos que estén escuchando este evento. Por este motivo si quieres guardar información se recomienda hacerlo con variables finales iniciadas en el constructor de la clase.

Una vez tengas el evento creado podrás lanzarlo haciendo uso del `EventSystem`. Por defecto puedes obtener el sistema de eventos actual mediante el método `SGE().getEventSystem()`. siendo `SGE()` la instancia de la aplicación.

Los eventos no se lanzan inmediatamente, estos son guardados y se procesan en cuanto uno de los hilos del sistema de eventos este disponible.

# Escuchar un evento
Hay varias formas para escuchar evento. Cualquier método de que tenga como **único** parámetro el tipo de evento que quiera procesar es valido para procesarlos. Sin embargo tienes que indicar al sistema de eventos que ese método quiere escuchar eventos. Esto se puede realizar de dos formas.

Pongamos que quiero escuchar eventos del tipo `SGEUserChangeEvent`. Lo primero que necesitaría sería crear un método para escucharlos.
```java
public void onUserChange(SGEUserChangeEvent event) {
    ...
}
```

Una vez tenga el método creado, debo indicar al sistema de eventos que quiero escuchar ese evento en particular. La primera forma de hacerlo es indicándolo explícitamente
```java
sge.getEventSystem().addListener(SGEUserChangeEvent.class, this::onUserChange);
```
De esta forma estoy indicando al sistema de eventos que cada vez que se lance un evento del tipo `SGEUserChangeEvent` llame al método `onUserChange`. Esta forma es ideal cuando solo quieres escuchar un evento en concreto.

Si en tu clase tienes múltiples escuchadores que quieras añadir, puedes hacerlo implementando la interfaz `EventListener` en la clase y añadiendo la anotación `@Listen` sobre el método que vaya a escuchar eventos.

En nuestro ejemplo tendríamos que añadir la anotación al método.
```java
@Listen(SGEUserChangeEvent.class)
public void onUserChange(SGEUserChangeEvent event) {
    ...
}
```
Y repetir esto mismo para todos los métodos que vayan a escuchar eventos. una vez los tengamos todos anotados tendríamos que solicitar de nuevo al sistema de eventos que escuche los eventos indicados.
```java
sge.getEventSystem().addListener(this);
```

De esta forma se añadirían automáticamente todos los eventos que tengamos anotados al sistema.

# Crear objetos de base de datos
Estos son objetos que implementan las funciones CRUD bajo el subsistema de base de datos que incorpora SGE.

Para crear uno de estos nuevos objetos debemos implementar la interfaz `DatabaseObject` la cual nos pedirá crear los métodos:
- `isLocal()`
- `create(Database database, boolean commit) throws SQLException`
- `update(Database database, boolean commit) throws SQLException`
- `read(Database database) throws SQLException`
- `delete(Database database, boolean commit) throws SQLException`

Estos métodos se usarán para todas las operaciones que requieran crear, modificar, leer o eliminar datos de la base de datos, con la opción adicional de **aceptar** (*commit*) el cambio.

En su incorporación podrás utilizar el objeto `Database` para crear las consultas a base de datos de una forma simple y cómoda, usando el método `.execute(String query, Object... params)`. En el cual debes pasar el texto de la consulta, modificando los parámetros por `{n}` en un estilo `{0},{1},{2}...` y posteriormente incluirlos como parámetros del método.
```java
execute.("SELECT * FROM TABLE WHERE ID = {0} AND PARENT_ID = {1}",
this.getId(),
this.getParentId()
);
```

El método devuelve un `QueryResult` el cual puedes ignorar en muchos casos o usar para obtener información de la consulta, tales como si ha sido una consulta de actualización de datos, una selección de datos y la cantidad de datos afectados. Opcionalmente puedes obtener un `ResultSet` con los datos de la consulta de forma directa mediante `QueryResult.getSet()`.

# Creación de un modulo
Para crear un modulo debes extender la clase `dev.amrv.sge.module.Module` la cual te pedirá implementar los métodos:
- `boolean onLoad(SGE sge)`: Un evento que se lanza cuando el sistema intenta cargar el modulo, debe ser usado para iniciar el modulo y sus componentes. Debe devolver un `true` cuando ha cargado correctamente y un `false` cuando ha fallado.
- `unload()`: Se llama cuando se esta cerrando la aplicación para que liberes los recursos y guardes la información que consideres del modulo.
- `getName()`: Solicita el nombre común con el que se identificará el modulo en el sistema y en su interfaz.
- `getPanel()`: Solicita un objeto que extienda de la clase `JPanel` que será el mostrado al hacer clic sobre el modulo
- `requirePermission()`: Solicita el permiso para poder acceder al modulo, por defecto puedes devolver `null` para indicar que no se requiere ningún permiso. Normalmente se indica con el valor `nombre_del_modulo.see`.
- `onAppear()`: Evento que se lanza cada vez que el usuario hace clic sobre el modulo y el panel se vuelve visible

Una vez creado el modulo debes registrarlo en el sistema SGE haciendo uso del método `sge.addModule(modulo)`. Debes llamar a este método previo a realizar un `sge.start()` para que puedan procesarse todas las fases de carga de forma correcta.

# Mostrar datos por consola
En caso de que necesites informar a algún desarrollador o quieras guardar información sobre la ejecución del programa para pruebas o por seguridad, debes hacer uso de los loggers que contiene el sistema, puedes acceder a estos mediante `sge.logger`. Es recomendable evitar la salida por defecto de `System.out` y `System.err` aunque pueden ser usadas en conjunto al logger en caso de necesidad puntual.

El logger consta con varios niveles que se pueden usar
- `ERROR`
- `WARN`
- `INFO`
- `DEBUG`
- `CONFIG`

Y cada uno mostrará información únicamente cuando se solicite la salida de dichos datos. Por defecto esta activada la salida de `ERROR`, `WARN`, `INFO` y `DEBUG`