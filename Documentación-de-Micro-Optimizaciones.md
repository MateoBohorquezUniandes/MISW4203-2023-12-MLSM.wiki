# Historias de la iteración 1
## HU01	

## HU03

## HU05
Se implementaron las siguientes micro-optimizaciones:
* Eliminar importes sin usar en `TestCollectorsList.java`,`CollectorServiceAdapter.kt`.
* Eliminar redundancia de retorno nulo en `CollectorListFragment.kt`
* Concatenaciones de Strings se convierten en plantillas en `CollectorServiceAdapter.kt`
## HU07
En esta historia se implementaron micro-optimizaciones mediante:
* Reemplazar hardcoded strings en `album_create_fragment.xml`.
* Eliminar colores de fondo en ciertos elementos de `album_create_fragment.xml` para optimizar el pintado de la vista.
* Modificar el uso del ViewModel en el fragmento `AlbumCreateFragment.kt` para eliminar la advertencia `Should be replaced with indexing`.
* Reemplazar `findViewbyID` en `AlbumCreateFragment.kt` con data binding.
* Eliminar importes sin usar en `AlbumCreateFragment.kt`.

# Historias de la iteración 2
## HU02

## HU04

## HU06
Se implementaron las siguientes micro-optimizaciones:
* Eliminar importes sin usar en `TestDetailCollector.java`,`CollectorDetailAdapter.kt`,`CollectorDetailFragment.kt`,`CollectorRepository.kt`,`CommentsRepository.kt`.
* Eliminar tipo declarado de forma explicita en `CollectorServiceAdapter.kt`
* Eliminar redundancia de retorno nulo en `CollectorDetail.kt`
* Eliminar variables innecesarias en ´CollectorServiceAdapter.kt´
* Concatenaciones de Strings se convierten en plantillas en `CollectorServiceAdapter.kt`
## HU08
En esta historia se implementaron micro-optimizaciones mediante:
* Reemplazar hardcoded strings en `fragment_add_track.xml`.
* No utilizar colores de fondo en ciertos elementos de `fragment_add_track.xml` para optimizar el pintado de la vista.
* Incorporar data binding en `AddTrackFragment.kt` en lugar de `findViewbyID` para disminuir el consumo de energía.