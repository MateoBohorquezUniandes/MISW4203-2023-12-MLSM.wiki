# Consultar el listado de artistas
**_Como_** usuario visitante **_quiero_** quiero ver el listado de artistas **_para_** escoger los que más me interesan.

## Puntos de historia de usuario: 

| Estimación de Puntos | 
| --------------------- |
|  8 |

## Tareas de la historia de usuario
| Descripción de la tarea                                                                 | Asignado |
|-----------------------------------------------------------------------------------------|----------|
|Crear Componente para la lista de artistas| @m.castros05	|
|Crear XML para lista de artistas | @m.castros05	|
|Crear la lógica para obtener los músicos del back-end | @m.castros05	|
|Crear la lógica para obtener los bandas del back-end | @m.castros05	|
|Crear bind entre modelo y lista | @m.castros05	|
|Crear pruebas unitarias para la funcionalidad | @m.castros05	|
| Crear la lógica para el manejo de errores. | @mcastros05 |

## Criterios de aceptación
* Dado que soy un visitante, cuando estoy en la sección de artistas deseo ver una opción para ver el listado de músicos disponibles.
* Dado que soy un visitante, cuando estoy en la sección de artistas deseo ver una opción para ver el listado de bandas disponibles.
* Dado que soy un visitante, cuando ingreso al listado de artistas, encuentro preseleccionada la opción de musicos.
* Dado que soy un visitante, cuando ingreso al listado de artistas y he seleccionado ver el listado de músicos, debo ver su nombre y fecha de nacimiento.
* Dado que soy un visitante, cuando ingreso al listado de artistas y he seleccionado ver el listado de bandas, debo ver su nombre yfecha de creación.
* Cuando ingreso al listado de artistas estos aparecen listados en el ordenados por la fecha en que fueron almacenados en base de datos.


## Definition of Done
* El listado de musicos es visible en la sección de artistas.
* El listado de bandas es visible en la sección de bandas.
* Puedeo elegir entre ver artistas o bandas.
* La funcionalidad tiene pruebas unitarias y éstas pasan.

## _Wireframe_

![image](https://user-images.githubusercontent.com/111300300/231939486-86af6abf-8fe4-4480-8ac4-3b7ef45334f8.png)


![image](https://user-images.githubusercontent.com/111300300/231939393-1fe7ad71-19f7-448e-98f6-9e8c44df39c1.png)



## Revisión
| Criterio      | Comentario       | Realizado por |
|---------------|------------------|---------------|
| Completo      | La historia es completa. | Lara Simonetti           |
| Consistente   | La historia es consistente. | Lara Simonetti       |
| Negociable    | La historia es negociable. | Lara Simonetti           |
| Valiosa       | La historia es valiosa. | Lara Simonetti            |
| Estimable     | La historia es estimable.  | Lara Simonetti            |
| Pequeña       | La historia tiene un tamaño apropiado para su desarrollo  | Lara Simonetti            |
| Comprobable   | La historia es comprobable.  | Lara Simonetti             |

## Inventario de Pruebas

| Identificador | Descripción | Nivel | Tipo | Técnica |
| ------------- | ----------- | ----- | ---- | ------- |
| HU03-E00 | Verificación de la Calidad del Código | Unidad | Funcional, Caja blanca | Análisis Estático |
| HU03-E01 | Validación Artist Model | Unidad | Funcional, Caja Blanca, Positivo | Pruebas Unitarias |
| HU03-E02 | Validación Artist Model ante errores | Unidad | Funcional, Caja Blanca, Negativo | Pruebas Unitarias |
| HU03-E03 | Acceder a vista de Artistas al abrir app | Sistema | Funcional, Caja Negra, Positivo | E2E Automation |
| HU03-E04 | Acceder a vista de Artistas desde otras vistas | Sistema | Funcional, Caja Negra, Positivo | Pruebas Manuales |
| HU03-E05 | Acceder a vista de Artistas con lista vacía | Sistema | Funcional, Caja Negra, Negativo | E2E Automation |
| HU03-E06 | Acceder a vista de Artistas conectividad intermitente | Sistema | Funcional, Caja Negra, Negativo | Pruebas Manuales |
