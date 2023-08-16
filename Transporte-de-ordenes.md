# Introducción

La herramienta de transporte de ordenes tiene como objetivo tener las utilidades típicas a la hora de gestionar ordenes de transporte.

Actualmente que funcionalidad tiene:

* Transporte de copias
* Liberar ordenes
* Edición de determinados campos de la orden
* Borrado de ordenes
* Objetos de la orden:
  * Consulta de objetos
  * Borrado de objetos
  * Mover objetos entre ordenes
* Crear nueva orden

# Funcionamiento

La pantalla inicial cuando se seleccione la herramienta `Transport order` es la siguiente:

![alt pantalla inicial](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/transporte_ordenes/pantalla_inicial.png)

En la parte superior tenemos los filtros de las ordenes. Al pulsar el botón `Ir` se volverán a buscar las ordenes. También podemos hacer lo mismo con el icono ![alt icono refrescar](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/transporte_ordenes/icono_refrescar.png). 

Pueden parece redundantes pero como la zona de filtros se puede ocultar para tener más espacio en la tabla, el icono de refrescar siempre esta disponible.

Si se hace click en la cabecera de las columnas podremos ordenar o filtrar en la columna:

![alt opciones columna de tabla](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/transporte_ordenes/opciones_columna_tabla.png)

A nivel de orden/tarea tenemos en la última columnas las acciones que se pueden realizar a nivel individual, aunque alguna de ellas (como la de liberar) al seleccionar varias ordenes/tareas también nos aparecerá en la barra de herramientas de la tabla (a la izquierda del campo de búsqueda).
El número de acciones dependerá del estado de la tarea. Ejemplo: Una orden liberada no se podrá ni modificar ni liberar. 

# Funcionalidad

## Transporte de copias

Para hacer el transporte de copias hay que seleccionar al menos una tarea u orden. Una vez seleccionado aparecerá el siguiente icono: ![alt icono transporte de copias](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/transporte_ordenes/transporte_copias_icono.png) 

Una vez pulsado el botón de transporte de copias aparecerá el siguiente popup:

![alt Popup transporte de ordenes](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/transporte_ordenes/transporte_copias_popup.png)

En la descripción por defecto aparecerá la descripción de la tarea u orden y en el sistema el último seleccionado.

Una vez pulsado el botón de `Transportar` aparecerá un mensaje informando del proceso.

## Asignarnos una orden o tarea

Cuando a nivel de orden o tarea veamos este icono ![alt asignarse orden](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/transporte_ordenes/icono_asignarse_orden.png) signifa que la orden/tarea tiene asignado un usuario distinto al usuario que hemos usado para obtener las ordenes. Si pulsamos dicho icono lo que hará la aplicación es cambiar el usuario de esa orden/tarea por el nuestro. 

Es un atajo rápido para asignarnos una orden de manera rápida y sencilla.

## Modificar orden/tarea

Cuando una orden/tarea no esta liberada es posible editarla mediante este icono ![alt editar orden/tarea](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/transporte_ordenes/icono_editar_orden_tarea.png). Una vez se pulse la orden/tarea entrará en modo edición:


![alt edicion linea](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/transporte_ordenes/edicion_orden_tarea.png)

Donde antes estaba el icono de modificar aparecerán dos iconos: El de la izquierda es para grabar los datos modificados y el de la derecha para cancelar la edición. Los campos editables son la descripción de la orden y el usuario. En el caso del usuario tenemos un selector donde podemos seleccionar los usuarios del sistema o buscar por su nombre. 
Si hay cualquier error nos aparecerá a nivel de campo y no se podrá grabar.

## Liberar orden/tarea

Liberar una orden o tarea es posible hacerlo de manera individual con la siguiente acción: ![alt liberar orden/tarea](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/transporte_ordenes/icono_liberar.png) que esta a nivel de orden/tarea o de manera masiva. 
Para hacerlo de manera masiva hay que seleccionar las ordenes/tareas que se desee liberar. Importante que si se hace de manera masiva se nos pedirá una confirmación antes de proceder a su liberación, esta confirmación no existe a nivel indivual.

Destacar que al liberar una orden se libera también las tareas de la orden que estén pendiente de liberar. De esta manera no es necesario hacer como en SAP, que primero se tienen que liberar las tareas y luego las ordenes. 

## Borrado de orden/tarea

Mediante el icono ![alt borrar orden/tarea](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/transporte_ordenes/icono_borrar_orden.png) se puede borrar una orden o tarea. La acción de borrado solo se puede realizar de manera individual debido a su peligrosidad. Eso si, si borramos una orden se borrarán todas las tareas, y sus objetos, de dicha orden. 
Además es posible borrar tareas ya liberadas y ordenes cuyo estado sea "En liberación". Este último estado permito borrarlo porque en mi experiencia me he encontrado ordenes que por cualquier motivo se ha quedado "En liberación" de manera indefinida.

Lo que se borre una tarea o una orden siempre aparecerá la siguiente ventana de confirmación:

![alt confirmación borrar orden/tarea](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/transporte_ordenes/popup_confirmacion_borrado_orden.png)

## Creación de orden

Mediante el siguiente botón ubicado en la barra de herramientas
![alt boton crear orden](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/transporte_ordenes/boton_crear_orden.png) es posible crear una orden. Una vez pulsado se abrirá la siguiente ventana:

![alt ventana crear orden](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/transporte_ordenes/ventana_crear_orden.png)

En esta ventana se introducirá la descripción, usuario de la orden (por defecto el mismo usuario de conexión al sistema) y el tipo de la orden. Finalmente hay que pulsar sobre el botón *Crear* para su creación.

## Objetos de la orden

En aquellas ordenes o tareas que tienen objetos se mostraría en el panel de acción el siguiente icono ![alt icono objetos ordenes](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/transporte_ordenes/icono_objetos_ordenes.png). Si se seleccionan varios ordenes/tareas con objetos el icono aparecerá en la barra de herramientas. En ambos caso cuando se pulse dicho icono se abrirá a la derecha los objetos de las ordenes:

![alt ordenes y objetos](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/transporte_ordenes/ordenes_tabla_objetos.png)

Al abrirse los objetos la tabla de ordenes reduce su tamaño, al ocultarse columnas, y determinadas acciones (como la edición) no es posible hacerla. Para volver a mostrar la tabla de ordenes al completo tan solo hay que pulsar el siguiente botón: ![alt icono objetos ordenes](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/transporte_ordenes/boton_ocultar_tabla_objetos.png).

### Borrado de objetos

Para borrar objetos primero hay que seleccionarnos y a continuación pulsar sobre el siguiente botón: ![alt borrar objeto(s)](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/transporte_ordenes/icono_borrar_objetos.png). Una vez pulsado aparecerá una ventana de confirmación para evitar borrados accidentales.

### Mover objetos

Para mover objetos primero hay que seleccionarnos y a continuación pulsando el botón: ![alt borrar orden/tarea](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/transporte_ordenes/boton_mover_objetos.png). Una vez pulsado aparecerá la siguiente ventana:

![alt ventana mover objetos](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/transporte_ordenes/ventana_mover_objetos.png)

Donde se mostrará los objetos que se van a mover y habrá que seleccionar o introducir la orden donde se van a mover. Una vez realizado se pulsará sobre el botón *Mover* para que se inicie el proceso.

