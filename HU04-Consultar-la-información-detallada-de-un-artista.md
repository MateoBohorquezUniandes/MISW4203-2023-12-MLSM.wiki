# Consultar la información detallada de un artista
**_Como_** usuario visitante **_quiero_** ver el detalle de un artista **_para_** ampliar la información sobre él.

## Puntos de historia de usuario: 

| Estimación de Puntos | 
| --------------------- |
|  5 |

## Criterios de aceptación
* Se debe visualizar en la parte superior el botón de volver al listado. 
* Se debe visualizar en la parte superior la foto.
* Debajo de la foto se debe visualizar el nombre del artista y la descripción.
* Se debe visualizar la cantidad de albumes del artista.
* Se debe visualizar la cantidad de premios del artista.


## Tareas de la historia de usuario
| Descripción de la tarea                                                                 | Asignado |
|-----------------------------------------------------------------------------------------|----------|
| Crear Componente para el detalle del artista	| @m.castros05 |
| Crear XML para el detalle del artista	| @m.castros05 |
| Crear la lógica para obtener el detalle del artista del back-end | @m.castros05 |
| Crear bind entre modelo y el detalle |@m.castros05 |
| Crear pruebas unitarias para la funcionalidad	|@m.castros05|

## Definition of Done
* puedo ver el detalle de un artista con nombre, descripción, foto, premios y albumes
* La funcionalidad tiene pruebas unitarias y éstas pasan.

## _Wireframe_
![image](https://user-images.githubusercontent.com/111300300/231940466-394df554-da53-4618-a37e-5a27b3633463.png)


## Revisión
| Criterio      | Comentario       | Realizado por | Corregido |
|---------------|------------------|---------------|-----------|
| Completo      | La historia es completa | Santiago |
| Consistente   | La historia es consistente | Santiago |
| Negociable    | La historia es negociable | Santiago |
| Valiosa       | La historia es valiosa | Santiago |
| Estimable     | Es necesario revisar los criterios de las listas para poder estimar la historia | Santiago |
| Pequeña       | Las listas de álbumes y premios hacen que la historia sea completa y dependiente de otras | Santiago |
| Comprobable   | La historia es comprobable | Santiago |

## Inventario de Pruebas

| Identificador | Descripción | Nivel | Tipo | Técnica |
| ------------- | ----------- | ----- | ---- | ------- |
| HU04-E00 | Verificación de la Calidad del Código | Unidad | Funcional, Caja blanca | Análisis Estático |
| HU04-E01 | Abrir Detalle Correctamente | Unidad | Funcional, Caja Blanca, Positivo | Pruebas Unitarias |
| HU04-E02 | Abrir Detalle Sin Foto | Unidad | Funcional, Caja Blanca, Negativo | Pruebas Unitarias |
| HU04-E03 | Abrir Detalle Sin Nombre | Unidad | Funcional, Caja Blanca, Negativo | Pruebas Unitarias |
| HU04-E04 | Abrir Detalle Sin Descripción | Unidad | Funcional, Caja Blanca, Negativo | Pruebas Unitarias |
| HU04-E05 | Abrir Detalle Sin Cantidad de Álbumes | Unidad | Funcional, Caja Blanca, Negativo | Pruebas Unitarias |
| HU04-E06 | Abrir Detalle Sin Cantidad de Premios | Unidad | Funcional, Caja Blanca, Negativo | Pruebas Unitarias |
| HU04-E07 | Acceder a Detalle Desde Lista de Artistas | Sistema | Funcional, Caja Negra, Positivo | E2E Automation |
| HU04-E08 | Acceder a Detalle Conectividad Intermitente | Sistema | Funcional, Caja Negra, Negativo | Pruebas Manuales |
