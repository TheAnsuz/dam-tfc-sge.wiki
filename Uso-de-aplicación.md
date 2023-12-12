# Módulo de base de datos
Este módulo de la aplicación te permite realizar consultas SQL directamente sobre la base de datos del programa. Ten en cuenta que la base de datos está incorporada sobre la aplicación lo cual significa que solo se podrá acceder a sus datos **mientras la aplicación esté funcionando**.

Para acceder a este módulo haz clic sobre el botón **Database** de la ventana de aplicación.

Podrás apreciar dos paneles grandes y cuatro botones.

- El panel superior y el más grande es dónde podrás ver el resultado de las consultas que realices a la base de datos.
- El panel inferior te servirá para introducir las consultas que quieras realizar
*por seguridad todas las actualizaciones que realices deben confirmarse manualmente para ser efectivas en la base de datos*
- El primer botón (*Execute query*) ejecutará la consulta a base de datos, mostrando la información relevante sobre su salida o información si surge algún error.
- El segundo botón (*Clear*) eliminará los datos mostrados en el panel de salida
- El tercer botón (*Commit*) ejecutará los cambios solicitados en el panel hacia la base de datos. Si solo estás haciendo pruebas actualizando contenidos no pulses este botón.
- El cuarto botón (*Rollback*) ignorará todos los cambios que hayas solicitado a la base de datos desde el último **commit**. Si algo se rompe puedes deshacer los cambios con este botón.

Es recomendable no tocar este módulo si no se tiene un conocimiento básico de la sintaxis de SQL y su composición usando DerbySQL. También debes conocer el esquema de la base de datos para evitar fallos descontrolados.

# Módulo de proveedores
Este módulo te permitirá añadir, eliminar o modificar proveedores de diferentes productos junto a su información de contacto.

Para acceder a este módulo haz clic sobre el botón **Proveedores** de la ventana de aplicación.

Nada más entrar podrás ver una tabla con tres columnas. `ID`, `CIF` y `Nombre`. Estas corresponden a los datos relevantes para la identificación de proveedores en el sistema.
- `ID` es el número único con el que se identificará al proveedor **en el sistema**
- `CIF` es el código identificador del propio proveedor
- `Nombre` es información de como quieres apodar al proveedor **en el sistema**. Es recomendable que sea significativo para el usuario usando el sistema y no de lugar a confusiones.

Si no hay ningún proveedor debes comenzar con la importación de información. Esta la puedes realizar añadiendo los proveedores directamente en el segundo panel de la ventana, llamado **Crear/Modificar**.

Desde este panel deberás introducir los datos que tengas registrados o te gustaría guardar sobre el proveedor. Como mínimo es necesario introducir un **nombre** y **código identificador**.

*Se pueden añadir nuevos campos requeridos u opcionales desarrollando una ampliación del módulo.*

Una vez tengas creados todos los proveedores que consideres necesarios podrás verlos en el panel de **Proveedores**  
*Si no te muestra la información actualizada puedes pulsar el botón *Actualizar* para renovar los datos que se muestran.*

Haciendo clic derecho sobre un proveedor podrás realizar varias operaciones sobre este. Dichas operaciones son:
- **Modificar:** Con esta opción podrás alterar los datos de un proveedor existente.
- **Eliminar:** Con esta opción podrás eliminar por completo un proveedor. Ten en cuenta que no podrás eliminarlo si tienes productos registrados con dicho proveedor.
- **Actualizar:** Recarga la información sobre el proveedor seleccionado.

# Módulo de inventario
Este módulo te permitirá llevar un control de los productos que dispones y hacer un seguimiento de su disponibilidad.

Para acceder haz clic sobre el botón de **Inventario** en la ventana de aplicación.

## Crear datos
Si es la primera vez que entras en el sistema seguramente no tengas productos registrados. Lo primero que debes hacer es crear las categorías sobre las que quieras registrar estos productos.

### Crear categorías
Todas las opciones las debes realizar haciendo clic derecho sobre el panel, el cual te abrirá un menú con las acciones que puedes realizar.

Lo primero de todo es crear las *categorías*. Presiona `crear categoría` y te pedirá un nombre para esta. Una vez introducido tendrás la nueva categoría creada.

Puedes crear y organizar las categorías según tus preferencias, pueden haber varias subcategorías dentro de una categoría pero **nunca** podrás tener una subcategoría que pertenezca a **más de una** categoría. También podrás anidar tantas categorías como necesites

### Crear productos
Una vez hayas creado las categorías que consideres, es el momento de crear los productos. Desde el mismo menú haz clic sobre una categoría y selecciona `crear producto`. 

Para crear un producto deberás introducir un nombre y su proveedor. De nuevo es recomendable que el nombre del producto sea significativo para mejor comprensión.

Ya que tus productos pueden contener información adicional (*talla, color, tejido...*) hay un set de atributos que podrás modificar a tu gusto. Este incorpora dos atributos por defecto los cuales se deben rellenar **obligatoriamente**. Para crear un nuevo atributo haz clic en el botón `Nuevo` e introduce el nombre. **Ten en cuenta que el nombre no se podrá modificar y un producto no puede tener dos atributos con el mismo nombre**.

Si necesitas eliminar algún atributo, selecciónalo y pulsa el botón `Eliminar`.

Por último debes introducir la cantidad de existencias actuales que tienes de dicho producto en el campo `Cantidad`. Esta cantidad se actualizará según cambien las existencias del producto y te notificará cuando un producto no tenga existencias.

## Modificar datos
Haciendo clic derecho sobre un producto o categoría podrás realizar las siguientes acciones:
- **Modificar:** Cambiar los datos de un producto o nombre de una categoría
- **Actualizar:** Recargar la información que se muestra sobre el producto
- **Eliminar:** Quitar por completo esa entrada. Por motivos de seguridad no podrás eliminar una categoría que contenga productos

## Exportar datos
En el panel con los productos podrás ver un botón `Exportar` que permitirá extraer toda la información del inventario actual a un fichero. Debes seleccionar una carpeta sobre la que exportar los datos y te generará un archivo de texto separado por comas (CSV) con los datos del inventario.

# Modulo de ventas
Este módulo te permitirá realizar ventas de productos que tengas registrados en la aplicación.

Para acceder al módulo haz clic sobre el botón **Ventas** de la ventana de aplicación.

Podrás ver dos pestañas a la izquierda llamadas `Ventas` e `Historial`, selecciona según quieras realizar una venta o consultar el historial de las realizadas.

## Ventas
Desde este panel podrás realizar nuevas ventas de productos, a la izquierda tienes un panel con los productos registrados en tu inventario y su cantidad.

No podrás vender un producto del que no tienes existencias.

Para agregar un nuevo producto a la venta actual simplemente haz doble clic sobre su nombre y se añadirá a la tabla situada a la derecha del panel.

Desde esta tabla podrás modificar la unidades que quieres vender así como el coste o valor del producto a tu antojo. Por defecto se calculará el valor según los datos del producto en el inventario.

Para eliminar un producto simplemente establece las unidades de venta en `0` y se eliminará automáticamente.

Tras añadir los productos correspondientes podrás incluir una información adicional que se generará junto con la factura, esta información es persistente asique lo que escribas lo podrás mantener entre diferentes ventas.

Tras pulsar el botón `Confirmar` se mostrará un panel solicitando información adicional para la venta, esto incluye la información fiscal del emisor y receptor de la venta, sin embargo puedes rellenar estos campos según quieras crear una factura nominativa o simplificada (*Es recomendable rellenar como mínimo todos los datos sobre el emisor de la venta. Además estos se conservarán para futuras ventas*)

Existe otra entrada de información adicional en este panel. A diferencia del panel previo con la descripción de la venta, lo que escribas en este no se mantendrá entre ventas por lo que puede ser usado para añadir datos adicionales a una factura específica.

Según selecciones crear una `factura simplificada` o `factura nominativa` se usarán unos datos introducidos u otros para la generación del ticket.

## Historial
Desde el historial puedes consultar las ventas realizadas en un periodo de tiempo y exportarlas.

Por defecto se establece la información con la fecha actual pero puedes modificar el rango en el que buscar facturas modificando dichas fechas.
`Fecha inicio` establece desde que día buscará ventas y `fecha final` corresponde con el último día sobre el que se buscarán ventas.

Una vez tengas establecido el rango de fechas deseado, deberás pulsar el botón `Cargar` para que te muestre toda la información solicitada. De esta forma podrás ver y hacer doble clic sobre una venta para ver sus detalles.

Mientras tengas la información cargada podrás extraerla a un fichero mediante la opción de `Exportar`. Te pedirá una ubicación para realizar la extracción y te informará de cuándo se ha realizado. (*Es posible que en sistemas de poca potencia tarde en exportar grandes cantidades de ventas*).