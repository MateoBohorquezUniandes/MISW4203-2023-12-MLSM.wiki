# Prueba Firebase (Ripper)

La prueba de Firebase (Ripper) reveló varios problemas de accesibilidad, entre los que se incluyen contraste bajo, problemas de tamaño de texto con respecto a du contenedor, tamaño de objetos táctiles, etc. Varios de estos problemas ya se encuentran corregidos. Por otro lado, el Ripper nos mostró datos del desempeño de la aplicación respecto al consumo de CPU y RAM, sin sugerencia alguna. Por ultimo, nos provee un mapa, un video y un archivo de registro de la prueba efectuada. A continuación, se muestra el mapa de la aplicación:

![image](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/assets/111428291/b8f1d00c-4b8b-4569-ae34-3268028c0fb5)

Un video completo de la prueba, se puede ver en el enlace a continuación: [Youtube](https://www.youtube.com/watch?v=YQa8-lmGPT8)

# Prueba Pseudo-Aleatorias (ADB Monkey)

## Pasos de reproducción

Para este tipo de pruebas de reconocimiento, se utilizó la herramienta de Android SDK [_**UI/Application Exerciser Monkey**_](https://developer.android.com/studio/test/other-testing-tools/monkey). Para ello, del siguiente comando de ejecución:

```shell
# Instalación del APK en el dispositivo móvil
adb install <path_apk>

# Comando de ejecución para las pruebas de reconocimiento
adb shell monkey -p co.edu.uniandes.misw4203.group18.backvynils -s <seed> --throttle 500 -v 1000

```

### Configuración de parámetros

Particularmente, como estrategia de prueba, se realizaron varias iteraciones (ejecuciones de prueba) modificando los siguientes parámetros de inicialización, con el objetivo de obtener diversos resultados de ejecución:

| Parámetro | Descripción | Valores |
| --------- | ----------- | ------- |
| Semilla (_seed_) | Valor inicial para el generador de números pseudoaleatorios. Si vuelve a ejecutar Monkey con el mismo valor inicial, generará la misma secuencia de eventos. | {`123456789`, `987654321`, `02468`, `13579`, `201531124`, `202353154`} |
| Vista Inicial | Vista/Fragmento inicial en donde se inician las pruebas de reconocimiento | {`Lista Albums`, `Creación Albums`, `Lista Collectors`} |

Por otra parte, parámetros como `throttle (--throtle)` y `verbosity level (-v)` se mantuvieron constantes durante la ejecución de las pruebas.

### Dispositivo de Prueba

Para la ejecución de las pruebas, se utilizó la herramienta de emulador de dispositivos de Android. A continuación,se tienen las especificaciones del dispositivo utilizado.

| Properties | Details |
| ---------- | ------- |
| avd.ini.displayname | Pixel 6 Pro API 22 |
| avd.ini.encoding | UTF-8 |
| AvdId | Pixel_6_Pro_API_22 |
| disk.dataPartition.size | 2G |
| hw.cpu.ncore | 4 |
| hw.device.hash2 | MD5:a8abfd3536f3d35e4ba2041a7b99f40e |
| hw.device.manufacturer | Google |
| hw.device.name | pixel_6_pro |
| hw.initialOrientation | Portrait |
| hw.lcd.density | 560 |
| hw.lcd.height | 3120 |
| hw.lcd.width | 1440 |
| hw.ramSize | 1536 |
| image.androidVersion.api | 22 |

Es importante indicar que, debido a la _fragmentación_ (Veronés del sistema operativo, dimensiones de dispositivos, hardware, etc.), se tiene una limitación significativa frente a la ejecución de las pruebas de reconocimiento.

## Resultados Obtenidos

A continuación, se presenta una tabla en donde se recopila la información de cada uno de loes escenarios de ejecución realizados

| Escenario | Semilla (Seed) | Vista Inicial      | Incidencias [(link)](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/issues) | Evidencias [(Link)](https://uniandes-my.sharepoint.com/:f:/g/personal/l_simonetti_uniandes_edu_co/EgTr1kEbvHRDubsuxelh4x8B09WlrgaTnmAi4J1Cm7BnZw?e=5VtcE3) |
| --------- | -------------- | ------------------ | ----------- | ----------|
| EM_01     | `123456789`    | `Lista Albums`     | EM_INC_01 | monkey_seed_123456789 |
| EM_02     | `987654321`    | `Lista Albums`     | EM_INC_01 | monkey_seed_987654321 |
| EM_03     | `02468`        | `Lista Albums`     | EM_INC_01 | monkey_seed_02468 |
| EM_04     | `13579`        | `Creación Albums`  | EM_INC_01, EM_INC_02 | monkey_seed_13579 |
| EM_05     | `201531124`    | `Lista Collectors` | EM_INC_01, EM_INC_03, EM_INC_04 | monkey_seed_201531124 |
| EM_06     | `202353154`    | `Lista Albums`     | EM_INC_05 | monkey_seed_202353154 |
