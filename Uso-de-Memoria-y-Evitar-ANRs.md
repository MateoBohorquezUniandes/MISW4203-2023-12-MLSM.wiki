# Buenas Prácticas Implementadas

## Prácticas para el consumo eficiente de memoria

Esta aplicación implementa varias estrategias para hacer un uso eficiente de la memoria y mejorar el rendimiento:

* **Uso de caché:** La aplicación utiliza caché para reducir el número de las solicitudes al back-end. En lugar de realizar una solicitud al servidor cada vez que se necesita cierta información, se almacena en caché localmente. De esta manera, la aplicación puede acceder rápidamente a datos almacenados, reduciendo el consumo de CPU y el tiempo de respuesta. Esto se utiliza en todas las historias de listado y creación, al igual que en las imágenes de las historias de detalle. 
* **Uso de Room para guardar datos localmente:** La aplicación utiliza la biblioteca Room para guardar datos localmente en la base de datos del dispositivo. Esto permite almacenar información en el almacenamiento interno del dispositivo, lo que también evita tener que realizar solicitudes al servidor cada vez que se necesita acceder a esos datos. Esto también ayuda a reducir el consumo de memoria.
* **Eliminación de recursos e _imports_ no utilizados:** Eliminamos recursos e _imports_ no necesarios para esta versión final de la aplicación. Esto ayuda a reducir el consumo de memoria al eliminar cualquier elemento que no sea necesario para el funcionamiento de la aplicación. Con esto se optimiza el uso de la memoria y se mejora el rendimiento general de la aplicación.
* **Evitar crear variables dentro de ciclos:** Nuestra implementación evita crear variables dentro de ciclos para reducir el consumo de memoria que esta creación significaría.

## Prácticas para evitar errores ANR

Además de las prácticas que ayudan al consumo para la memoria (que también ayudan a evitar errores ANR), aplicamos las siguientes prácticas para no generar errores Application Not Responding:

* **Uso de operaciones asíncronas y gestión de hilos:** Hemos integrado corrutinas y operaciones asíncronas en nuestra aplicación para realizar tareas intensivas en recursos fuera del hilo principal de la aplicación. Esto evita bloqueos y mantiene la capacidad de respuesta de la aplicación incluso durante operaciones prolongadas.
* **Manejo de excepciones y errores:** Nuestra implementación incluye manejo de excepciones en momentos clave del procesamiento de la aplicación.



