# Reporte del perfilamiento de la aplicación
Este perfilamiento de la aplicación se realizó en tres dispositivos físicos distintos para poder determinar cómo la aplicación consume recursos de memoria y CPU. En base a este análisis, se podrán identificar componentes que puedan necesitar micro-optimizaciones para mejorar su consumo de recursos.


## Dispositivo 1

## Contexto de perfilamiento
**Dipositivo:** Samsung S10+ <br>
**Versión de Android:** 12 <br>
**Versión de Kernel:** 4.14.113-25257816

## Resultados
Al iniciar la aplicación se producen las primeras peticiones al back-end y el pintado de todas las historias de listado (HU01, HU03, HU05). Este proceso mostró un máximo uso de CPU del 10%. Esta es la cantidad más alta que se observó durante este perfilamiento, mostrando que el pintado de GUI tiene la mayor carga en CPU.

![image](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/103398826/d2d7d510-4309-4bcd-8879-0945f905c959)

Al iterar entre estas historias (HU01, HU03, HU05) se pudo observar un máximo uso de CPU de la aplicación de un 9% con 45 hilos de ejecución.

![image](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/103398826/fe70f4e1-6bac-461e-94bd-f888e6c5e789)

Logramos observar un uso de CPU ligeramente menor con las historias de creación (HU07 y HU08). El pintado de HU08 utilizó un 9% de CPU, mientras que el proceso de creación del álbum y el regreso a la lista de álbumes llegó a tomar un máximo de 5%.

![image](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/103398826/02380ec7-a86b-439d-a7a6-35b7308f55dc)
![image](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/103398826/bf3821b3-c23a-4229-97f5-450f2db8820a)

Finalmente, la ejecución de HU07 mostró que el pintado de su vista (6%) utilizó más CPU que la creación de tracks y la vuelta al fragmento anterior (4%).

![image](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/103398826/4097effc-2a1d-4598-8e7b-5b408112192b)
![image](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/103398826/c2b8023c-32e1-473a-8c28-1902364587cb)

El gráfico siguiente corrobora lo observado al mostrar que el mayor costo en memoria fue el de los gráficos.
![image](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/103398826/d99da9f1-99c5-46d5-a44b-ffbcbf2add4e)

## Dispositivo 2

## Contexto de perfilamiento
**Dipositivo:** Motorola One Macro<br>
**Versión de Android:** 10 <br>
**Versión de Kernel:** 4.14.141+

## Resultados
Al iniciar la aplicación se producen las primeras peticiones al back-end y el pintado de todas las historias de listado (HU01, HU03, HU05). Este proceso mostró un máximo uso de CPU del 10%. Esta es la cantidad más alta que se observó durante este perfilamiento

![image](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/111428291/0ff4beef-73ba-40b4-ac3c-5cad20b1692d)

Al iterar entre estas historias (HU01, HU03, HU05) se pudo observar un máximo uso de CPU de la aplicación de un 21% con 49 hilos de ejecución.

![image](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/111428291/c13eb66c-ab30-4ebe-8852-6edfbba34b53)


Logramos observar un uso de CPU ligeramente menor con las historias de creación (HU07 y HU08). El pico máximo de CPU fue del 18%

![image](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/111428291/23404abd-92f7-4325-ad54-5289c2d14745)

El gráfico nos muestra que la el mayor consumo de memoria fue para almacenar otro tipo fuera del código, y que el mayor pico fue al inicio de la aplicación

![image](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/111428291/44a80b3b-fe7c-4640-9fdb-23fbca59338b)

## Dispositivo 3

## Contexto de perfilamiento
**Dipositivo:** Pixel 2<br>
**Versión de Android:** 7 <br>
**Versión de Kernel:** 3.18.484.4.0

## Resultados
Al iniciar la aplicación se producen las primeras peticiones al back-end y el pintado de todas las historias de listado (HU01, HU03, HU05). Este proceso mostró un máximo uso de CPU del 21%. Esta es la cantidad más alta que se observó durante este perfilamiento

![image](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/111428291/b131e76c-e551-4d20-bd23-e55381211d67)

Al iterar entre estas historias (HU01, HU03, HU05) se pudo observar un máximo uso de CPU de la aplicación de un 26% con 19 hilos de ejecución.

![image](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/111428291/4ea81e39-0cf0-497e-a155-a10eb4f0cd8a)


Logramos observar un uso de CPU ligeramente menor con las historias de creación (HU07 y HU08). El pico máximo de CPU fue del 20%

![image](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/111428291/c0bd5d59-6717-4d85-b428-8e4b0234f7c0)

El gráfico nos muestra que la el mayor consumo de memoria fue para almacenar código de Java con 9,5 MB

![image](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/111428291/ba964105-1cb2-4cd7-aa4e-803b0a6d0389)

Este es el dispositivo mas viejo empleado por nosotros, de ahí los aumentos en el consumo de CPU y memoria.


