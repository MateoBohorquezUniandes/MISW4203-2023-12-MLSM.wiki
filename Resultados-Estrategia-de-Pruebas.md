# Resultados de la ejecución de pruebas del Sprint 1
## HU01: Consultas catálogo de álbumes

Los resultados obtenidos durante la ejecución de escenarios de pruebas para la consulta al catálogo de álbumes puede ser encontrada en el detalle de la Historia de usuario ([link](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/wiki/HU01#inventario-de-pruebas))

## HU03: Consultar el listado de artistas

## HU05: Consultar listado de coleccionistas

## HU07: Crear un álbum

| Identificador	| Descripción	| Nivel	| Tipo	| Técnica | Resultados | Incidencias |
|---------------|---------------|-------|-------|---------|------------|-------------|
| HU07-E00 | Verificación de la Calidad del Código | Unidad | Funcional, caja blanca | Análisis estático | De 476 líneas involucradas en la funcionalidad, se ven warnings del linter en 13 de ellas. Particularmente, se observan advertencias sobre hardcoded strings en el layout XML del fragmento. | [HU07-101](https://github.com/MateoBohorquezUniandes/MISW4203-2023-12-MLSM/issues/62) |

| Identificador de la prueba | Descripción del escenario | Fecha | Tipo | Técnica | Errores encontrados (Issue) |
|----------------------------|---------------------------|-------|--------|------|-----------------------------|
| HU07-E00 | Verificación de la Calidad del Código | Se ejecutó continuamente durante el desarrollo | Funcional, caja blanca | Análisis estático | N/A |
| HU07-E01 | Crear un Álbum Correctamente | 2023-04-29 | Funcional, Caja Blanca, Positivo | Prueba manual | N/A |
| HU07-E02 | Crear un Álbum Vacío | 2023-04-29 | Funcional, Caja Blanca, Negativo | Prueba manual | N/A |
| HU07-E03 | Crear un Álbum Sin Título	 | 2023-04-29 | Funcional, Caja Blanca, Negativo | Prueba manual | N/A |
| HU07-E04 | Crear un Álbum Sin URL de Portada | 2023-04-29 | Funcional, Caja Blanca, Negativo | Prueba manual | N/A |
| HU07-E05 | Crear un Álbum Sin Fecha de Lanzamiento | 2023-04-29 | Funcional, Caja Blanca, Negativo | Prueba manual | N/A |
| HU07-E06 | Crear un Álbum Sin Descripción | 2023-04-29 | Funcional, Caja Blanca, Negativo | Prueba manual | N/A |
| HU07-E07 | Crear un Álbum Sin Género | 2023-04-29 | Funcional, Caja Blanca, Negativo | Prueba manual | N/A |
| HU07-E08 | Crear un Álbum Sin Discográfica | 2023-04-29 | Funcional, Caja Blanca, Negativo | Prueba manual | N/A |
| HU07-E09 | Crear un Álbum Con Título de Más de 200 Caracteres	 | 2023-04-29 | Funcional, Caja Blanca, Negativo | Prueba manual | N/A |
| HU07-E10 | Crear un Álbum Con URL de Portada de Más de 200 Caracteres | 2023-04-29 | Funcional, Caja Blanca, Negativo | Prueba manual | N/A |
| HU07-E11 | Crear un Álbum Con Fecha de Lanzamiento Sin Formato YYYY/MM/DD | 2023-04-29 | Funcional, Caja Blanca, Negativo | Prueba manual | N/A |
| HU07-E12 | Crear un Álbum Con Descripción de Más de 1000 Caracteres | 2023-04-29 | Funcional, Caja Blanca, Negativo | Prueba manual | N/A |
| HU07-E13 | Entrar a Crear Álbum Desde Lista de Álbumes | 2023-04-29 | Funcional, Caja Negra, Positivo	 | Prueba manual | N/A |