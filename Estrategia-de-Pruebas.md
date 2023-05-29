# Estrategia de Pruebas

## Aplicación bajo pruebas

__Nombre de la aplicación:__ Vinilos <br/>
__Versión:__ 1.0.0 <br/>
__Descripción:__ Vinilos es una aplicación móvil para la gestión de artistas, álbumes, y coleccionistas discográficos. Actualmente ya existe una versión web del sistema, sin embargo, la versión que se planea probar es una migración de esta aplicación web a Android.

### Funcionalidades a probar

las funcionalidades a probar son: <br/>
* __Sprint 1:__
    * [HU01: Consultas catálogo de álbumes](HU01)
    * [HU03: Consultar el listado de artistas](HU03)
    * [HU05: Consultar listado de coleccionistas](HU05)
    * [HU07: Crear un álbum](HU07)
* __Sprint 2:__
    * [HU08: Asociar tracks con un álbum](HU08)
* __Sprint 3:__
   * [HU02: Consultar la Información Detallada de un Álbum](HU02)
   * [HU04: Consultar la información detallada de un artista](HU04)
   * [HU06: Consultar la información detallada de coleccionista](HU06)


**Importante**: Las historias de usuario contienen el inventario de pruebas para cada historia de usuario.


## Contexto de la estrategia de pruebas

### Objetivos
1. Ejecutar los flujos principales funcionalidades de la aplicación correspondientes al Sprint.
2. Detectar defectos/bugs introducidos durante la implementación de las funcionalidades.
3. Garantizar el uso de buenas prácticas y estándares para el desarrollo de código.
4. Garantizar que la aplicación puedan ser usada por cualquier persona, independientemente de si tienen una discapacidad o no.

### Duración
La estrategia de pruebas se implementará de manera continua para cada uno de los Sprints establecidos (3 Sprints, duración de 2 semanas por Sprint). Las fechas definidas para cada iteración/Sprint se encuentran registradas en los [_Milestones_ del repositorio](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/milestones).

### Presupuesto de pruebas

#### Recursos humanos
Cuatro ingenieros de software senior con 4 horas por semana por persona destinadas a pruebas.

#### Recursos computacionales
Cuatro computadoras (3 con sistema operativo Windows, 1 con Mac) con 8 GBs de RAM. 

### Técnicas, tipos, y niveles de pruebas
#### Niveles de pruebas
Los niveles de pruebas a realizar son:
* __Pruebas de componente:__ en este nivel se probarán los componentes más pequeños de la aplicación.
* __Pruebas de integración:__ estas pruebas confirmarán el correcto funcionamiento de la relación entre los componentes (actividades y fragmentos) de la aplicación.
* __Pruebas de sistema (end-to-end):__ estas pruebas verificarán el funcionamiento de la aplicación en escenarios de uso reales.

#### Tipos de pruebas
Las pruebas que se llevarán a cabo son:
* __Pruebas funcionales:__  estas pruebas serán el enfoque de la estrategia de pruebas con el fin de validar que el sistema hace lo que tiene que hacer funcionalmente.
* __Pruebas no funcionales:__ para propósitos de este proyecto se decidió realizar pruebas de portabilidad para validar que el sistema trabaja correctamente con diferentes versiones del sistema operativo Android.

#### Técnicas de pruebas
Las técnicas de pruebas a emplear son: 
* __Pruebas de caja blanca:__ estas pruebas validarán la estructura interna, el diseño, y los estados internos de la aplicación. Se llevarán a cabo mediante pruebas unitarias que se ejecutarán con varias versiones del sistema Android para validar la portabilidad de la aplicación.
* __Pruebas de caja negra:__ estas pruebas evaluarán los outputs del sistema. Se llevarán a cabo mediante herramientas para realizar pruebas automatizadas sobre la interfaz con Espresso.

#### Perfilamiento de la aplicación
Luego de aplicar micro-optimizaciones, se realizará un perfilamiento de la aplicación en tres dispositivos físicos distintos para poder determinar cómo la aplicación consume recursos de memoria y CPU. En base a este análisis, se podrán identificar componentes que puedan necesitar micro-optimizaciones para mejorar su consumo de recursos.

### Tabla TNT

| Nivel | Tipo | Técnica | Objetivos | 
| ----- | ---- | ------- | --------- |
| Unidad | Funcionales, Caja Blanca | Análisis estático del código | #2, #3 |
| Unidad | Funcionales, Caja Blanca (Positivas y Negativas) | Pruebas Unitarias | #1, #2 |
| Sistema | Funcionales, Caja Negra  (Positivas y Negativas) | E2E Automatizadas | #1, #2 |
| Sistema | Funcionales, Caja Negra  (Positivas y Negativas) | Pruebas Manuales | #1, #2 |
| Sistema | Funcionales, Caja Negra  | Pruebas de reconocimiento | #1, #2 |
| Sistema | Funcionales, Caja Blanca  | Análisis estático del código (app `Accesibility Scanner`) | #4 |

### Ambiente de pruebas
__Dispositivo:__ Pixel 6 en Android Studio <br/>
__Versiones de Android:__ Lollipop 5.1, Oreo 8.0, Tiramisu 13.0
 
