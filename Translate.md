# Introducción

La herramienta permite traducir simultáneamente un objeto a diversos idiomas a la vez. El número de idiomas simultáneos que se pueden traducir a la vez esta limitados a diez. Que ventajas tiene esta herramienta:

* mediante el nivel de referencias se buscarán los objetos que este usando el objeto introducido.  Por ejemplo si ponemos una tabla/estructura nos saldrá aparte de la tabla/estructura los elementos de datos y dominios que se usen. De esta manera traducimos varios objetos de golpe.
* Se se informa la orden de transporte los objetos traducidos se guardarán en dicha orden evitando tener que hacerlo manualmente o a través de la transacción SLXE.
* Es posible descargar los textos que se muestran en pantallas a un fichero Excel para modificarlo y luego volverlo a subir. Es importante que no se toca ninguna columna ni fila del Excel para evitar problemas.

# Funcionamiento

La pantalla inicial cuando se seleccione la herramienta `Translate` es la siguiente:

![alt pantalla inicial](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/translate/pantalla_inicial.png)

En la parte superior tenemos los filtros que son los siguientes:

* Idioma Origen -> Aparece por defecto el idioma introducido en la configuración del sistema pero es posible cambiarlo en cualquier momento
* Idioma destino -> Idioma al que se quiere traducir. Es posible escoger simultáneamente hasta diez idiomas.
* Tipo de objeto -> Selector de objetos que se pueden traducir
* Nombre de objeto -> Nombre del objeto que se traducirá se valida que el tipo de objeto y el nombre existan, si no es así, se marcará como error.
* Orden de transporte -> Se puede seleccionar la orden donde se quiere guardar las traducciones
* Nivel de referencia -> Nivel de profundidad que se buscarán los objetos que usa el objeto introducido.

Los campos obligatorios: Idioma origen, idioma destino, tipo de objeto y nombre de objeto. Orden de transporte y nivel de referencia son opcionales.

Una vez introducido los datos se pulsará el siguiente botón ![alt boton buscar](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/translate/boton_buscar_traducciones.png). Una vez pulsado y si los datos son correctos, en caso contrario la aplicación nos indicará del problema, aparecerá en la parte inferior los textos del objeto:

![alt pantalla con todo](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/translate/pantalla_todo.png)

Los textos a traducir aparecerán en colores según si se ha confirmado, el texto se mostrado de la pool de propuestas, etc.. Los posibles colores son:

* ![alt texto confirmado](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/translate/texto_confirmado.png) -> Texto confirmado, es decir, se ha introducido y grabado desde la app o se ha confirmado a través de la transacción SE63.
* ![alt texto sin traducir](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/translate/texto_sin_introducir.png) -> Texto que no tiene traducción en el pool de propuestas ni se ha introducido nada.
* ![alt texto propuesta](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/translate/texto_propuesta.png) -> Texto que sale del pool de traducciones.
* ![alt texto modificado](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/translate/texto_modificado.png) -> Cuando se modifique un texto existente se pondrá dicho color.

# Funcionalidad

En la parte superior de la tabla de textos están las barra de herramientas donde esta la funcionalidad principal de la herramienta.

## Grabación

Mediante el botón![alt boton grabar](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/translate/boton_grabar.png) se grabarán los textos modificados. Si se ha introducida una orden los objetos modificados se guardarán en la orden de transporte.

## Transporte de objetos

Con el botón ![alt boton transportar](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/translate/boton_transportar.png) se guardará en la orden de transporte introducida los objetos seleccionados. 

## Descarga a Excel

Es posible descargar a Excel los textos a un excel mediante el siguiente botón ![alt boton descargar excel](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/translate/boton_descarga_excel.png). 

## Subida del Excel

Una vez descargado del Excel es posible modificarlo y volverlo a subir mediante el siguiente icono ![alt boton subida excel](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/translate/boton_subida_excel.png). Cuando se pulse aparecerá la siguiente ventana:

![alt popup subida](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/translate/popup_subida_excel.png)

En este popup se puede descargar el fichero Excel y mediante el siguiente botón ![alt boton upload](https://github.com/irodrigob/react-sap-tools-vite/blob/master/public/instrucciones/translate/boton_upload_fichero.png) se seleccionará el fichero y se subirá de manera automática.